# Project Overview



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
RIG-Puppy is an embedded AI assistant platform designed as a smart robot dog firmware. It integrates voice interaction, facial expression display, and 5-axis servo motor control on an ESP32-S3-based LULU board. The platform consists of two complementary parts:
- Embedded firmware (ESP32-S3): Handles audio processing, speech recognition/synthesis, EAF animation playback, servo control, and network connectivity.
- Mobile interface (Vue.js): Provides a companion app for device provisioning, monitoring, and control via the MCP protocol.

Key platform goals:
- Deliver an intelligent, expressive robot dog with offline wake word detection and cloud-based ASR/TTS.
- Enable rich visual feedback through EAF animations and a round LCD display.
- Provide precise 5-axis servo control for realistic movement and gestures.
- Simplify device setup with BluFi WiFi provisioning and robust OTA upgrades.
- Offer extensibility through the MCP framework for tool-based integrations.

## Project Structure
The repository is organized into modular components:
- main/: Core embedded firmware including application lifecycle, board abstraction, audio pipeline, display, protocols, and MCP server.
- docs/xiaolu-mini/: Vue.js mobile app for device provisioning and control.
- partitions/: ESP-IDF partition tables for firmware and assets.
- scripts/: Build and packaging utilities for assets, audio, and conversions.

```mermaid
graph TB
subgraph "Embedded Firmware (ESP32-S3)"
A["main/main.cc<br/>Entry point"]
B["main/application.cc<br/>Application lifecycle"]
C["main/boards/lulu-esp32s3/<br/>LULU board implementation"]
D["main/audio/audio_service.cc<br/>Audio pipeline"]
E["main/display/emote_display.cc<br/>EAF/LCD display"]
F["main/mcp_server.cc<br/>MCP protocol server"]
G["main/protocols/mqtt_protocol.h<br/>MQTT/WebSocket protocol"]
H["main/boards/common/wifi_board.h<br/>WiFi provisioning"]
end
subgraph "Mobile Interface (Vue.js)"
M["docs/xiaolu-mini/utils/blufi.js<br/>BluFi BLE provisioning"]
end
A --> B
B --> C
B --> D
B --> E
B --> F
B --> G
C --> H
H --> M
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [audio_service.cc](../../../main/audio/audio_service.cc), [emote_display.cc](../../../main/display/emote_display.cc), [mcp_server.cc](../../../main/mcp_server.cc), [wifi_board.h](../../../main/boards/common/wifi_board.h), [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review]*
## Core Components
- Application lifecycle: Initializes NVS, displays UI, loads assets, starts audio service, handles network events, and manages state transitions.
- LULU board: Implements board-specific hardware (display, audio codec, buttons, camera, XGO servo control, IMU) and exposes MCP tools.
- Audio service: Manages Opus encoding/decoding, wake word detection, voice processing, and audio I/O with power-aware resampling.
- Display: Renders EAF animations and status messages on the GC9A01 LCD.
- Protocols: Supports MQTT/WebSocket for cloud audio streaming and control.
- MCP server: Exposes a tool-based API for device control and diagnostics.

Practical examples:
- Offline wake word detection triggers audio channel opening and conversation flow.
- Cloud ASR/TTS integrates via protocol handlers; incoming audio packets are decoded and rendered as speech.
- EAF animations play for emotions and notifications; camera preview can be shown on screen.
- 5-axis servo control enables actions like sitting, waving, and posture adjustments.

## Architecture Overview
The system architecture combines an ESP32-S3 embedded firmware with a Vue.js mobile companion app. The embedded firmware orchestrates audio, display, servo control, and network connectivity, while the mobile app provides provisioning and control via BluFi and MCP.

```mermaid
graph TB
subgraph "Embedded Firmware"
App["Application<br/>main/application.cc"]
Board["LULU Board<br/>boards/lulu-esp32s3"]
Audio["Audio Service<br/>audio/audio_service.cc"]
Display["Display<br/>display/emote_display.cc"]
MCP["MCP Server<br/>mcp_server.cc"]
Proto["Protocols<br/>mqtt_protocol.h"]
WiFi["WiFi Board<br/>boards/common/wifi_board.h"]
end
subgraph "Mobile Companion"
BluFi["BluFi Utils<br/>docs/xiaolu-mini/utils/blufi.js"]
end
App --> Board
App --> Audio
App --> Display
App --> MCP
App --> Proto
Board --> WiFi
WiFi <- --> BluFi
```

*Source: [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [audio_service.cc](../../../main/audio/audio_service.cc), [emote_display.cc](../../../main/display/emote_display.cc), [mcp_server.cc](../../../main/mcp_server.cc), [wifi_board.h](../../../main/boards/common/wifi_board.h), [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review]*
## Detailed Component Analysis

### Embedded Firmware Lifecycle and State Machine
The embedded firmware initializes NVS, sets up the UI, loads assets, starts audio, and manages device states (starting, activating, idle, listening, speaking, connecting, etc.). It reacts to network events, audio events, and user interactions.

```mermaid
sequenceDiagram
participant Boot as "app_main"
participant App as "Application"
participant Board as "LULU Board"
participant Audio as "AudioService"
participant Display as "EmoteDisplay"
participant Proto as "Protocol"
Boot->>App : Initialize()
App->>Board : GetDisplay()
Board-->>App : Display*
App->>Display : SetupUI()
App->>Board : GetAudioCodec()
Board-->>App : AudioCodec*
App->>Audio : Initialize(codec)
App->>Audio : Start()
App->>Board : CheckCalibration(display, audio)
App->>Board : StartNetwork()
App->>Proto : InitializeProtocol()
App->>Display : UpdateStatusBar()
App->>App : Run() loop
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [audio_service.cc](../../../main/audio/audio_service.cc), [emote_display.cc](../../../main/display/emote_display.cc)*
### Audio Pipeline: Wake Word Detection, Voice Processing, and Cloud ASR/TTS
The audio service manages Opus encoding/decoding, wake word detection, and voice processing. It feeds audio frames to wake word and audio processor, encodes for transmission, and decodes incoming audio for playback.

