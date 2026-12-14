# System Architecture Overview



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
This document presents the high-level system architecture of RIG-Puppy, a smart robotic dog platform integrating ESP32-S3 embedded firmware with a Vue.js-based mobile interface. The embedded firmware implements real-time audio processing, LVGL-driven graphics, and device control via MQTT/WebSocket protocols. The mobile interface (built with uni-app) enables device configuration, control, and monitoring. Communication pathways include Bluetooth LE for initial Wi-Fi provisioning, local Wi-Fi for ongoing operations, and optional cellular connectivity. Asset management leverages SPIFFS partitions for model storage and OTA updates.

## Project Structure
The repository is organized into:
- Embedded firmware under main/: application lifecycle, audio processing, display, protocols, OTA, and board-specific implementations
- Mobile interface under docs/xiaolu-mini/: Vue.js pages, services, and utilities for device configuration and control
- Scripts under scripts/: asset packaging, conversion, and release automation
- Partitions under partitions/: partition tables for firmware and assets

```mermaid
graph TB
subgraph "Embedded Firmware (ESP32-S3)"
A_Main["main/main.cc"]
A_App["main/application.cc"]
A_Audio["main/audio/audio_service.cc"]
A_Display["LVGL Display Layer"]
A_Assets["SPIFFS Assets"]
A_ProtoMQTT["MQTT Protocol"]
A_ProtoWS["WebSocket Protocol"]
A_OTA["OTA Management"]
A_Board["Board Implementation<br/>Lulu ESP32-S3"]
end
subgraph "Mobile Interface (Vue.js uni-app)"
M_UI["Vue Pages & Services"]
M_Utils["Utility Modules"]
end
subgraph "Communication"
C_BLE["Bluetooth LE (BluFi)"]
C_WIFI["Wi-Fi (STA/AP)"]
C_NET["Local Network"]
end
A_Main --> A_App
A_App --> A_Audio
A_App --> A_Display
A_App --> A_Assets
A_App --> A_ProtoMQTT
A_App --> A_ProtoWS
A_App --> A_OTA
A_App --> A_Board
A_Board --> C_BLE
A_Board --> C_WIFI
A_ProtoMQTT --> C_NET
A_ProtoWS --> C_NET
M_UI --> C_WIFI
M_Utils --> C_WIFI
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [assets.cc](../../../main/assets.cc), [ota.cc](../../../main/ota.cc), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
## Core Components
- Application Lifecycle: Initializes NVS, board, display, audio, network, and state machine; drives event loop and protocol activation
- Audio Service: Real-time Opus encoding/decoding, resampling, wake-word detection, and audio processor pipeline
- Protocols: MQTT and WebSocket clients supporting audio streaming and JSON control messages
- Assets Management: SPIFFS partition mapping, checksum verification, and runtime asset loading
- OTA Management: Version checking, firmware upgrade, activation handshake, and server time sync
- Board Abstraction: Lulu ESP32-S3 implementation with display, camera, buttons, motors, and IMU
- Mobile Interface: uni-app pages and services for device configuration and control

## Architecture Overview
The system follows a layered architecture:
- Hardware Abstraction Layer (HAL): Board implementations encapsulate peripherals (display, audio codec, camera, buttons, motors, IMU)
- Application Layer: Central orchestration of UI, audio processing, protocols, OTA, and state machine
- Transport Layer: MQTT and WebSocket protocols for audio streaming and control
- Asset Layer: SPIFFS partition for models and UI assets with checksum validation
- Mobile Interface Layer: uni-app-based web app for device configuration and control

```mermaid
graph TB
subgraph "Hardware Abstraction"
HAL_Board["Board (Lulu ESP32-S3)"]
HAL_Display["Display (LVGL)"]
HAL_Audio["Audio Codec"]
HAL_Periph["Peripherals<br/>Buttons/Motors/IMU/Camera"]
end
subgraph "Application"
App_Core["Application"]
App_State["State Machine"]
App_Audio["Audio Service"]
App_Assets["Assets Manager"]
App_OTA["OTA Manager"]
App_Protocols["Protocols<br/>MQTT/WebSocket"]
end
subgraph "Transport"
Net_BLE["Bluetooth LE (BluFi)"]
Net_WIFI["Wi-Fi"]
Net_Net["Network Stack"]
end
HAL_Board --> HAL_Display
HAL_Board --> HAL_Audio
HAL_Board --> HAL_Periph
App_Core --> App_State
App_Core --> App_Audio
App_Core --> App_Assets
App_Core --> App_OTA
App_Core --> App_Protocols
App_Core --> Net_BLE
App_Core --> Net_WIFI
Net_WIFI --> Net_Net
App_Protocols --> Net_Net
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [application.cc](../../../main/application.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [assets.cc](../../../main/assets.cc), [ota.cc](../../../main/ota.cc), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
## Detailed Component Analysis

### Embedded Firmware Initialization Flow
The firmware entry point initializes NVS, creates the Application singleton, and starts the main event loop.

```mermaid
sequenceDiagram
participant Boot as "Bootloader"
participant Main as "main/main.cc"
participant App as "Application"
participant Board as "Board (Lulu ESP32-S3)"
Boot->>Main : app_main()
Main->>App : Application : : GetInstance()
Main->>App : Initialize()
App->>Board : GetDisplay()/GetAudioCodec()
App->>App : Initialize Audio Service
App->>Board : StartNetwork()
App->>App : Run() (event loop)
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]*
### Audio Processing Pipeline
Real-time audio processing integrates capture, preprocessing, wake-word detection, encoding, and playback.

```mermaid
flowchart TD
Start(["Audio Input"]) --> Capture["Capture PCM Frames"]
Capture --> Preprocess["Audio Processor / AEC"]
Preprocess --> DetectWW["Wake Word Detection"]
DetectWW --> Encode["Opus Encode"]
Encode --> QueueSend["Send Queue"]
QueueSend --> Transport["MQTT/WebSocket Transport"]
Transport --> Decode["Opus Decode"]
Decode --> Resample["Resample to Codec Rate"]
Resample --> Output["Audio Output"]
Output --> End(["Audio Playback"])
```

*Source: [audio_service.cc](../../../main/audio/audio_service.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)*
### Protocol Selection and Activation
The Application selects MQTT or WebSocket based on OTA configuration and manages audio channel lifecycle.

```mermaid
sequenceDiagram
participant App as "Application"
participant OTA as "OTA Manager"
participant Proto as "Protocol (MQTT/WS)"
participant Server as "Server"
App->>OTA : CheckVersion()
OTA-->>App : Config (MQTT/WS) + Firmware URL
App->>App : InitializeProtocol()
alt MQTT selected
App->>Proto : MqttProtocol
else WebSocket selected
App->>Proto : WebsocketProtocol
end
App->>Proto : OpenAudioChannel()
Proto->>Server : Hello (features, audio params)
Server-->>Proto : Server Hello (session, UDP/WS)
Proto-->>App : OnAudioChannelOpened
App->>Proto : Send Audio Packets
Server-->>Proto : Incoming Audio Packets
Proto-->>App : OnIncomingAudio
App->>App : Handle State Transitions
```

*Source: [application.cc](../../../main/application.cc), [ota.cc](../../../main/ota.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)*
### Asset Management and OTA Updates
SPIFFS partition is mapped and validated; assets are applied and upgraded via HTTP downloads.

```mermaid
flowchart TD
A_Start(["Initialize Partition"]) --> A_Find["Find Assets Partition"]
A_Find --> A_MMap["Map Partition (SPIFFS)"]
A_MMap --> A_Checksum["Verify Checksum"]
A_Checksum --> A_Apply["Apply Assets (Theme/Fonts/Emotes)"]
A_Apply --> A_SR["Load SR Models"]
A_SR --> A_End(["Assets Ready"])
B_Update(["OTA Upgrade"]) --> B_HTTP["HTTP Download"]
B_HTTP --> B_Write["Erase & Write Partition"]
B_Write --> B_Reinit["Reinitialize Partition"]
B_Reinit --> B_Apply
```

*Source: [assets.cc](../../../main/assets.cc), [assets.cc](../../../main/assets.cc), [assets.cc](../../../main/assets.cc), [ota.cc](../../../main/ota.cc)*
### Bluetooth LE Provisioning (BluFi)
Initial Wi-Fi provisioning uses Bluetooth LE to securely exchange credentials and connect to the network.

```mermaid
sequenceDiagram
participant Phone as "Phone App"
participant BLE as "BluFi (BLE)"
participant WiFi as "Wi-Fi Manager"
participant Board as "Board"
Phone->>BLE : Connect & Pair
BLE->>BLE : Security Negotiation (DH/AES)
Phone->>BLE : Send SSID/Password
BLE->>WiFi : Configure Credentials
WiFi->>Board : Start Station/AP
Board-->>BLE : Connection Status
BLE-->>Phone : Provisioning Result
```

*Source: [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
### Board Abstraction: Lulu ESP32-S3
The board implementation wires peripherals, displays, and controls, and exposes device status JSON.

```mermaid
classDiagram
class Board {
+GetDisplay()
+GetAudioCodec()
+GetCamera()
+GetBacklight()
+GetDeviceStatusJson()
+StartNetwork()
+SetNetworkEventCallback(cb)
}
class LuluEsp32s3Board {
-display_
-camera_
-boot_button_
+GetDisplay()
+GetAudioCodec()
+GetCamera()
+GetBacklight()
+GetDeviceStatusJson()
+OnStartup()
+OnInitializationComplete()
+CheckCalibration(display,audio)
}
Board <|-- LuluEsp32s3Board
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]*
## Dependency Analysis
The build system dynamically selects board implementations and audio components based on Kconfig options. The Application depends on Board, AudioService, Protocols, Assets, OTA, and Settings.

