# Embedded Firmware Architecture



## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document describes the embedded firmware architecture centered on the application orchestrator pattern. The system is built around a main event loop coordinated by an Application singleton, a deterministic Device State Machine, and modular subsystems for audio, networking, OTA, and UI. Real-time operations are managed via FreeRTOS primitives, with event-driven communication ensuring low-latency responsiveness. The document covers state machine validation and transitions, memory management strategies, task scheduling, event handling, initialization/shutdown procedures, fault recovery, and extension points for adding new components while preserving system stability.

## Project Structure
The firmware follows a layered design:
- Entry point initializes NVS and launches the Application singleton.
- Application coordinates subsystems, manages device states, and runs the main event loop.
- Device State Machine enforces valid transitions and notifies observers.
- Audio Service handles capture, encoding, decoding, and playback with separate tasks and queues.
- Protocol interface abstracts transport (MQTT/WebSocket), enabling dynamic selection at runtime.
- OTA module performs version checks, upgrades, and activation flows.
- MCP server provides a tooling framework for device capabilities and user-only tools.
- System Info exposes runtime diagnostics and power/performance metrics.

```mermaid
graph TB
Entry["Entry Point<br/>app_main()"] --> App["Application<br/>(Singleton)"]
App --> FSM["DeviceStateMachine"]
App --> Audio["AudioService"]
App --> Proto["Protocol (MQTT/WebSocket)"]
App --> OTA["Ota"]
App --> MCP["McpServer"]
App --> SysInfo["SystemInfo"]
App --> Disp["Display (abstract)"]
App --> Board["Board Abstraction"]
```

*Source: [main.cc](../../../main/main.cc), [application.h](../../../main/application.h), [application.cc](../../../main/application.cc), [device_state_machine.h](../../../main/device_state_machine.h), [audio_service.h](../../../main/audio/audio_service.h), [protocol.h](../../../main/protocols/protocol.h), [ota.h](../../../main/ota.h), [mcp_server.h](../../../main/mcp_server.h), [system_info.h](../../../main/system_info.h)*
## Core Components
- Application: Central orchestrator with event group-driven loop, state transitions, audio/protocol coordination, and UI alerts.
- DeviceStateMachine: Enforces valid state transitions and notifies listeners.
- AudioService: Multi-task audio pipeline with encode/decode queues, wake word detection, and power-aware scheduling.
- Protocol: Transport-agnostic interface for audio streaming and JSON control messages.
- Ota: Version checking, activation, and firmware upgrade lifecycle.
- McpServer: Tool registry and capability exchange for device-side actions.
- SystemInfo: Runtime diagnostics and power/performance insights.

## Architecture Overview
The Application singleton owns the main FreeRTOS task and event group. It initializes subsystems, registers callbacks, and drives state changes. The Device State Machine validates transitions and notifies observers. AudioService runs dedicated tasks for capture/encode/decode/playback and communicates with Protocol via queues. Protocol implementations (MQTT/WebSocket) handle transport-specific details. Ota coordinates activation and upgrades. McpServer enables tool-based interactions. SystemInfo supports runtime monitoring.

