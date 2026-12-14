# Target Audience and Use Cases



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
This document describes the target audiences and use cases for the RIG-Puppy platform. It focuses on who can benefit from this platform and how, grounded in the platform’s capabilities and codebase. The primary audiences include:
- Embedded systems developers learning ESP-IDF and real-time programming
- Robotics hobbyists interested in AI integration
- Educators teaching embedded systems and AI concepts
- Makers exploring IoT device development

Use cases span from entry-level device setup and basic voice interaction to intermediate custom behaviors and animations, and advanced applications such as custom MCP tools and protocol extensions. The platform supports diverse hardware configurations and communication protocols, enabling rapid prototyping and production-ready deployments across domains like home automation assistants, educational robotics, research prototypes for human-robot interaction, and commercial AI toys.

## Project Structure
RIG-Puppy is an ESP-IDF-based embedded application targeting ESP32-S3. The repository organizes functionality into modular components:
- Application lifecycle and state machine orchestration
- Audio pipeline for wake word detection, VAD, ASR/TTS, and playback
- Display subsystem for animated expressions and UI
- Network stack for provisioning, OTA, and protocol transport
- Board abstraction layer supporting multiple hardware variants
- MCP server for extensibility and tooling

```mermaid
graph TB
A["app_main()<br/>entry point"] --> B["Application<br/>Initialize()/Run()"]
B --> C["Board<br/>hardware abstraction"]
B --> D["AudioService<br/>codec/VAD/wake word"]
B --> E["Display<br/>expressions/UI"]
B --> F["Protocols<br/>MQTT/WebSocket"]
B --> G["MCP Server<br/>tools/extensions"]
B --> H["OTA/Assets<br/>versioning/provisioning"]
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [board.cc](../../../main/boards/common/board.cc)*
## Core Components
- Application lifecycle: Initializes hardware, loads assets, sets up audio and display, manages network and state transitions, and orchestrates protocol communication.
- Board abstraction: Provides hardware identity, optional peripherals, and calibration routines.
- Audio pipeline: Integrates wake word detection, voice activity detection, and audio streaming to remote services.
- Display subsystem: Manages expression animations and chat UI.
- Protocols: Supports MQTT and WebSocket transports for bidirectional messaging.
- MCP server: Enables runtime tooling and protocol extension via a message-driven interface.
- OTA and assets: Handles firmware upgrades, asset versioning, and resource provisioning.

These components collectively enable a wide range of use cases from simple voice assistants to complex interactive robots.

## Architecture Overview
The platform follows a modular, event-driven architecture:
- The main task initializes the Application and enters a long-running event loop.
- The Application coordinates hardware, audio, display, networking, and protocol layers.
- The Board abstraction isolates hardware differences across supported targets.
- The MCP server exposes a common toolset and accepts user-defined tools for extensibility.
- Protocols encapsulate transport-specific logic for MQTT and WebSocket.

```mermaid
graph TB
subgraph "Embedded Runtime"
M["app_main()"] --> APP["Application"]
APP --> BRD["Board"]
APP --> AUD["AudioService"]
APP --> DSP["Display"]
APP --> NET["Network"]
APP --> PR["Protocols"]
APP --> MCP["MCP Server"]
APP --> OTA["OTA/Assets"]
end
subgraph "External Services"
SRV["ASR/TTS/LLM Services"]
BROKER["MQTT Broker / Web Server"]
end
NET --> BROKER
PR --> BROKER
AUD --> SRV
PR --> MCP
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc)*
## Detailed Component Analysis

### Target Audiences and Use Cases

- Embedded systems developers learning ESP-IDF and real-time programming
  - Entry-level scenario: Build, flash, and observe device boot, UI, and basic voice interaction.
  - Intermediate scenario: Customize expressions, add new sounds, and adjust audio processing parameters.
  - Advanced scenario: Implement custom MCP tools, extend protocol handlers, and optimize power/performance.

- Robotics hobbyists interested in AI integration
  - Entry-level scenario: Pair device with a mobile app, configure Wi-Fi, and test voice commands.
  - Intermediate scenario: Program simple behaviors (e.g., head movement on wake word) and animate facial expressions.
  - Advanced scenario: Integrate external sensors, actuators, and custom motion control logic.

- Educators teaching embedded systems and AI concepts
  - Entry-level scenario: Demonstrate device setup, asset loading, and network provisioning.
  - Intermediate scenario: Explore audio front-end tuning, speech recognition latency, and display rendering.
  - Advanced scenario: Use MCP tools to inspect runtime state, log metrics, and validate protocol behavior.

- Makers exploring IoT device development
  - Entry-level scenario: Flash firmware, connect to Wi-Fi, and trigger basic voice interactions.
  - Intermediate scenario: Add custom animations, localize audio assets, and integrate with home automation hubs.
  - Advanced scenario: Develop custom protocol extensions, implement secure activation, and manage OTA updates.

Use cases mapped to platform capabilities:
- Home automation assistants: Voice-triggered actions, status feedback via expressions, and OTA updates.
- Educational robotics platforms: Interactive lessons combining speech, motion, and visuals.
- Research prototypes for human-robot interaction: Extensible MCP tools for logging, telemetry, and behavior analysis.
- Commercial AI toy development: Rapid iteration on expressive animations, voice synthesis, and secure device activation.

