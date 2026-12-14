# Introduction and Purpose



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
RIG-Puppy is an open-source embedded AI assistant built around a standard robot dog (XGO-style) to deliver an intelligent, expressive, and interactive companion. It transforms the robot dog into a capable conversational agent with voice interaction, facial expression playback, and autonomous movement, all running on a compact embedded platform.

Mission and core objectives:
- Voice-first interaction: Offline wake word detection, far-field voice capture, VAD-driven speech segmentation, and cloud-based ASR/TTS for natural dialogue.
- Expressive communication: Real-time EAF/LVGL-based facial animations and status indicators synchronized with conversation and system states.
- Autonomous motion: Precise 5-axis servo control, pre-defined actions, and IMU-assisted head-following behavior.
- Full offline capability: Local wake word detection and UI rendering, with optional cloud services for ASR/TTS and LLM orchestration.
- Educational empowerment: A practical, hands-on platform for embedded developers, robotics enthusiasts, and AI researchers to learn and experiment with real-time audio, display, motion control, and networking on constrained hardware.

Target audience:
- Embedded developers: Building real-time systems, managing audio/video pipelines, and optimizing resource-constrained environments.
- Robotics enthusiasts: Exploring locomotion control, sensor fusion, and expressive actuators in a fun, tangible form factor.
- AI researchers: Experimenting with speech processing, NLU/NLG, and multimodal interaction on edge devices.

Platform positioning:
- Open-source embedded AI assistant with a focus on accessibility and reproducibility.
- Designed for rapid prototyping and education, with modular components and clear separation of concerns across audio, display, motion, and networking.

## Project Structure
The repository is organized around a layered embedded architecture:
- Application layer orchestrates lifecycle, state transitions, and event-driven workflows.
- Board abstraction encapsulates hardware-specific drivers (display, audio codec, motors, sensors).
- Audio pipeline handles encoding, decoding, VAD, wake word detection, and streaming.
- Display subsystem renders UI, notifications, and animated expressions via LVGL.
- Protocols and OTA manage connectivity, device activation, and remote updates.
- Scripts and tools support asset packaging, model conversion, and firmware builds.

```mermaid
graph TB
subgraph "Embedded Firmware"
A["Application<br/>main.cc + application.cc"]
B["Board Abstraction<br/>lulu-esp32s3.cc"]
C["Audio Pipeline<br/>audio_service.cc"]
D["Display Subsystem<br/>lvgl_display.cc"]
E["Protocols & OTA<br/>MQTT/WebSocket + OTA"]
end
subgraph "Hardware"
H1["ESP32-S3 SoC"]
H2["Peripherals<br/>Audio Codec, LCD, UART, GPIO"]
end
A --> B
A --> C
A --> D
A --> E
B --> H2
C --> H2
D --> H2
E --> H2
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [audio_service.cc](../../../main/audio/audio_service.cc), [lvgl_display.cc](../../../main/display/lvgl_display/lvgl_display.cc)*
## Core Components
- Application core: Initializes subsystems, manages device states, and coordinates audio, display, and protocol events.
- Board abstraction: Encapsulates display, audio codec, buttons, camera, servo control, and IMU; exposes standardized APIs for higher layers.
- Audio service: Provides Opus encode/decode, VAD, wake word detection, resampling, and audio I/O tasks.
- Display subsystem: LVGL-based UI with status bars, notifications, and animated expressions.
- Protocols and OTA: MQTT/WebSocket audio channels, device activation, and firmware upgrades.

Key capabilities highlighted by the codebase:
- Voice interaction: Wake word detection, VAD, ASR/TTS integration, and audio streaming.
- Facial expressions: EAF playback and emotion switching synchronized with conversation and system events.
- Motion control: 5-axis servo control, calibration, actions, and IMU-based head following.
- Networking: BluFi Wi-Fi provisioning, OTA, and device activation.

## Architecture Overview
The runtime architecture centers on a main event loop that reacts to audio events, network state changes, and device state transitions. The board abstraction isolates hardware specifics, while the audio and display subsystems provide modular services.

```mermaid
sequenceDiagram
participant Boot as "Boot (main.cc)"
participant App as "Application (application.cc)"
participant Board as "Board (lulu-esp32s3.cc)"
participant Audio as "AudioService (audio_service.cc)"
participant Display as "LVGL Display (lvgl_display.cc)"
participant Proto as "Protocol (MQTT/WebSocket)"
Boot->>App : Initialize()
App->>Board : GetDisplay()/GetAudioCodec()
App->>Display : SetupUI()
App->>Audio : Initialize() + Start()
App->>Board : OnStartup() + CheckCalibration()
App->>Board : StartNetwork()
Board-->>App : Network events
App->>Proto : InitializeProtocol() + Start()
App->>App : Run() event loop
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [audio_service.cc](../../../main/audio/audio_service.cc), [lvgl_display.cc](../../../main/display/lvgl_display/lvgl_display.cc)*
## Detailed Component Analysis

