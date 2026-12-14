# Contributing Guidelines



## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Development Environment Setup](#development-environment-setup)
8. [Coding Standards](#coding-standards)
9. [Pull Request Process](#pull-request-process)
10. [Testing Requirements](#testing-requirements)
11. [Continuous Integration and Quality Gates](#continuous-integration-and-quality-gates)
12. [Code Review Guidelines](#code-review-guidelines)
13. [Documentation Standards](#documentation-standards)
14. [Community Contribution Expectations](#community-contribution-expectations)
15. [Examples and Procedures](#examples-and-procedures)
16. [Licensing and Intellectual Property](#licensing-and-intellectual-property)
17. [Troubleshooting Guide](#troubleshooting-guide)
18. [Conclusion](#conclusion)

## Introduction
This document defines the contribution workflow for the RIG-Puppy project. It consolidates development environment setup, coding standards, collaboration processes, testing, continuous integration, and community expectations. Contributions are welcome via Issues and Pull Requests.

## Project Structure
The repository is organized around an ESP-IDF-based firmware for an ESP32-S3 device, with modular components for audio, display, protocols, and board-specific implementations. Scripts support asset packaging and tooling.

```mermaid
graph TB
Root["Repository Root"]
Main["main/"]
Partitions["partitions/"]
Scripts["scripts/"]
Docs["docs/"]
TestFW["test_firmware/"]
Root --> Main
Root --> Partitions
Root --> Scripts
Root --> Docs
Root --> TestFW
Main --> MainApp["application.cc<br/>main.cc"]
Main --> Audio["audio/"]
Main --> Boards["boards/<board>/"]
Main --> Display["display/"]
Main --> Protocols["protocols/"]
Main --> Settings["settings.cc<br/>settings.h"]
Main --> OTA["ota.cc<br/>ota.h"]
Main --> Assets["assets.cc<br/>assets.h"]
Main --> State["device_state_machine.cc<br/>device_state_machine.h"]
Scripts --> AssetsGen["build_default_assets.py"]
Scripts --> SPIFFSBuild["spiffs_assets/build.py"]
TestFW --> TestFWMain["main.c<br/>lcd_ui.c<br/>test_hw.c"]
```

*Source: [CMakeLists.txt](../../main/CMakeLists.txt), [build_default_assets.py](../../tools/build_default_assets.py), [build.py](../../tools/spiffs_assets/build.py), [UNRESOLVED: test_firmware/main/CMakeLists.txt — review]*
## Core Components
- Application lifecycle and state machine orchestration
- Audio pipeline (codecs, processors, wake words)
- Display subsystem (LVGL-based animations, images, fonts)
- Protocol stack (MQTT, WebSocket)
- Board abstraction and hardware peripherals
- Asset packaging and SPIFFS generation
- OTA and settings persistence

## Architecture Overview
The firmware initializes NVS, constructs the Application singleton, sets up display, audio, and network, then enters a cooperative event-driven loop. Assets are applied early to ensure UI and audio resources are available.

```mermaid
sequenceDiagram
participant Boot as "Boot"
participant NVS as "NVS Flash"
participant App as "Application"
participant Board as "Board Abstraction"
participant Display as "Display"
participant Audio as "AudioService"
participant Net as "Network"
Boot->>NVS : Initialize and handle corruption
Boot->>App : Construct singleton
App->>App : Initialize()
App->>Board : GetDisplay()
Board-->>Display : Instance
App->>Display : SetupUI()
App->>App : Apply assets if valid
App->>Board : GetAudioCodec()
Board-->>Audio : Instance
App->>Audio : Initialize(codec); Start()
App->>Board : OnStartup()
App->>Board : CheckCalibration(display, audio)
App->>Audio : SetCallbacks(...)
App->>Board : SetNetworkEventCallback(...)
App->>Net : StartNetwork()
App->>Display : UpdateStatusBar(true)
App->>App : Run() event loop
```

*Source: [main.cc](../../main/main.cc), [application.cc](../../main/application.cc)*
## Detailed Component Analysis

### Application Orchestration
- Initializes event group, timers, and state machine
- Applies assets partition early for UI/audio readiness
- Sets up audio callbacks and network event handlers
- Starts network asynchronously and updates UI accordingly

```mermaid
flowchart TD
Start(["Initialize()"]) --> SetupDisplay["Setup UI"]
SetupDisplay --> LoadAssets{"Partition valid?"}
LoadAssets --> |Yes| ApplyAssets["Apply assets"]
LoadAssets --> |No| SkipAssets["Skip assets"]
ApplyAssets --> SetupAudio["Initialize and start AudioService"]
SkipAssets --> SetupAudio
SetupAudio --> BoardCallbacks["Set callbacks and start network"]
BoardCallbacks --> StatusBar["Update status bar"]
StatusBar --> Loop["Run() event loop"]
```

*Source: [application.cc](../../main/application.cc)*
### Asset Packaging Pipeline
Two complementary asset builders exist:
- Default assets builder driven by configuration and SDK settings
- SPIFFS assets builder supporting board-specific emoji, icons, and layouts

```mermaid
flowchart TD
AStart(["build_default_assets.py"]) --> ReadCfg["Read sdkconfig defaults"]
ReadCfg --> BuildDir["Prepare temp build dir"]
BuildDir --> ProcModels["Process SR models (wakenet/multinet)"]
ProcModels --> ProcFont["Process text font"]
ProcFont --> ProcEmoji["Process emoji collection"]
ProcEmoji --> ProcExtra["Process extra files"]
ProcExtra --> GenIndex["Generate index.json"]
GenIndex --> GenCfg["Generate config.json"]
GenCfg --> PackSPIFFS["Pack assets.bin"]
PackSPIFFS --> Output["Output assets.bin"]
BStart(["spiffs_assets/build.py"]) --> ProcBoard["Process board collections (emoji/icons/layout)"]
ProcBoard --> GenIndex2["Generate index.json"]
GenIndex2 --> GenCfg2["Generate config.json"]
GenCfg2 --> PackSPIFFS2["Pack assets.bin"]
PackSPIFFS2 --> Output2["Output assets.bin"]
```

*Source: [build_default_assets.py](../../tools/build_default_assets.py), [build.py](../../tools/spiffs_assets/build.py)*
### Test Firmware
A minimal test firmware exists under test_firmware for hardware validation and regression checks.

```mermaid
graph TB
TF["test_firmware/"]
TFMain["main.c<br/>lcd_ui.c<br/>test_hw.c"]
TFCMake["CMakeLists.txt"]
TF --> TFMain
TF --> TFCMake
```

*Source: [UNRESOLVED: test_firmware/main/CMakeLists.txt — review]*
## Dependency Analysis
- ESP-IDF minimum version and target configuration are enforced via CMake and component manifests
- Component dependencies are declared in the IDF component manifest
- Asset generation scripts depend on managed components and configuration

```mermaid
graph LR
IDF["ESP-IDF >= 5.5.2"]
Comp["main/idf_component.yml"]
CMakeRoot["CMakeLists.txt (root)"]
CMakeMain["main/CMakeLists.txt"]
AssetsPy["scripts/build_default_assets.py"]
SPIFFSBuild["scripts/spiffs_assets/build.py"]
IDF --> Comp
CMakeRoot --> CMakeMain
Comp --> AssetsPy
Comp --> SPIFFSBuild
CMakeMain --> AssetsPy
CMakeMain --> SPIFFSBuild
```

*Source: [idf_component.yml](../../main/idf_component.yml), [CMakeLists.txt](../../CMakeLists.txt), [CMakeLists.txt](../../main/CMakeLists.txt), [build_default_assets.py](../../tools/build_default_assets.py), [build.py](../../tools/spiffs_assets/build.py)*
## Development Environment Setup
- ESP-IDF v5.4+ is required; configure the target to ESP32-S3 and build with idf.py
- Optional: menuconfig for board and language selection
- Assets partition can be rebuilt and flashed independently

Key commands and steps are documented in the project’s README.

## Coding Standards
- C++ style follows Google style with clang-format configuration
- Formatting rules include column limit, indentation, brace wrapping, and include sorting
- Naming conventions are inferred from the codebase (e.g., PascalCase for classes, snake_case for variables, UPPER_CASE for macros)

Recommended actions:
- Run clang-format locally before submitting changes
- Keep lines under the configured column limit
- Group includes by category and sort them

## Pull Request Process
Branching and commits:
- Use descriptive branch names reflecting the feature or fix
- Keep commits atomic and focused
- Follow a clear commit message convention (e.g., type(scope): subject)

PR checklist:
- All CI checks pass
- Changes are scoped and documented
- Tests included where applicable
- No unrelated whitespace changes

Review procedure:
- Assign maintainers for review
- Address feedback promptly
- Squash or rebase as requested


## Testing Requirements
Unit and integration tests:
- Unit tests: Add unit tests alongside the code under test; place them in appropriate directories mirroring the source tree
- Integration tests: Validate end-to-end flows (audio pipeline, display updates, network events)
- Hardware validation: Use the test firmware to exercise peripherals and confirm regressions

Asset and build verification:
- Rebuild assets after adding new audio or emoji assets
- Confirm assets.bin is generated and flashed correctly

## Continuous Integration and Quality Gates
- CI should enforce:
  - Successful build across targets (ESP32-S3)
  - Formatting checks via clang-format
  - Asset generation completeness
  - Basic integration tests on test firmware
- Quality gates:
  - PRs require at least one approval
  - All checks must pass before merging


## Code Review Guidelines
- Focus on correctness, readability, and maintainability
- Verify adherence to style and naming conventions
- Ensure resource safety (memory, NVS, timers)
- Confirm minimal impact and clear intent


## Documentation Standards
- Update README for user-facing changes
- Add inline comments for complex logic
- Keep public APIs and module responsibilities clear


## Community Contribution Expectations
- Be respectful and collaborative
- Follow the project’s license and contribution policies
- Engage constructively in discussions and reviews


## Examples and Procedures
Common contribution scenarios:
- Adding a new expression:
  - Prepare EAF animation and board config
  - Update emote configuration and rebuild assets
- Adding new voice assets:
  - Place OGG files in locale directories
  - Update language config and reconfigure
- Calibration workflow:
  - Triple-click to enter calibration
  - Adjust joints to zero positions
  - Triple-click again to save

Issue reporting:
- Provide environment details, steps to reproduce, and expected vs. actual behavior

Feature requests:
- Open an issue describing the feature, rationale, and potential impact

## Licensing and Intellectual Property
- The project is licensed under MIT; see the license notice
- Contributors retain copyright; by submitting, you agree to license your contributions under the project’s license

## Troubleshooting Guide
- WiFi scan timeout: AP list is capped and ordered by signal strength
- Slow wake response: Ensure emotion setting occurs after enabling voice processing
- Servo jitter: Verify calibration values and power stability

## Conclusion
By following these guidelines, contributors can efficiently collaborate, maintain code quality, and deliver reliable enhancements to the RIG-Puppy firmware.

## References
- [README.md](../../README.md)
- [CMakeLists.txt](../../CMakeLists.txt)
- [CMakeLists.txt](../../main/CMakeLists.txt)
- [idf_component.yml](../../main/idf_component.yml)
- [.clang-format](../../.clang-format)
- [.gitignore](../../.gitignore)
- [build_default_assets.py](../../tools/build_default_assets.py)
- [build.py](../../tools/spiffs_assets/build.py)
- [application.cc](../../main/application.cc)
- [main.cc](../../main/main.cc)
- [UNRESOLVED: test_firmware/main/CMakeLists.txt — review]
