# Component Initialization and Lifecycle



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

## Introduction
This document explains the component initialization and lifecycle management of the embedded application. It covers the startup sequence from the main entry point through application initialization, component registration, and dependency injection. It documents initialization order dependencies, error propagation, and fallback mechanisms. It also details the lifecycle phases (construction, initialization, operation, and cleanup), the relationship between main task creation, FreeRTOS task scheduling, and component startup timing, and the shutdown sequence, resource deallocation, and graceful termination procedures. Finally, it addresses initialization failure handling, component health monitoring, recovery strategies, and practical examples for adding new components while maintaining proper dependency resolution.

## Project Structure
The application follows a layered architecture:
- Entry point initializes platform services and delegates to a singleton Application controller.
- Application orchestrates subsystems (display, audio, network, OTA, MCP server) via a deterministic initialization sequence.
- FreeRTOS tasks are used for audio processing, protocol handling, and background activation work.
- A state machine governs device state transitions and component reactions.

```mermaid
graph TB
A["Entry Point<br/>main.cc"] --> B["Application<br/>application.cc/.h"]
B --> C["Board Abstraction<br/>board.h"]
B --> D["Display<br/>display.h"]
B --> E["AudioService<br/>audio_service.cc/.h"]
B --> F["OTA<br/>ota.cc/.h"]
B --> G["MCP Server<br/>mcp_server.cc/.h"]
B --> H["Device State Machine<br/>device_state_machine.cc/.h"]
E --> I["Audio Codec<br/>codec.h"]
F --> J["HTTP Client<br/>network.h"]
G --> K["Settings<br/>settings.h"]
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [ota.cc](../../../main/ota.cc), [mcp_server.cc](../../../main/mcp_server.cc), [device_state_machine.cc](../../../main/device_state_machine.cc)*
## Core Components
- Application: Central controller that initializes subsystems, manages FreeRTOS events, and coordinates state transitions.
- AudioService: Manages audio input/output, encoding/decoding, wake word detection, and power-aware operation.
- OTA: Handles firmware version checks, activation, and upgrades.
- MCP Server: Provides runtime tooling and diagnostics via Model Context Protocol.
- Device State Machine: Enforces valid state transitions and notifies listeners.
- Power Save Timer: Coordinates sleep/shutdown transitions and audio codec power gating.

## Architecture Overview
The system initializes platform NVS, then constructs and runs the Application singleton. Application performs ordered initialization of display, assets, audio, board callbacks, and network. A periodic FreeRTOS timer triggers UI updates. Background tasks handle activation (OTA checks, protocol selection, and upgrades). The main event loop reacts to FreeRTOS events and state changes.

```mermaid
sequenceDiagram
participant ESP as "ESP32S3"
participant Main as "app_main()<br/>main.cc"
participant App as "Application<br/>application.cc"
participant Board as "Board<br/>board.h"
participant Display as "Display<br/>display.h"
participant Audio as "AudioService<br/>audio_service.cc"
participant OTA as "Ota<br/>ota.cc"
participant MCP as "McpServer<br/>mcp_server.cc"
ESP->>Main : "app_main()"
Main->>Main : "nvs_flash_init()/erase if needed"
Main->>App : "Application : : GetInstance()"
App->>Board : "GetDisplay()/GetAudioCodec()"
App->>Display : "SetupUI()"
App->>App : "Load Assets (if valid)"
App->>Audio : "Initialize(codec)+Start()"
App->>Board : "OnStartup()/CheckCalibration()"
App->>App : "Set Network Callbacks"
App->>Board : "StartNetwork() (async)"
App->>MCP : "AddCommonTools()/AddUserOnlyTools()"
App->>App : "Start Clock Timer"
App->>App : "Run() event loop"
App->>OTA : "ActivationTask() (background)"
App->>App : "Handle events (network/state/audio)"
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [mcp_server.cc](../../../main/mcp_server.cc)*
## Detailed Component Analysis

### Application: Startup, Initialization, and Event Loop
- Construction: Creates an event group, configures AEC mode, and sets up a periodic clock timer.
- Initialization: 
  - Obtains Board singleton and Display/AudioCodec instances.
  - Sets up UI, loads assets, initializes and starts AudioService.
  - Calls board-level startup and calibration checks.
  - Registers network event callbacks and starts network asynchronously.
  - Adds MCP tools and starts a 1-second clock timer for UI updates.
- Event Loop: Elevates main task priority, waits on an event group bitmask, and dispatches handlers for network, state changes, audio events, and scheduled tasks. Errors are surfaced via alerts and state transitions.