```mermaid
sequenceDiagram
participant Entry as "Entry Point"
participant App as "Application"
participant FSM as "DeviceStateMachine"
participant Audio as "AudioService"
participant Proto as "Protocol"
participant OTA as "Ota"
participant MCP as "McpServer"
Entry->>App : Initialize()
App->>FSM : SetState(Starting)
App->>Audio : Initialize(codec), Start()
App->>Proto : Start()
App->>OTA : ActivationTask()
OTA-->>App : ActivationDone (set bits)
App->>FSM : SetState(Idle)
App->>MCP : AddCommonTools(), AddUserOnlyTools()
loop Main Event Loop
App->>App : xEventGroupWaitBits(...)
alt Network Connected
App->>FSM : SetState(Activating)
App->>OTA : ActivationTask()
end
alt SEND_AUDIO
App->>Audio : PopPacketFromSendQueue()
Audio-->>App : Packet
App->>Proto : SendAudio(Packet)
end
alt STATE_CHANGED
App->>FSM : OnStateChanged(old,new)
end
end
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [device_state_machine.cc](../../../main/device_state_machine.cc), [audio_service.h](../../../main/audio/audio_service.h), [protocol.h](../../../main/protocols/protocol.h)*
## Detailed Component Analysis

### Application Orchestrator Pattern
- Singleton lifecycle: app_main initializes NVS, constructs Application, calls Initialize(), then Run().
- Main event loop: waits on an EventGroup for bits indicating state changes, audio events, network events, and periodic ticks.
- Thread-safe scheduling: main_tasks_ deque is protected by a mutex; scheduled callbacks execute in the main task context.
- Priority management: main task is pinned to a fixed priority; helper RAII wrapper temporarily adjusts task priorities when needed.
- State coordination: delegates to DeviceStateMachine; triggers protocol/audio/UI actions based on events.

```mermaid
flowchart TD
Start(["app_main"]) --> InitNVS["Initialize NVS"]
InitNVS --> GetApp["Application::GetInstance()"]
GetApp --> AppInit["Application::Initialize()"]
AppInit --> RunLoop["Application::Run()"]
RunLoop --> WaitBits["xEventGroupWaitBits(...)"]
WaitBits --> HandleErrors{"Error Bit?"}
HandleErrors --> |Yes| ToIdle["SetDeviceState(Idle)"]
HandleErrors --> |No| HandleNetConn{"Network Connected?"}
HandleNetConn --> |Yes| Activate["HandleNetworkConnectedEvent()"]
HandleNetConn --> |No| HandleNetDisc{"Network Disconnected?"}
HandleNetDisc --> |Yes| CloseChan["CloseAudioChannel()"]
HandleNetDisc --> |No| HandleSend{"SEND_AUDIO?"}
HandleSend --> |Yes| SendLoop["Pop packets and SendAudio()"]
HandleSend --> |No| HandleState{"STATE_CHANGED?"}
HandleState --> |Yes| OnState["HandleStateChangedEvent()"]
HandleState --> |No| HandleClock{"CLOCK_TICK?"}
HandleClock --> |Yes| StatusBar["UpdateStatusBar()"]
HandleClock --> |No| WaitBits
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc)*
### Device State Machine
- Purpose: enforce strict state transitions and notify observers.
- Validation: IsValidTransition defines allowed transitions per source state.
- Observers: AddStateChangeListener registers callbacks invoked in the TransitionTo caller’s context.
- Logging: GetStateName provides human-readable names for logs.

```mermaid
classDiagram
class DeviceStateMachine {
+GetState() DeviceState
+TransitionTo(new_state) bool
+CanTransitionTo(target) bool
+AddStateChangeListener(cb) int
+RemoveStateChangeListener(id) void
+GetStateName(state) const char*
-IsValidTransition(from,to) bool
-NotifyStateChange(old,new) void
-current_state : atomic<DeviceState>
-listeners : vector<pair<int, StateCallback>>
-next_listener_id : int
}
```

*Source: [device_state_machine.h](../../../main/device_state_machine.h), [device_state_machine.cc](../../../main/device_state_machine.cc)*
### Audio Service
- Pipelines:
  - Capture/Process → Encode Queue → Opus Encoder → Send Queue → Network
  - Server → Decode Queue → Opus Decoder → Playback Queue → Speaker
- Tasks and queues:
  - AudioInputTask, AudioOutputTask, OpusCodecTask
  - Separate queues for decode/send/testing and encode/playback tasks
- Concurrency model: condition variables and mutexes coordinate producers/consumers; event groups signal availability.
- Power awareness: timers and counters gate audio power state; resamplers adjust sample rates.
- Real-time constraints: bounded queue sizes, fixed frame durations, and separate tasks minimize latency.

```mermaid
flowchart TD
Mic["Microphone Input"] --> Proc["AudioProcessor"]
Proc --> EncQ["Encode Queue"]
EncQ --> OpusEnc["Opus Encoder"]
OpusEnc --> SendQ["Send Queue"]
SendQ --> Net["Network"]
Server["Server"] --> DecQ["Decode Queue"]
DecQ --> OpusDec["Opus Decoder"]
OpusDec --> PlayQ["Playback Queue"]
PlayQ --> Spk["Speaker"]
```

