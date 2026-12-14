# Troubleshooting and FAQ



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
This document provides a comprehensive troubleshooting guide for the RIG-Puppy robot dog firmware. It focuses on diagnosing and resolving hardware connectivity issues, audio processing failures, and display rendering problems. It also covers log analysis techniques using ESP-IDF monitor filtering and TAG-based debugging, step-by-step solutions for WiFi provisioning failures, OTA update problems, and device activation issues, plus performance optimization strategies for memory usage, CPU utilization, and battery life. Finally, it includes preventive maintenance guidelines, system health monitoring, and recovery procedures for critical failures.

## Project Structure
The firmware is organized around a main application loop, audio pipeline, display abstraction, OTA and activation logic, and board-specific integrations. Key areas include:
- Application orchestration and state machine
- Audio capture, processing, encoding/decoding, and playback
- Display abstraction and UI updates
- OTA upgrade and device activation
- Board-level hardware integration and settings storage

```mermaid
graph TB
A["main.cc<br/>Entry point"] --> B["application.cc<br/>Main loop & state machine"]
B --> C["audio_service.cc<br/>Audio pipeline"]
B --> D["display.cc<br/>Display abstraction"]
B --> E["ota.cc<br/>OTA & activation"]
B --> F["board.cc<br/>Board integration"]
B --> G["system_info.cc<br/>System metrics"]
B --> H["settings.cc<br/>NVS-backed settings"]
```

*Source: [main.cc](../../main/main.cc), [application.cc](../../main/application.cc), [audio_service.cc](../../main/audio/audio_service.cc), [display.cc](../../main/display/display.cc), [ota.cc](../../main/ota.cc), [board.cc](../../main/boards/common/board.cc), [system_info.cc](../../main/system_info.cc), [settings.cc](../../main/settings.cc)*
## Core Components
- Application: Initializes subsystems, sets up UI, starts network, and drives state transitions and event handling.
- AudioService: Manages audio input/output tasks, Opus encode/decode, wake word detection, and power-aware codec control.
- Display: Abstraction for status, notifications, emotions, chat messages, and power save mode.
- OTA: Version checking, activation via HMAC challenge, firmware upgrade, and server time sync.
- Board: UUID generation, system info JSON assembly, and board-specific hardware hooks.
- SystemInfo: Heap statistics, task CPU usage, PM locks, and optional IMU status.
- Settings: NVS namespace wrapper for persistent configuration.

## Architecture Overview
The system uses FreeRTOS tasks and event groups to coordinate audio, networking, and UI updates. The application loop waits on event bits and dispatches handlers for network events, audio callbacks, and periodic clock ticks. AudioService runs three concurrent tasks: input, opus codec, and output. Display and LED are updated through callbacks and scheduled tasks.

```mermaid
sequenceDiagram
participant APP as "Application"
participant EVT as "EventGroup"
participant AUD as "AudioService"
participant NET as "Network/Protocol"
participant DIS as "Display"
APP->>EVT : "Set bits for SEND_AUDIO/WAKE_WORD/VAD/CLOCK"
EVT-->>APP : "Wake up on bits"
APP->>AUD : "PopPacketFromSendQueue()"
AUD-->>APP : "AudioStreamPacket"
APP->>NET : "SendAudio(packet)"
NET-->>APP : "Ack/Error"
APP->>DIS : "UpdateStatusBar()/SetEmotion()/SetChatMessage()"
```

*Source: [application.cc](../../main/application.cc), [audio_service.cc](../../main/audio/audio_service.cc)*
## Detailed Component Analysis

### Audio Pipeline
The audio pipeline consists of:
- AudioInputTask: Reads PCM from codec, optionally resamples, and feeds to wake word or audio processor.
- OpusCodecTask: Encodes PCM to Opus for sending and decodes Opus to PCM for playback.
- AudioOutputTask: Outputs PCM to codec and manages power gating.
- Power management: Timer-based disabling of ADC/DAC after inactivity.

```mermaid
flowchart TD
Start(["Audio input"]) --> Read["ReadAudioData()<br/>Capture PCM"]
Read --> Resample{"Input rate == 16kHz?"}
Resample --> |No| DoResample["Resample to 16kHz"]
Resample --> |Yes| SkipResample["Skip resample"]
DoResample --> Proc["AudioProcessor / WakeWord"]
SkipResample --> Proc
Proc --> Encode["OpusCodecTask<br/>Encode to Opus"]
Encode --> Send["audio_send_queue_"]
Send --> Net["Network"]
Net --> Recv["Incoming Opus"]
Recv --> Decode["OpusCodecTask<br/>Decode to PCM"]
Decode --> Play["AudioOutputTask<br/>Output to codec"]
Play --> End(["Audio output"])
```

*Source: [audio_service.cc](../../main/audio/audio_service.cc), [audio_service.cc](../../main/audio/audio_service.cc), [audio_service.cc](../../main/audio/audio_service.cc)*
### State Machine and UI Updates
The device state machine defines valid transitions among states such as starting, wifi_configuring, idle, connecting, listening, speaking, upgrading, activating, audio_testing, fatal_error, and invalid_state. Application handlers react to network events and update the display accordingly.