### Hardware Platform: ESP32-S3
- MCU: ESP32-S3 (N16R8) with integrated PSRAM and Wi-Fi/Bluetooth.
- Storage: Flash partitioning tailored for assets and firmware.
- Peripherals: I2S audio interface, SPI LCD (GC9A01), UART for servo control, GPIO for buttons and laser, and optional camera.

### Software Stack
- ESP-IDF: Build system, RTOS, and peripheral drivers.
- LVGL: Lightweight graphics library for UI and animated expressions.
- Audio: Opus codec, VAD, wake word detection, and resampling via ESP-Audio components.
- Protocols: MQTT/WebSocket for audio streaming and device control.
- Asset pipeline: SPIFFS/mmap assets for animations and sounds.

### Voice Interaction Pipeline
- Wake word detection and VAD drive conversation initiation and termination.
- Audio encoding/decoding with Opus, resampling to match codec capabilities.
- Streaming to MQTT/WebSocket audio channel for ASR/TTS and LLM orchestration.

```mermaid
flowchart TD
Start(["Audio Input"]) --> DetectWW["Wake Word Detection"]
DetectWW --> |Detected| OpenChan["Open Audio Channel"]
DetectWW --> |Not Detected| Idle["Idle"]
OpenChan --> VAD["Voice Activity Detection"]
VAD --> |Start| Encode["Opus Encode"]
VAD --> |Stop| CloseChan["Close Audio Channel"]
Encode --> Send["Send to Protocol"]
Send --> Decode["Opus Decode"]
Decode --> Render["Render to Speaker"]
CloseChan --> Idle
```

*Source: [audio_service.cc](../../../main/audio/audio_service.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc)*
### Facial Expressions and Display
- Animated expressions rendered via LVGL-based EmoteDisplay.
- Status messages, notifications, and battery/network indicators.
- Emotion synchronization with audio and protocol events.

### Motion Control and IMU
- 5-axis servo control via UART to XGO servos.
- Calibration workflow and stall detection with automatic recovery.
- IMU-assisted head-following behavior.

### Networking and OTA
- BluFi Wi-Fi provisioning and device activation.
- MQTT/WebSocket audio channel selection based on OTA configuration.
- Remote firmware and asset upgrades with progress reporting.

## Dependency Analysis
The project leverages ESP-IDF and a curated set of ESP-Components for audio, display, camera, and sensors. Partition tables and SDK defaults optimize memory footprint and performance for the ESP32-S3.

```mermaid
graph LR
IDF["ESP-IDF Build System"]
Comp["ESP-Components (idf_component.yml)"]
Part["Partition Table (CSV)"]
SDK["SDK Defaults (sdkconfig.defaults)"]
IDF --> Comp
IDF --> Part
IDF --> SDK
```

*Source: [CMakeLists.txt](../../../CMakeLists.txt), [idf_component.yml](../../../main/idf_component.yml), [sdkconfig.defaults](../../../sdkconfig.defaults)*
## Performance Considerations
- Memory optimization: Minimal component build, PSRAM allocation for audio tasks, and compressed assets.
- Power-aware display updates: PM locks and periodic status updates to balance responsiveness and power.
- Audio quality: Resampling and VAD tuning for robust far-field performance.
- Stability: Long-running tests validate reliability under continuous operation and repeated interactions.


## Troubleshooting Guide
Common issues and resolutions derived from the codebase:
- WiFi scanning timeouts: Limited AP list size and signal-based ordering to improve UX.
- Slow wake response: Ensure emotion updates occur after enabling voice processing.
- Servo jitter: Verify calibration values and power stability.

## Conclusion
RIG-Puppy demonstrates how modern embedded technologies can be combined to create an accessible, expressive, and capable AI assistant on a robot dog. By leveraging ESP32-S3, ESP-IDF, LVGL, and a modular audio pipeline, it offers a practical platform for experimentation and learning. Its open-source nature and emphasis on offline-first capabilities position it as a strong educational and development resource for embedded AI robotics.

## References
- [README.md](../../../README.md)
- [main.cc](../../../main/main.cc)
- [application.cc](../../../main/application.cc)
- [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]
- [lvgl_display.cc](../../../main/display/lvgl_display/lvgl_display.cc)
- [audio_service.cc](../../../main/audio/audio_service.cc)
- [CMakeLists.txt](../../../CMakeLists.txt)
- [sdkconfig.defaults](../../../sdkconfig.defaults)
- [idf_component.yml](../../../main/idf_component.yml)
- [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]
- [UNRESOLVED: docs/RIG-Puppy-TestList.md — review]