```mermaid
flowchart TD
Start(["Initialize()"]) --> GetBoard["Get Board/Display/AudioCodec"]
GetBoard --> SetupUI["Setup UI"]
SetupUI --> LoadAssets{"Assets Partition Valid?"}
LoadAssets --> |Yes| ApplyAssets["Apply Assets"]
LoadAssets --> |No| SkipAssets["Skip Assets"]
ApplyAssets --> InitAudio["AudioService::Initialize(codec)+Start()"]
SkipAssets --> InitAudio
InitAudio --> BoardStartup["Board::OnStartup()/CheckCalibration()"]
BoardStartup --> NetCallbacks["Set Network Event Callbacks"]
NetCallbacks --> StartNet["StartNetwork() (async)"]
StartNet --> MCPTools["McpServer::AddCommonTools()/AddUserOnlyTools()"]
MCPTools --> ClockTimer["Start Clock Timer (1s)"]
ClockTimer --> RunLoop["Run() event loop"]
```

*Source: [application.cc](../../../main/application.cc)*
### AudioService: Initialization, Tasks, and Power Management
- Initialization: Configures Opus encoder/decoder, optional resamplers, and audio processor. Creates a periodic timer for power-aware input/output gating.
- Runtime: Starts three FreeRTOS tasks (audio input, audio output, opus codec) pinned to PSRAM stacks. Uses queues and condition variables to coordinate encoding/decoding and playback.
- Power Management: Periodic timer disables codec input/output when idle beyond thresholds.

```mermaid
classDiagram
class AudioService {
+Initialize(codec)
+Start()
+Stop()
+EnableWakeWordDetection(enable)
+EnableVoiceProcessing(enable)
+EnableAudioTesting(enable)
+PlaySound(ogg)
+IsIdle()
+PushPacketToDecodeQueue(packet, wait)
+PopPacketFromSendQueue()
-AudioInputTask()
-AudioOutputTask()
-OpusCodecTask()
-CheckAndUpdateAudioPowerState()
}
```