*Source: [audio_service.h](../../../main/audio/audio_service.h), [audio_service.h](../../../main/audio/audio_service.h)*
### Protocol Interface
- Abstraction: Protocol defines transport-agnostic APIs for opening/closing audio channels, sending/receiving audio/json, and lifecycle hooks.
- Dynamic selection: Application chooses MQTT or WebSocket based on OTA configuration.
- Callbacks: OnIncomingAudio, OnIncomingJson, OnAudioChannelOpened/Closed, OnConnected/Disconnected, OnNetworkError.
- Session metadata: server sample rate/frame duration, session id, last incoming time.

```mermaid
classDiagram
class Protocol {
+Start() bool
+OpenAudioChannel() bool
+CloseAudioChannel(send_goodbye) void
+IsAudioChannelOpened() bool
+SendAudio(packet) bool
+SendWakeWordDetected(wake_word) void
+SendStartListening(mode) void
+SendStopListening() void
+SendAbortSpeaking(reason) void
+SendMcpMessage(message) void
+OnIncomingAudio(cb) void
+OnIncomingJson(cb) void
+OnAudioChannelOpened(cb) void
+OnAudioChannelClosed(cb) void
+OnConnected(cb) void
+OnDisconnected(cb) void
+OnNetworkError(cb) void
#SendText(text) bool
#SetError(message) void
#IsTimeout() bool
}
```

*Source: [protocol.h](../../../main/protocols/protocol.h)*
### OTA and Activation
- ActivationTask runs in a dedicated FreeRTOS task and coordinates:
  - Asset version checks and downloads
  - Firmware version checks with exponential backoff
  - Protocol initialization based on OTA config
  - Completion signaling via event bits
- After activation, Application transitions to Idle, releases OTA object, applies power save policy, and plays readiness sound.

```mermaid
sequenceDiagram
participant App as "Application"
participant OTA as "Ota"
participant Proto as "Protocol"
participant Board as "Board"
App->>App : HandleNetworkConnectedEvent()
App->>App : Create ActivationTask()
App->>OTA : CheckAssetsVersion()
App->>OTA : CheckNewVersion()
App->>OTA : InitializeProtocol()
App->>Proto : Start()
App->>App : SetDeviceState(Idle)
App->>Board : SetPowerSaveLevel(LOW_POWER)
App->>App : Schedule(success sound)
```

*Source: [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc)*
### MCP Server
- Tool registry: McpTool encapsulates name, description, input schema (PropertyList), and callback.
- Capability exchange: McpServer parses capabilities and tool lists, dispatches calls, and replies with structured results.
- Audience annotations: user-only tools are hidden from AI prompts.
- Integration: Application adds common and user-only tools during initialization.

```mermaid
classDiagram
class McpTool {
+name() string
+description() string
+properties() PropertyList
+user_only() bool
+to_json() string
+Call(properties) string
}
class Property {
+name() string
+type() PropertyType
+has_default_value() bool
+has_range() bool
+to_json() string
+set_value(value) void
}
class PropertyList {
+AddProperty(prop) void
+GetRequired() vector<string>
+to_json() string
}
class McpServer {
+AddCommonTools() void
+AddUserOnlyTools() void
+AddTool(tool) void
+ParseMessage(json) void
+ParseCapabilities(json) void
+ReplyResult(id,result) void
+ReplyError(id,message) void
+GetToolsList(id,cursor,list_user_only) void
+DoToolCall(id,tool,args) void
}
McpServer --> McpTool : "manages"
McpTool --> PropertyList : "uses"
PropertyList --> Property : "contains"
```

*Source: [mcp_server.h](../../../main/mcp_server.h)*
### System Information and Diagnostics
- Exposes heap stats, task CPU usage, PM locks, IMU status, and platform info.
- Used by Application for periodic diagnostics and runtime health checks.

## Dependency Analysis
- Coupling:
  - Application depends on DeviceStateMachine, AudioService, Protocol, Ota, McpServer, SystemInfo, and Board abstractions.
  - DeviceStateMachine is decoupled from Application except for state change notifications.
  - AudioService and Protocol are loosely coupled via shared AudioStreamPacket and callback interfaces.
- Cohesion:
  - Application maintains high cohesion around orchestration and event handling.
  - AudioService encapsulates audio pipeline concerns.
  - Protocol interface isolates transport details.