```mermaid
graph TB
CMake["main/CMakeLists.txt"]
App["main/application.cc"]
BoardSel["Board Selection<br/>Lulu ESP32-S3"]
AudioSel["Audio Components<br/>AFE/No-AFE"]
ProtoSel["Protocol Selection<br/>MQTT/WebSocket"]
AssetsSel["SPIFFS Assets"]
CMake --> BoardSel
CMake --> AudioSel
CMake --> ProtoSel
CMake --> AssetsSel
App --> BoardSel
App --> AudioSel
App --> ProtoSel
App --> AssetsSel
```

*Source: [CMakeLists.txt](../../../main/CMakeLists.txt), [application.cc](../../../main/application.cc)*
## Performance Considerations
- Audio processing utilizes PSRAM-backed task stacks and resampling to maintain low latency
- Event-driven architecture with FreeRTOS event groups minimizes blocking and maximizes responsiveness
- OTA and assets upgrades leverage sector-erase writes and checksum validation to ensure reliability
- Power management toggles codec input/output to reduce power consumption when idle


## Troubleshooting Guide
- Network connectivity issues: Monitor Wi-Fi scanning and connection events; verify BluFi provisioning and server reachability
- Audio quality problems: Check sample rate mismatches and resampling; validate AEC settings and VAD behavior
- OTA failures: Confirm partition size, checksum, and server responses; ensure proper rollback marking
- Asset loading errors: Verify SPIFFS partition presence and checksum validity; confirm index.json correctness

## Conclusion
RIG-Puppy’s architecture cleanly separates hardware abstraction, application logic, and user interface concerns. The ESP32-S3 firmware provides robust real-time audio processing, flexible protocol support, and reliable asset/OTA management. The uni-app-based mobile interface offers intuitive device configuration and control. The system’s modular design facilitates extensibility and maintenance across firmware and mobile components.

## References
- [README.md](../../../README.md)
- [main.cc](../../../main/main.cc)
- [application.cc](../../../main/application.cc)
- [CMakeLists.txt](../../../main/CMakeLists.txt)
- [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]
- [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc)
- [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)
- [assets.cc](../../../main/assets.cc)
- [ota.cc](../../../main/ota.cc)
- [audio_service.cc](../../../main/audio/audio_service.cc)
- [blufi.cpp](../../../main/boards/common/blufi.cpp)