*Source: [audio_service.h](../../../main/audio/audio_service.h), [audio_service.cc](../../../main/audio/audio_service.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [audio_service.cc](../../../main/audio/audio_service.cc)*
### OTA: Version Checking, Activation, and Upgrades
- Version Check: Queries remote endpoint, parses JSON, and sets flags for MQTT/WebSocket configuration and server time.
- Activation: Supports device activation with HMAC challenge-response when applicable.
- Upgrade: Downloads firmware image in 4KB pages, writes OTA partition, validates, and sets boot partition.

```mermaid
sequenceDiagram
participant App as "Application"
participant OTA as "Ota"
participant Net as "Network"
App->>OTA : "CheckVersion()"
OTA->>Net : "HTTP GET/POST to OTA URL"
Net-->>OTA : "JSON response"
OTA->>OTA : "Parse config (MQTT/WebSocket/server_time)"
App->>OTA : "HasActivationChallenge()?"
alt Needs Activation
App->>OTA : "Activate()"
OTA->>Net : "HTTP POST activation"
Net-->>OTA : "200/202/4xx"
end
App->>OTA : "HasNewVersion()/UpgradeFirmware()"
OTA->>Net : "HTTP GET firmware"
Net-->>OTA : "Binary stream"
OTA->>OTA : "Write OTA partition"
OTA-->>App : "Success/Failure"
```

*Source: [ota.cc](../../../main/ota.cc), [ota.cc](../../../main/ota.cc), [ota.cc](../../../main/ota.cc)*
### MCP Server: Tool Registration and Message Handling
- Tool Registration: Adds common tools (device status, audio/video/screen controls) and user-only tools (reboot, upgrade, snapshots).
- Message Parsing: Validates JSON-RPC 2.0, routes methods (initialize, tools/list, tools/call), and replies via Application’s message bus.
- Scheduling: Executes tool calls on the main task to maintain thread safety.

```mermaid
flowchart TD
Receive["Receive MCP Message"] --> Parse["Parse JSON-RPC"]
Parse --> Method{"Method"}
Method --> |initialize| ReplyInit["Reply Server Info/Capabilities"]
Method --> |"tools/list"| ListTools["Build Tools List (cursor)"]
Method --> |"tools/call"| ValidateArgs["Validate Arguments"]
ValidateArgs --> CallTool["Schedule Tool Call on Main Task"]
CallTool --> ReplyResult["Reply Result/Error"]
```

*Source: [mcp_server.cc](../../../main/mcp_server.cc), [mcp_server.cc](../../../main/mcp_server.cc), [mcp_server.cc](../../../main/mcp_server.cc)*
### Device State Machine: Transitions and Notifications
- Validation: Enforces a strict state transition graph ensuring safe progression (e.g., Starting → WifiConfiguring/Activating, Idle → Connecting/Listening/Speaking).
- Notification: Invokes registered listeners on state changes for coordinated reactions across components.

```mermaid
stateDiagram-v2
[*] --> Starting
Starting --> WifiConfiguring
Starting --> Activating
WifiConfiguring --> Activating
WifiConfiguring --> AudioTesting
Activating --> Upgrading
Activating --> Idle
Upgrading --> Idle
Idle --> Connecting
Idle --> Listening
Idle --> Speaking
Idle --> Activating
Idle --> WifiConfiguring
Connecting --> Idle
Connecting --> Listening
Listening --> Speaking
Listening --> Idle
Speaking --> Listening
Speaking --> Idle
```

*Source: [device_state_machine.cc](../../../main/device_state_machine.cc), [device_state_machine.cc](../../../main/device_state_machine.cc)*
### Power Save Timer: Sleep/Shutdown Coordination
- Sleep Check: Monitors idle conditions and CPU frequency policy; disables wake word detection and audio input prior to entering light sleep.
- Shutdown Request: Triggers shutdown callback when configured thresholds are met.

```mermaid
flowchart TD
Tick["Periodic Tick"] --> CheckIdle["Check CanEnterSleepMode()"]
CheckIdle --> |No| Reset["Reset Counter"]
CheckIdle --> |Yes| Inc["Increment Ticks"]
Inc --> Threshold{"T >= SecondsToSleep?"}
Threshold --> |No| Tick
Threshold --> |Yes| EnterSleep["Enable Light Sleep<br/>Disable Wake Word/Audio Input"]
EnterSleep --> ShutdownCheck{"T >= SecondsToShutdown?"}
ShutdownCheck --> |Yes| Shutdown["Trigger Shutdown Callback"]
ShutdownCheck --> |No| Tick
```

*Source: [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)*
## Dependency Analysis
- Application depends on Board, Display, AudioService, OTA, MCP Server, and Device State Machine.
- AudioService depends on AudioCodec and uses ESP-IDF audio components and FreeRTOS timers.
- OTA depends on Network and Settings.
- MCP Server depends on Board, Display, and Application for scheduling and messaging.
- Power Save Timer depends on Application for state queries and AudioService for power gating.

```mermaid
graph LR
App["Application"] --> Board["Board"]
App --> Display["Display"]
App --> Audio["AudioService"]
App --> OTA["Ota"]
App --> MCP["McpServer"]
App --> DSM["DeviceStateMachine"]
Audio --> Codec["AudioCodec"]
OTA --> Net["Network"]
MCP --> App
PST["PowerSaveTimer"] --> App
PST --> Audio
```

*Source: [application.cc](../../../main/application.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [ota.cc](../../../main/ota.cc), [mcp_server.cc](../../../main/mcp_server.cc), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)*
## Performance Considerations
- Audio tasks use PSRAM-stacked static tasks to reduce heap pressure and improve real-time performance.
- AudioService uses queues with bounded capacity and condition variables to prevent blocking and backpressure.
- PowerSaveTimer periodically disables audio input/output and reduces CPU frequency to minimize power consumption.
- Application’s main task priority is elevated to ensure timely handling of events and UI updates.


## Troubleshooting Guide
- NVS Initialization Failure: The entry point erases and reinitializes NVS if corruption is detected. Verify NVS partition health and retry initialization.
- Network Connectivity: Application surfaces network events to UI and state machine; monitor event bits and state transitions to diagnose connectivity issues.
- Audio Issues: Use AudioService’s power-aware gating and idle detection to identify codec input/output stalls. Inspect queue sizes and task logs.
- OTA Failures: Check version check errors, HTTP status codes, and image validation failures. Retry with exponential backoff and ensure sufficient free space.
- MCP Tool Errors: Validate JSON-RPC messages, tool arguments, and payload size limits; ensure tools are registered and scheduled on the main task.

## Conclusion
The system employs a robust initialization sequence with explicit ordering and FreeRTOS-driven coordination. Application centralizes lifecycle management, state transitions, and event handling. AudioService and PowerSaveTimer ensure efficient resource usage, while OTA and MCP Server provide upgrade and diagnostics capabilities. The design supports graceful degradation, error propagation, and recovery strategies through state machines and event-driven loops.

## References
- [main.cc](../../../main/main.cc)
- [application.h](../../../main/application.h)
- [application.cc](../../../main/application.cc)
- [audio_service.h](../../../main/audio/audio_service.h)
- [audio_service.cc](../../../main/audio/audio_service.cc)
- [ota.h](../../../main/ota.h)
- [ota.cc](../../../main/ota.cc)
- [mcp_server.h](../../../main/mcp_server.h)
- [mcp_server.cc](../../../main/mcp_server.cc)
- [device_state.h](../../../main/device_state.h)
- [device_state_machine.h](../../../main/device_state_machine.h)
- [device_state_machine.cc](../../../main/device_state_machine.cc)
- [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)
- [system_info.cc](../../../main/system_info.cc)