Success stories and community contributions:
- The platform supports a broad ecosystem of compatible boards and targets, enabling diverse form factors and feature sets.
- The MCP server and protocol abstractions facilitate community-driven tooling and extensions.
- Asset and OTA mechanisms streamline iterative development and product deployment.

### Entry-Level Scenarios
- Device setup and basic voice interaction
  - Build and flash firmware for ESP32-S3.
  - Configure Wi-Fi via Bluetooth-assisted provisioning.
  - Trigger wake word detection and observe response via audio and display.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant App as "Application"
participant Net as "Network"
participant Proto as "Protocol"
participant Disp as "Display"
Dev->>App : "Build and flash firmware"
App->>Disp : "Setup UI and load assets"
App->>Net : "Start network asynchronously"
Net-->>App : "Connected"
App->>Proto : "Initialize protocol (MQTT/WebSocket)"
Proto-->>App : "Ready"
App->>Disp : "Set idle state and neutral expression"
```

*Source: [main.cc](../../../main/main.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc)*
### Intermediate Use Cases
- Custom behaviors and animations
  - Add new EAF animations and update configuration.
  - Localize audio assets and rebuild assets partition.
  - Adjust audio processing parameters and observe effects on speech quality.

- Protocol and transport customization
  - Switch between MQTT and WebSocket based on environment.
  - Extend protocol message handling for custom payloads.

```mermaid
flowchart TD
Start(["Intermediate Task"]) --> Assets["Add/Update Assets"]
Assets --> Rebuild["Rebuild and Flash Assets Partition"]
Rebuild --> TestAnim["Test New Animation"]
TestAnim --> TuneAudio["Tune Audio Front-End"]
TuneAudio --> SwitchProto["Switch Protocol Transport"]
SwitchProto --> End(["Task Complete"])
```

*Source: [README.md](../../../README.md), [application.cc](../../../main/application.cc)*
### Advanced Applications
- Custom MCP tools and protocol extensions
  - Register common and user-only tools during initialization.
  - Parse and route incoming MCP messages to specialized handlers.
  - Implement custom protocol handlers for domain-specific transports.

```mermaid
sequenceDiagram
participant App as "Application"
participant MCP as "McpServer"
participant Proto as "Protocol"
participant Handler as "Custom Tool/Handler"
App->>MCP : "AddCommonTools()"
App->>MCP : "AddUserOnlyTools()"
Proto-->>App : "OnIncomingJson(mcp payload)"
App->>MCP : "ParseMessage(payload)"
MCP->>Handler : "Dispatch to registered tool"
Handler-->>MCP : "Response"
MCP-->>Proto : "Forward result"
```

*Source: [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc)*
### Conceptual Overview
The platform’s flexibility enables cross-domain applications:
- Home automation: Voice commands trigger actions; device status is conveyed via expressions.
- Education: Students learn embedded concepts through hands-on experimentation with audio, display, and networking.
- Research: Developers instrument runtime behavior with MCP tools and analyze interaction logs.
- Industry: Makers and startups iterate quickly on expressive AI devices with OTA and asset management.

```mermaid
graph TB
A["Entry-Level"] --> B["Intermediate"]
B --> C["Advanced"]
C --> D["Production/Research"]
A --> E["IoT Assistant"]
B --> F["Educational Platform"]
C --> G["Human-Robot Interaction"]
D --> H["Commercial AI Toys"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

[No sources needed since this section doesn't analyze specific source files]

## Dependency Analysis
The application depends on a layered set of components:
- Hardware abstraction via Board
- Audio and display services
- Network and protocol layers
- MCP server for extensibility
- OTA and assets for provisioning

```mermaid
graph LR
APP["Application"] --> BRD["Board"]
APP --> AUD["AudioService"]
APP --> DSP["Display"]
APP --> NET["Network"]
APP --> PROTO["Protocols"]
APP --> MCP["MCP Server"]
APP --> OTA["OTA/Assets"]
```

*Source: [application.cc](../../../main/application.cc), [board.cc](../../../main/boards/common/board.cc)*
## Performance Considerations
- Power management: The platform adjusts power save levels based on network and audio activity to balance performance and battery life.
- Audio processing: Resampling warnings highlight the importance of aligning server and device sample rates to minimize artifacts.
- Resource utilization: Periodic heap statistics printing helps track memory usage during extended operation.


## Troubleshooting Guide
- Network connectivity issues: Verify provisioning mode and AP scanning limits; ensure credentials are stored and retrieved correctly.
- Wake word responsiveness: Confirm proper initialization order and avoid conflicting audio operations.
- Servo jitter: Validate calibration and power stability.
- Protocol errors: Inspect network error callbacks and alert handling for actionable diagnostics.

## Conclusion
RIG-Puppy offers a versatile foundation for building intelligent, expressive embedded devices across multiple domains. Its modular architecture, robust protocol support, and extensible MCP server enable users to start simple and scale to sophisticated applications. By aligning use cases with the platform’s capabilities—voice interaction, expressive displays, real-time audio processing, and secure provisioning—the target audiences can achieve rapid results while maintaining flexibility for advanced customization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices
- Supported boards and targets: The platform includes numerous board types and targets, enabling diverse hardware configurations and use cases.

## References
- [README.md](../../../README.md)
- [main.cc](../../../main/main.cc)
- [application.cc](../../../main/application.cc)
- [board.cc](../../../main/boards/common/board.cc)
- [Kconfig.projbuild](../../../main/Kconfig.projbuild)
- [CMakeLists.txt](../../../main/CMakeLists.txt)
