# Getting Started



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
This guide helps you set up the RIG-Puppy development environment for ESP32-S3 and build/run the firmware. It covers installing ESP-IDF v5.4+, cloning the repository, configuring the project, compiling and flashing, and using menuconfig to tailor the build for your board and assets. It also documents standalone flashing of application and assets partitions, hardware requirements, initial device setup, typical workflows, debugging, prerequisites, and troubleshooting.

## Project Structure
RIG-Puppy is an ESP-IDF project organized around a modular “main” component with board-specific implementations, assets, and scripts for building and packaging. Key areas:
- main: Application entry, audio/video/display subsystems, board abstraction, and assets
- partitions: Partition tables for firmware and assets
- scripts: Tools for building assets and packaging firmware
- docs: Documentation and web app assets
- test_firmware: Minimal test firmware for hardware verification

```mermaid
graph TB
A["Root (CMakeLists.txt)"] --> B["main/ (Application)"]
A --> C["partitions/ (Partition Tables)"]
A --> D["scripts/ (Build & Packaging)"]
A --> E["docs/ (Docs & Web App)"]
A --> F["test_firmware/ (Minimal Test Firmware)"]
B --> B1["boards/ (Board Abstraction)"]
B --> B2["audio/, display/, protocols/ (Subsystems)"]
B --> B3["assets/ (Locales & Resources)"]
D --> D1["spiffs_assets/ (Assets Builder)"]
D --> D2["release.py (Packaging)"]
```

*Source: [CMakeLists.txt](../../CMakeLists.txt), [CMakeLists.txt](../../main/CMakeLists.txt), [16m.csv](../../partitions/16m.csv), [build.py](../../tools/spiffs_assets/build.py), [UNRESOLVED: scripts/release.py — review]*
## Core Components
- ESP-IDF v5.4+: The framework used to build and flash the firmware
- Board abstraction: Board-specific configuration and drivers under main/boards
- Assets pipeline: SPIFFS assets built and flashed separately for expressions and fonts
- Partition table: Defines app and assets partitions for ESP32-S3
- menuconfig: Project configuration for board type, language, assets, and provisioning

Key configuration files:
- sdkconfig.defaults: General defaults for logging, partitions, LVGL, and memory
- sdkconfig.defaults.esp32s3: ESP32-S3 specific settings (PSRAM, BLUFI, OTA URL)
- main/Kconfig.projbuild: Project menuconfig options (board type, language, assets, provisioning)
- partitions/v2/16m.csv: Partition table for app and assets

## Architecture Overview
The build system integrates ESP-IDF’s CMake with project-specific logic. The main component compiles board-specific sources, selects audio processors and wake word implementations based on Kconfig, and embeds language resources. Assets are packaged into a SPIFFS image and flashed to the assets partition.

```mermaid
graph TB
subgraph "Build System"
CMake["ESP-IDF CMake (project.cmake)"]
Menu["menuconfig (Kconfig.projbuild)"]
Part["Partition Table (16m.csv)"]
end
subgraph "Main Component"
MC["main/CMakeLists.txt"]
BoardSel["Board Selection & Sources"]
LangSel["Language & Assets Embedding"]
AudioSel["Audio Processor & Wake Word"]
end
subgraph "Assets Pipeline"
BuildPy["scripts/spiffs_assets/build.py"]
SPIFFS["SPIFFS Image (assets.bin)"]
end
CMake --> MC
Menu --> BoardSel
Menu --> LangSel
Menu --> AudioSel
Part --> SPIFFS
BuildPy --> SPIFFS
MC --> SPIFFS
```

*Source: [CMakeLists.txt](../../CMakeLists.txt), [CMakeLists.txt](../../main/CMakeLists.txt), [Kconfig.projbuild](../../main/Kconfig.projbuild), [16m.csv](../../partitions/16m.csv), [build.py](../../tools/spiffs_assets/build.py)*
## Detailed Component Analysis

### ESP-IDF v5.4+ Installation and Environment Setup
- Install ESP-IDF v5.4+ as documented by Espressif
- Ensure your shell environment is initialized for ESP-IDF commands