```mermaid
stateDiagram-v2
[*] --> Starting
Starting --> WifiConfiguring : "enter config"
Starting --> Activating : "start activation"
WifiConfiguring --> Activating : "connected"
WifiConfiguring --> AudioTesting : "toggle"
AudioTesting --> WifiConfiguring : "exit"
Activating --> Upgrading : "new firmware"
Activating --> Idle : "done"
Idle --> Connecting : "open channel"
Connecting --> Listening : "success"
Connecting --> Idle : "fail"
Listening --> Speaking : "start speaking"
Speaking --> Listening : "stop speaking"
Speaking --> Idle : "abort"
```

*Source: [device_state_machine.cc](../../main/device_state_machine.cc), [application.cc](../../main/application.cc)*
### OTA and Activation
OTA checks version, parses MQTT/WebSocket configuration, and optionally sets system time. Activation performs HMAC-based challenge-response using efuse-provided serial number when available. Firmware upgrade writes sequentially to the next OTA partition and sets boot partition.

```mermaid
sequenceDiagram
participant APP as "Application"
participant OTA as "Ota"
participant HTTP as "HTTP Client"
participant PART as "OTA Partition"
APP->>OTA : "CheckVersion()"
OTA->>HTTP : "Open(GET/POST) to ota_url"
HTTP-->>OTA : "JSON {firmware, activation, mqtt/websocket}"
OTA-->>APP : "HasNewVersion/HasActivationChallenge"
APP->>OTA : "Activate() if challenge"
OTA->>HTTP : "POST activation payload"
HTTP-->>OTA : "200/202/4xx"
APP->>OTA : "StartUpgrade()"
OTA->>PART : "Write firmware image"
OTA-->>APP : "Success/Fail"
```

*Source: [ota.cc](../../main/ota.cc), [ota.cc](../../main/ota.cc), [ota.cc](../../main/ota.cc)*
### WiFi Provisioning and Connectivity
WiFi provisioning supports multiple modes: hotspot-based, ESP-BLUFI, and acoustic provisioning. On timeout, the system enters WiFi config mode and displays prompts. Network events trigger UI updates and state transitions.

```mermaid
sequenceDiagram
participant APP as "Application"
participant WIFI as "WifiBoard"
participant BLUFI as "Blufi"
participant DISP as "Display"
APP->>WIFI : "StartNetwork()"
WIFI-->>APP : "NetworkEvent : : Connecting/Connected/Timeout"
APP->>DISP : "ShowNotification/SetStatus"
WIFI->>WIFI : "OnWifiConnectTimeout()"
WIFI->>WIFI : "StartWifiConfigMode()"
WIFI->>BLUFI : "init() (optional)"
WIFI-->>APP : "NetworkEvent : : WifiConfigModeEnter/Exit"
APP->>DISP : "SetEmotion(\"wificonfig\")"
```

*Source: [wifi_board.cc](../../main/boards/common/wifi_board.cc), [application.cc](../../main/application.cc)*
## Dependency Analysis
- Application depends on Board, Display, AudioService, OTA, and Protocol abstractions.
- AudioService depends on AudioCodec, AudioProcessor, WakeWord, Opus encoder/decoder, and resamplers.
- OTA depends on HTTP client, NVS settings, and partition APIs.
- Board integrates system info, display, and LED abstractions.

```mermaid
graph LR
APP["Application"] --> BRD["Board"]
APP --> DSP["Display"]
APP --> AUD["AudioService"]
APP --> OTA["Ota"]
APP --> PR["Protocol"]
AUD --> AC["AudioCodec"]
AUD --> AP["AudioProcessor"]
AUD --> WW["WakeWord"]
OTA --> HTTP["HTTP Client"]
OTA --> NVS["Settings/NVS"]
```

*Source: [application.cc](../../main/application.cc), [audio_service.cc](../../main/audio/audio_service.cc), [ota.cc](../../main/ota.cc), [board.cc](../../main/boards/common/board.cc)*
## Performance Considerations
- Memory: Monitor free SRAM and minimum free heap using SystemInfo. Reduce queue sizes or disable non-critical features under memory pressure.
- CPU: Use SystemInfo.PrintTaskCpuUsage to identify heavy tasks and adjust priorities or reduce work.
- Power: Audio power gating reduces ADC/DAC usage after inactivity; ensure adequate delays to avoid thrashing.
- Audio quality: Ensure server sample rate matches device output sample rate to prevent resampling artifacts.

## Troubleshooting Guide

### Hardware Connectivity Problems
Symptoms:
- WiFi scan timeout or no networks shown
- Frequent disconnects or registration errors
- Modem-specific alerts (SIM, registration denied)

Diagnostic steps:
- Verify provisioning mode entry and UI prompts.
- Confirm network event logs and state transitions.
- Check NVS for stored credentials and reset if needed.