- External dependencies:
  - FreeRTOS primitives (tasks, event groups, timers)
  - ESP-IDF components (nvs, esp_timer, esp_audio, cJSON)
  - Optional JSON parsing and base64 encoding for MCP images

```mermaid
graph LR
App["Application"] --> FSM["DeviceStateMachine"]
App --> Audio["AudioService"]
App --> Proto["Protocol"]
App --> OTA["Ota"]
App --> MCP["McpServer"]
App --> Sys["SystemInfo"]
Proto --> |JSON| cJSON["cJSON"]
MCP --> cJSON
Audio --> esp_audio["ESP Audio Libraries"]
App --> freertos["FreeRTOS"]
App --> esp_idf["ESP-IDF"]
```

*Source: [application.h](../../../main/application.h), [application.cc](../../../main/application.cc), [audio_service.h](../../../main/audio/audio_service.h), [mcp_server.h](../../../main/mcp_server.h)*
## Performance Considerations
- Real-time scheduling:
  - Dedicated tasks for audio input/output and codec operations reduce jitter.
  - Fixed frame durations and bounded queue depths prevent unbounded latency growth.
- Memory management:
  - Static task control blocks and PSRAM-backed stacks for audio tasks.
  - Event groups and condition variables coordinate queues efficiently.
  - Resamplers adjust sample rates to match server expectations; mismatches are logged as potential distortion risks.
- Power and thermal constraints:
  - Power save levels are adjusted on audio channel open/close and during activation.
  - Audio power timer gates power state to balance quality and consumption.
- Throughput and backpressure:
  - Separate queues for encode/decode/send/testing isolate workloads.
  - SEND_AUDIO event loop drains send queue until exhaustion, preventing stalls.


## Troubleshooting Guide
- Network errors:
  - Application captures network errors via Protocol’s OnNetworkError and signals MAIN_EVENT_ERROR, transitioning to Idle and displaying an alert.
- Activation failures:
  - Exponential backoff in version checks; repeated failures are logged and handled gracefully.
- Audio channel issues:
  - On channel close, Application resets UI and state; power save level is restored.
- State transition violations:
  - DeviceStateMachine logs warnings for invalid transitions and rejects them.
- Diagnostics:
  - Periodic heap statistics and task CPU usage help identify leaks or overload conditions.

## Conclusion
The firmware employs a robust application orchestrator pattern with a validated state machine, event-driven subsystem coordination, and real-time audio processing. FreeRTOS primitives underpin deterministic scheduling, while modular components enable extensibility. The design balances responsiveness, reliability, and power efficiency, with clear pathways for adding new components and maintaining stability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Component Initialization Sequence
- app_main initializes NVS, constructs Application, calls Initialize(), then Run().
- Initialize sets up Display, loads assets, initializes AudioService, registers AudioService callbacks, adds state change listeners, starts clock timer, adds MCP tools, sets network event callbacks, and starts network asynchronously.
- Run enters the main event loop, processing events and driving state changes.

### Shutdown and Fault Recovery
- Shutdown: Application destructor stops and deletes the clock timer and event group.
- Fault recovery:
  - Network disconnect closes audio channel if in connecting/listening/speaking states.
  - Protocol network errors trigger alert and state reset.
  - Activation task handles retries and graceful degradation.

### Extending Functionality
- New subsystems:
  - Implement a new service with a small API surface and integrate via Application::Schedule for thread-safe updates.
  - Register event callbacks and push/pop from queues to align with existing patterns.
- Adding state transitions:
  - Extend DeviceStateMachine::IsValidTransition to permit new transitions and add logging via GetStateName.
- Transport providers:
  - Implement Protocol subclass and select it in Application::InitializeProtocol based on OTA configuration.

## References
- [main.cc](../../../main/main.cc)
- [application.h](../../../main/application.h)
- [application.cc](../../../main/application.cc)
- [device_state.h](../../../main/device_state.h)
- [device_state_machine.h](../../../main/device_state_machine.h)
- [device_state_machine.cc](../../../main/device_state_machine.cc)
- [audio_service.h](../../../main/audio/audio_service.h)
- [protocol.h](../../../main/protocols/protocol.h)
- [ota.h](../../../main/ota.h)
- [mcp_server.h](../../../main/mcp_server.h)
- [system_info.h](../../../main/system_info.h)