```mermaid
flowchart TD
Start(["AudioService::Start"]) --> Init["Initialize codec and Opus encoder/decoder"]
Init --> Tasks["Create audio input/output/codec tasks"]
Tasks --> Input["AudioInputTask: read frames"]
Input --> WWD{"Wake word enabled?"}
WWD --> |Yes| FeedWWD["Feed to wake word model"]
WWD --> |No| Proc{"Voice processing enabled?"}
Proc --> |Yes| FeedProc["Feed to audio processor"]
Proc --> |No| Loop["Wait for events"]
FeedWWD --> Encode["OpusCodecTask: encode frames"]
FeedProc --> Encode
Encode --> Send["Send queue available"]
Send --> Loop
Loop --> Output["AudioOutputTask: render PCM"]
Output --> Decode["OpusCodecTask: decode packets"]
Decode --> Playback["Playback queue"]
Playback --> Loop
```

*Source: [audio_service.cc](../../../main/audio/audio_service.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [audio_service.cc](../../../main/audio/audio_service.cc)*
### EAF Animation Playback and Display Management
The EmoteDisplay component renders EAF animations and status messages on the GC9A01 LCD. It supports setting emotions, notifications, and preview images.

```mermaid
classDiagram
class EmoteDisplay {
+SetEmotion(name)
+SetChatMessage(role, content)
+SetStatus(status)
+ShowNotification(text, duration_ms)
+SetPreviewRgb565(data, width, height, stride)
+RefreshAll()
}
class LULUBoard {
+GetDisplay()
+OnStartup()
+OnInitializationComplete()
+CheckCalibration(display, audio)
}
LULUBoard --> EmoteDisplay : "provides"
```

*Source: [emote_display.cc](../../../main/display/emote_display.cc), [emote_display.cc](../../../main/display/emote_display.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]*
### 5-Axis Servo Control and Actions (XGO Protocol)
The LULU board implements XGO protocol-based servo control for 5-axis movement and predefined actions. It exposes MCP tools for movement, calibration, and actions.

```mermaid
sequenceDiagram
participant App as "Application"
participant Board as "LULU Board"
participant XGO as "XGO Control"
participant IMU as "IMU"
App->>Board : SetDogSpeed(vx, vyaw, time)
Board->>XGO : xgo_control()
XGO-->>Board : Update motor positions
Board->>IMU : imu_read_once()
IMU-->>Board : roll/pitch/yaw
Board-->>App : Action status
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.h — review]*
### BluFi WiFi Provisioning (Mobile App to Device)
The mobile app uses BluFi BLE protocol to provision WiFi credentials to the device. The embedded firmware integrates with the WiFi board to enter and exit configuration mode.

```mermaid
sequenceDiagram
participant Mobile as "Vue.js App"
participant BluFi as "BluFi Utils"
participant Board as "WiFi Board"
participant App as "Application"
Mobile->>BluFi : Build frames and scan WiFi
BluFi-->>Board : Send credentials via BLE
Board->>Board : EnterWifiConfigMode()
Board->>App : NotifyWifiConnected(ssid)
App->>App : HandleNetworkConnectedEvent()
App->>App : InitializeProtocol()
```

*Source: [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review], [wifi_board.h](../../../main/boards/common/wifi_board.h), [application.cc](../../../main/application.cc)*
### MCP Protocol and Tool-Based Control
The MCP server exposes tools for device control and diagnostics. Tools include device status, audio/video/screen controls, camera operations, and system functions.

```mermaid
flowchart TD
Start(["MCP Message"]) --> Parse["Parse JSONRPC"]
Parse --> Method{"Method"}
Method --> |initialize| Init["Reply server info and capabilities"]
Method --> |"tools/list"| List["Build tools list"]
Method --> |"tools/call"| Call["Validate args and call tool"]
Call --> Reply["Reply result or error"]
List --> Reply
Init --> Reply
```

*Source: [mcp_server.cc](../../../main/mcp_server.cc), [mcp_server.cc](../../../main/mcp_server.cc), [mcp_server.cc](../../../main/mcp_server.cc)*
## Dependency Analysis
The embedded firmware relies on a layered architecture:
- Application depends on Board, Display, AudioService, MCP server, and Protocols.
- Board abstraction encapsulates hardware specifics (display, audio codec, buttons, camera, XGO).
- AudioService depends on codec and Opus libraries for encoding/decoding.
- Protocols abstract MQTT/WebSocket communication for cloud services.
- WiFi board integrates BluFi provisioning and network state management.

```mermaid
graph LR
Application["Application"] --> Board["Board (LULU)"]
Application --> Audio["AudioService"]
Application --> Display["EmoteDisplay"]
Application --> MCP["McpServer"]
Application --> Proto["Protocol (MQTT/WebSocket)"]
Board --> WiFi["WifiBoard"]
WiFi --> BluFi["BluFi Utils"]
```

*Source: [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [audio_service.cc](../../../main/audio/audio_service.cc), [emote_display.cc](../../../main/display/emote_display.cc), [mcp_server.cc](../../../main/mcp_server.cc), [wifi_board.h](../../../main/boards/common/wifi_board.h), [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review]*
## Performance Considerations
- Power-aware audio: Audio input/output are automatically powered down after inactivity to conserve energy.
- Resampling: Automatic resampling between decoder/sample rates ensures compatibility with device output.
- Task placement: Audio tasks use PSRAM to reduce CPU load and improve stability.
- Queue limits: Enforced limits on encode/decode/send queues prevent memory pressure and stalls.
- IMU and XGO tasks: Separate periodic tasks manage servo control and sensor reads efficiently.


## Troubleshooting Guide
Common issues and resolutions:
- WiFi scanning timeouts: AP list is limited and sorted by signal strength.
- Slow wake word response: Ensure emotion updates occur after enabling voice processing.
- Servo jitter: Verify calibration values and power stability.

## Conclusion
RIG-Puppy delivers a cohesive embedded AI assistant platform combining ESP32-S3 firmware and a Vue.js mobile companion. Its architecture emphasizes modularity, real-time audio processing, expressive EAF animations, precise servo control, and seamless WiFi provisioning. The MCP framework enables extensible tool-based control, while cloud protocols support ASR/TTS workflows. This foundation allows rapid development of robot dog behaviors, integrations, and user experiences.

## References
- [README.md](../../../README.md)
- [main.cc](../../../main/main.cc)
- [application.cc](../../../main/application.cc)
- [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]
- [audio_service.cc](../../../main/audio/audio_service.cc)
- [emote_display.cc](../../../main/display/emote_display.cc)
- [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo.h — review]
- [mcp_server.cc](../../../main/mcp_server.cc)
- [wifi_board.h](../../../main/boards/common/wifi_board.h)
- [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h)
- [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]