Resolution:
- Enter WiFi config mode on timeout and re-provision.
- Clear NVS to reset credentials and restart.
- For cellular, address SIM/PIN/registration issues indicated by alerts.

### Audio Processing Failures
Symptoms:
- No audio input/output
- Choppy or distorted playback
- Wake word not detected
- Excessive CPU usage in audio tasks

Diagnostic steps:
- Inspect audio queue depths and task logs.
- Verify codec sample rates and resampler configuration.
- Check power gating timers and codec enable/disable sequences.
- Use audio debugger to stream raw PCM to a local WAV server.

Resolution:
- Align server sample rate with device output to avoid resampling.
- Ensure adequate queue capacity and avoid blocking operations.
- Validate hardware connections and codec initialization order.

### Display Rendering Issues
Symptoms:
- Status text or notifications not updating
- Emotion or chat messages not visible
- Theme changes not applied

Diagnostic steps:
- Confirm display callbacks are invoked and logs are printed.
- Verify theme persistence in settings.
- Check board-specific display implementation.

Resolution:
- Ensure UI update tasks are scheduled and executed.
- Re-apply assets if partition is disabled or corrupted.

### WiFi Provisioning Failures
Symptoms:
- Cannot connect after provisioning
- Config mode exits without credentials
- Timeout during connection

Diagnostic steps:
- Confirm config mode entry and UI prompts.
- Validate SSID/password and web portal behavior.
- Check for timeout and automatic fallback to config mode.

Resolution:
- Retry provisioning with correct credentials.
- Clear NVS and restart if stuck.
- Switch provisioning method if one fails.

### OTA Update Problems
Symptoms:
- Version check fails repeatedly
- Activation challenge present
- Upgrade fails or image invalid

Diagnostic steps:
- Inspect HTTP status codes and JSON parsing.
- Verify efuse serial number availability and HMAC payload.
- Monitor upgrade progress and partition writes.

Resolution:
- Fix network connectivity and URL configuration.
- Complete activation challenge before upgrades.
- Retry upgrade with sufficient free space and correct image.

### Device Activation Issues
Symptoms:
- Persistent activation challenge
- Repeated NVS erasure and restart
- No protocol initialization

Diagnostic steps:
- Check efuse serial number presence.
- Validate HMAC calculation and payload.
- Confirm NVS erase and re-init behavior.

Resolution:
- Ensure device has a valid serial number for activation.
- Clear NVS and restart to reset state.
- Proceed to activation and then normal operation.

### Log Analysis Techniques
- Filter by TAGs using ESP-IDF monitor to focus on modules.
- Use periodic heap stats printing to detect leaks or fragmentation.
- Capture audio streams via UDP to a local WAV server for offline inspection.

### Performance Optimization
- Memory: Monitor free SRAM/min free heap; reduce queues or disable features.
- CPU: Identify hot tasks and adjust priorities or reduce work.
- Power: Rely on audio power gating; ensure adequate idle periods.

### Common User Scenarios
- Initial setup problems: Enter WiFi config mode, provision credentials, and confirm activation.
- Calibration failures: Re-enter calibration mode and re-adjust joints; ensure stable power.
- Communication timeouts: Verify network connectivity, retry provisioning, and check server reachability.

### Diagnostic Commands and Interpretation
- Build and flash: Use ESP-IDF targets and monitor logs.
- TAG filtering: Use grep patterns to isolate module logs.
- Heap and task stats: Use built-in helpers to diagnose resource usage.

### Escalation Procedures
- For persistent OTA failures: Erase NVS, clear activation state, and retry.
- For critical audio issues: Disable non-essential features, reduce queue sizes, and validate hardware.
- For fatal errors: Enter fatal_error state and perform a full reset.

### Preventive Maintenance and Recovery
- Periodic heap and task stats checks.
- Regular NVS commits and selective erases for recovery.
- Safe upgrade practices: validate image, ensure free space, and mark valid after reboot.

## Conclusion
This guide consolidates practical troubleshooting workflows for connectivity, audio, and display issues, along with robust log analysis and performance tuning strategies. By following the structured diagnostics and resolutions outlined here, most operational problems can be quickly identified and resolved, ensuring reliable device behavior.

## Appendices

### Quick Reference: Common TAGs and Modules
- Application, Board, Display, Ota, AudioService, WifiBoard, SystemInfo, Settings

## References
- [main.cc](../../main/main.cc)
- [application.cc](../../main/application.cc)
- [audio_service.cc](../../main/audio/audio_service.cc)
- [display.cc](../../main/display/display.cc)
- [ota.cc](../../main/ota.cc)
- [board.cc](../../main/boards/common/board.cc)
- [system_info.cc](../../main/system_info.cc)
- [settings.cc](../../main/settings.cc)
- [UNRESOLVED: scripts/audio_debug_server.py — review]
- [README.md](../../README.md)
- [README.md](../../main/audio/README.md)
- [device_state_machine.cc](../../main/device_state_machine.cc)
- [wifi_board.cc](../../main/boards/common/wifi_board.cc)