Verification steps:
- Confirm idf.py is available and prints version
- Verify ESP-IDF version meets minimum requirements

### Cloning the Repository
- Clone the repository and navigate into the project directory

### Setting the Target and Building
- Set the target to ESP32-S3
- Configure optional settings with menuconfig
- Build the project
- Flash the firmware to the device
- Monitor logs

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant IDF as "ESP-IDF"
participant Tool as "esptool.py"
participant MCU as "ESP32-S3 Device"
Dev->>IDF : idf.py set-target esp32s3
Dev->>IDF : idf.py menuconfig (optional)
Dev->>IDF : idf.py build
Dev->>Tool : idf.py -p PORT flash
Tool->>MCU : Write app partitions
Dev->>IDF : idf.py -p PORT monitor
```

*Source: [README.md](../../README.md)*
### Standalone Flashing of Application and Assets Partitions
- Flash only the application partition
- Flash only the assets partition using esptool.py to the assets offset

```mermaid
flowchart TD
Start(["Standalone Flashing"]) --> AppOnly["Flash app only"]
AppOnly --> AssetsOnly["Flash assets only<br/>esptool.py ... write_flash 0x710000 build/assets.bin"]
AssetsOnly --> End(["Done"])
```

*Source: [README.md](../../README.md), [16m.csv](../../partitions/16m.csv)*
### menuconfig Options and Configuration
Primary options in project menuconfig:
- Board Type: Select your hardware (e.g., LULU ESP32-S3)
- Default Language: Choose display language
- Flash Assets: Choose assets to flash (default, custom, expression)
- WiFi Provisioning: Choose provisioning method (Hotspot, Esp Blufi, Acoustic)

These options are defined in the project Kconfig and influence board selection, language resource embedding, and provisioning stack.

### Board Type Selection and Board-Specific Configuration
- Board selection is driven by Kconfig choices and reflected in CMake logic
- Board-specific pins and peripherals are configured in the board header (e.g., LULU ESP32-S3)

```mermaid
classDiagram
class BoardSelection {
+select_board_type()
+embed_language_resources()
+select_audio_processor()
+select_wake_word_impl()
}
class LuluESP32S3Config {
+pins_for_audio()
+pins_for_display()
+pins_for_camera()
+pins_for_xgo_uart()
}
BoardSelection --> LuluESP32S3Config : "applies when selected"
```

*Source: [CMakeLists.txt](../../main/CMakeLists.txt), [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]*
### Language Settings and Assets Configuration
- Language selection influences which locale assets are embedded and used
- Assets builder supports building SPIFFS images with emojis, fonts, and wake word models

```mermaid
flowchart TD
A["menuconfig: Default Language"] --> B["CMake: Select LANG_DIR"]
B --> C["Embed language sounds"]
C --> D["Build assets.bin (SPIFFS)"]
D --> E["Flash assets partition"]
```

*Source: [CMakeLists.txt](../../main/CMakeLists.txt), [build.py](../../tools/spiffs_assets/build.py)*
### Partition Table and Assets Layout
- The partition table defines offsets for app and assets partitions
- Assets are stored in a SPIFFS partition and mounted at runtime

### Hardware Requirements and Initial Device Setup
- MCU: ESP32-S3 (N16R8)
- Flash: 16MB
- PSRAM: 8MB Octal
- Display: GC9A01 round LCD 240x240 (LULU board)
- Audio: I2S digital mic and DAC with amplifier
- Camera: OV2640 (optional)
- Power and connectivity: USB/UART for flashing and serial monitoring

Initial setup:
- Connect the device via USB-to-serial adapter
- Set target to ESP32-S3
- Flash firmware and monitor logs
- Use BluFi or another provisioning method to connect to Wi-Fi

### Development Workflows and Debugging
Typical workflows:
- Iterate on application logic and rebuild
- Rebuild assets and flash only the assets partition for rapid iteration
- Use monitor filtering for specific log tags

Debugging tips:
- Filter logs by tags (e.g., LULUESP32S3, XGO, BLUFI, AFE)
- Use serial monitor to observe boot and runtime logs
- For camera or audio issues, enable debug modes conditionally

### Prerequisites and Recommended Tools
- ESP-IDF v5.4+ installed and environment sourced
- Python 3.x for scripts
- esptool.py for standalone flashing
- Serial terminal for monitoring logs
- Board-specific USB-to-serial adapter

## Dependency Analysis
External dependencies are declared via the IDF Component Manager manifest. These include display panels, cameras, audio codecs, LVGL, and related components.

```mermaid
graph TB
Root["main/idf_component.yml"] --> LVGL["lvgl/lvgl"]
Root --> LCD["esp_lcd_* families"]
Root --> Camera["espressif/esp32-camera"]
Root --> Audio["espressif/esp_audio_*"]
Root --> SR["espressif/esp-sr"]
Root --> MCP["Model Context Protocol (MCP)"]
```

*Source: [idf_component.yml](../../main/idf_component.yml)*
## Performance Considerations
- PSRAM usage: Ensure PSRAM is enabled for advanced features (e.g., AFE, wake word)
- Partition sizing: Verify assets partition is large enough for your emoji and audio assets
- Logging level: Adjust default log level to balance verbosity and performance
- Cache configuration: Instruction/data cache settings are set for ESP32-S3

## Troubleshooting Guide
Common issues and resolutions:
- WiFi scan timeout: AP list is limited and sorted by signal strength
- Slow wake response: Ensure emotion setting occurs after enabling voice processing
- Servo jitter: Verify calibration values and power stability

Environment and flashing:
- If flashing fails, confirm the serial port is correct and the device is in download mode
- For assets-only updates, use esptool.py to write to the assets partition offset

Logs and filtering:
- Use monitor with tag filtering to diagnose subsystems (e.g., LULUESP32S3, XGO, BLUFI, AFE)

## Conclusion
You now have the essentials to install ESP-IDF, configure RIG-Puppy for ESP32-S3, build and flash the firmware, and iterate on assets and code. Use menuconfig to tailor the build to your board and needs, and leverage standalone assets flashing for efficient development cycles.

## Appendices

### Appendix A: Typical Build and Flash Commands
- Set target: idf.py set-target esp32s3
- Configure (optional): idf.py menuconfig
- Build: idf.py build
- Flash: idf.py -p PORT flash
- Monitor: idf.py -p PORT monitor
- Flash assets only: esptool.py --chip esp32s3 -p PORT write_flash 0x710000 build/assets.bin

### Appendix B: Board-Specific Pins (LULU ESP32-S3)
- Audio I2S pins and modes
- Display pins (GC9A01)
- Camera pins (OV2640)
- XGO UART pins
- IMU I2C pins

### Appendix C: Application Initialization Flow
- Board initialization and startup callbacks
- Asset loading at boot
- Audio service initialization and callbacks
- Network start and UI updates

```mermaid
sequenceDiagram
participant App as "Application"
participant Board as "Board"
participant Assets as "Assets"
participant Audio as "AudioService"
participant Net as "Network"
App->>Board : GetDisplay()
App->>Assets : Apply() if partition valid
App->>Audio : Initialize(codec) and Start()
App->>Board : OnStartup()
App->>Board : CheckCalibration()
App->>Net : StartNetwork()
```

*Source: [application.cc](../../main/application.cc)*

## References
- [README.md](../../README.md)
- [CMakeLists.txt](../../CMakeLists.txt)
- [CMakeLists.txt](../../main/CMakeLists.txt)
- [Kconfig.projbuild](../../main/Kconfig.projbuild)
- [sdkconfig.defaults](../../sdkconfig.defaults)
- [sdkconfig.defaults.esp32s3](../../sdkconfig.defaults.esp32s3)
- [16m.csv](../../partitions/16m.csv)
- [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]
- [build.py](../../tools/spiffs_assets/build.py)
- [UNRESOLVED: test_firmware/sdkconfig.defaults — review]
- [idf_component.yml](../../main/idf_component.yml)
- [UNRESOLVED: test_firmware/main/idf_component.yml — review]
- [application.cc](../../main/application.cc)
- [UNRESOLVED: scripts/release.py — review]
