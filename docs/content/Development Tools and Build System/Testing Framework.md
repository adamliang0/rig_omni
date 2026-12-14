# Testing Framework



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
This document describes the hardware testing framework for validating RIG-Puppy hardware modules. It covers the standalone test firmware architecture, the LCD UI testing interface, automated test sequences, and the integration of tests into development and production workflows. It also provides guidance for writing custom test cases, interpreting results, and performing performance benchmarking and failure mode analysis.

## Project Structure
The testing framework is implemented as a separate ESP-IDF application under test_firmware. It provides a serial-menu-driven test runner with an LCD UI for real-time feedback. The main components are:
- Test runner entry point and menu loop
- Test suite covering system info, PSRAM, LCD, microphone/VAD, speaker, camera, IMU, servo UART, laser, button, and WiFi
- LCD UI driver for GC9A01 display
- Build and packaging scripts for flashing and distribution

```mermaid
graph TB
subgraph "Test Firmware (ESP32-S3)"
A["main.c<br/>Entry point, menu, run tests"]
B["test_hw.c<br/>Individual test implementations"]
C["lcd_ui.c<br/>GC9A01 SPI driver, drawing"]
D["test_defs.h<br/>Types, indices, function signatures"]
E["config.h<br/>GPIO and peripheral pin mappings"]
F["CMakeLists.txt<br/>ESP-IDF project config"]
G["sdkconfig.defaults<br/>Flash/PSRAM/WiFi defaults"]
H["gen_test_bin.py<br/>Packaging and flashing scripts"]
end
A --> B
A --> C
B --> C
A --> D
B --> D
C --> E
A --> E
F --> A
G --> A
H --> F
```

*Source: [UNRESOLVED: test_firmware/main/main.c — review], [UNRESOLVED: test_firmware/main/test_hw.c — review], [UNRESOLVED: test_firmware/main/lcd_ui.c — review], [UNRESOLVED: test_firmware/main/test_defs.h — review], [UNRESOLVED: test_firmware/main/config.h — review], [UNRESOLVED: test_firmware/CMakeLists.txt — review], [UNRESOLVED: test_firmware/sdkconfig.defaults — review], [UNRESOLVED: test_firmware/scripts/gen_test_bin.py — review]*
## Core Components
- Test runner and menu
  - Initializes NVS, network, and LCD
  - Presents a serial menu to run individual tests or all tests
  - Updates LCD panel and prints structured reports
- Test suite
  - System info, PSRAM, LCD, microphone/VAD, speaker, camera, IMU, servo UART, laser, button, WiFi
  - Each test sets a result and a detail string for reporting
- LCD UI
  - SPI GC9A01 driver with double buffering
  - Drawing text, rectangles, and camera frames
  - Circular 240x240 layout optimized for the device’s display
- Build and packaging
  - ESP-IDF project targeting ESP32-S3
  - Packaging script generates manifest and flash scripts for distribution

## Architecture Overview
The test firmware is a standalone FreeRTOS application that:
- Initializes peripherals and the display
- Runs a loop to accept user commands via serial
- Executes selected tests and updates the LCD panel
- Produces a final report summarizing pass/fail/not-run counts

```mermaid
sequenceDiagram
participant U as "User"
participant S as "Serial Console"
participant R as "Test Runner (main.c)"
participant T as "Test Functions (test_hw.c)"
participant L as "LCD UI (lcd_ui.c)"
U->>S : "Select test or run all"
S->>R : "Menu input"
R->>R : "parse input"
alt Run specific test
R->>T : "call test_*()"
T-->>R : "set result + detail"
R->>L : "update item + summary"
R-->>S : "print result"
else Run all tests
loop for each test
R->>T : "call test_*()"
T-->>R : "set result + detail"
R->>L : "update item + summary"
end
R-->>S : "print report"
end
```

*Source: [UNRESOLVED: test_firmware/main/main.c — review], [UNRESOLVED: test_firmware/main/test_hw.c — review], [UNRESOLVED: test_firmware/main/lcd_ui.c — review]*
## Detailed Component Analysis

### Test Runner and Menu
- Initializes NVS, network, and creates the event loop
- Draws the initial LCD panel and enters the menu loop
- Supports running a single test by index, running all tests, or printing a report
- Uses a function pointer table to dispatch to test implementations

```mermaid
flowchart TD
Start(["app_main"]) --> Init["Init NVS, netif, event loop"]
Init --> LCD["lcd_ui_init() and draw panel"]
LCD --> Loop{"Menu loop"}
Loop --> |Select test| RunOne["run_test(index)"]
RunOne --> Dispatch["test_funcs[index](item)"]
Dispatch --> Update["lcd_ui_update_item + summary"]
Update --> Loop
Loop --> |Run all| RunAll["run_all_tests()"]
RunAll --> Loop
Loop --> |Print report| Report["print_report()"]
Report --> Loop
```

*Source: [UNRESOLVED: test_firmware/main/main.c — review], [UNRESOLVED: test_firmware/main/main.c — review], [UNRESOLVED: test_firmware/main/main.c — review]*
### LCD UI Driver
- SPI bus initialization and GC9A01 panel setup
- Double-buffered drawing for DMA-safe transfers
- Text rendering with a fixed 8x16 font
- Circular layout optimized for 240x240 display
- Camera frame drawing and color fill helpers

```mermaid
classDiagram
class LCD_UI {
+lcd_ui_init()
+lcd_ui_fill_color(color)
+lcd_ui_draw_text(x, y, text, color)
+lcd_ui_draw_test_panel(items, count)
+lcd_ui_update_item(index, item)
+lcd_ui_update_summary(items, count)
+lcd_ui_draw_camera_frame(data, w, h)
}
class GC9A01_Panel {
+reset()
+init()
+mirror(x, y)
+invert_color(on)
+disp_on_off(on)
+draw_bitmap(...)
}
LCD_UI --> GC9A01_Panel : "uses"
```

*Source: [UNRESOLVED: test_firmware/main/lcd_ui.c — review], [UNRESOLVED: test_firmware/main/lcd_ui.c — review]*
### Test Suite: Audio Processing
- Microphone + VAD test
  - Initializes I2S RX/TX channels
  - Records silence to measure noise floor
  - Plays a 1kHz tone while recording to compute SNR
  - Simulates human speech with AGC and VAD comparisons
  - Computes grades and recommendations
- Speaker test
  - Initializes I2S TX channel and plays a 1kHz sine wave for 1s

```mermaid
sequenceDiagram
participant T as "test_microphone"
participant RX as "I2S RX (Mic)"
participant TX as "I2S TX (Spk)"
participant Task as "Tone Task"
T->>RX : "init RX channel"
T->>TX : "init TX channel"
T->>Task : "start 1kHz tone playback"
T->>RX : "record while tone playing"
RX-->>T : "signal RMS + peak"
T->>RX : "flush + record silence"
RX-->>T : "noise RMS + peak"
T->>T : "compute SNR, AGC/VAD stats"
T-->>T : "grade + recommendation"
T->>RX : "cleanup"
T->>TX : "cleanup"
```

*Source: [UNRESOLVED: test_firmware/main/test_hw.c — review], [UNRESOLVED: test_firmware/main/test_hw.c — review], [UNRESOLVED: test_firmware/main/test_hw.c — review]*
### Test Suite: Display Functionality
- LCD test fills the screen with red, green, blue, and white colors in sequence
- Camera test initializes OV2640, captures a frame, displays it on the LCD, converts to JPEG, and streams base64 image data via serial

```mermaid
sequenceDiagram
participant T as "test_lcd"
participant L as "LCD UI"
T->>L : "fill RED"
T->>L : "fill GREEN"
T->>L : "fill BLUE"
T->>L : "fill WHITE"
T-->>T : "set detail + PASS"
```

*Source: [UNRESOLVED: test_firmware/main/test_hw.c — review], [UNRESOLVED: test_firmware/main/lcd_ui.c — review]*
### Test Suite: Sensor Integration
- IMU test probes I2C address, reads WHO_AM_I, and verifies accelerometer data

```mermaid
flowchart TD
Start(["test_imu"]) --> Bus["create I2C master bus"]
Bus --> Probe["probe device address"]
Probe --> |Fail| Fail["set FAIL + detail"]
Probe --> |Pass| AddDev["add device handle"]
AddDev --> ReadWHO["read WHO_AM_I"]
ReadWHO --> ReadAccel["read accel Z"]
ReadAccel --> Verify{"WHO matches expected?"}
Verify --> |Yes| Pass["set PASS + detail"]
Verify --> |No| Fail
```

*Source: [UNRESOLVED: test_firmware/main/test_hw.c — review]*
### Test Suite: Communication Modules
- Servo UART test configures XGO UART, enables servos, moves each servo ±range, and disables them
- WiFi scan test initializes station mode, starts an active scan, and reports AP count

```mermaid
sequenceDiagram
participant T as "test_servo"
participant U as "UART"
T->>U : "configure UART param + pins"
T->>U : "enable servos"
loop for each servo
T->>U : "set position (+/- range)"
T->>U : "wait + return to mid"
end
T->>U : "disable servos"
T-->>T : "set detail + PASS"
```

*Source: [UNRESOLVED: test_firmware/main/test_hw.c — review]*
### Test Suite: Other Hardware
- Laser test toggles GPIO high/low for 500 ms each
- Button test waits for GPIO0 press within 5 seconds
- PSRAM test allocates 1MB from SPIRAM, writes a pattern, reads back, and validates

### Writing Custom Test Cases
- Define a new function with signature matching the test function typedef
- Add an entry to the test items array and the function pointer table
- Use the test_item_t structure to set result and detail
- Utilize existing drivers (I2C, SPI, I2S, UART) and LCD UI helpers
- Keep tests deterministic and self-contained; clean up resources on failure

Example steps:
- Add declaration in header or keep internal
- Implement test logic using driver APIs
- Update test_items and test_funcs arrays
- Use lcd_ui_update_item for live feedback

### Interpreting Test Results
- Each test sets one of the result codes: not run, running, pass, fail
- The detail field carries a concise message for the report
- The report aggregates PASS/FAIL/NOT RUN totals and prints a summary table

### Automated Test Sequences and CI/CD Integration
- Build and packaging
  - ESP-IDF project configured for ESP32-S3
  - Packaging script generates manifest.json and platform-specific flash scripts
- Integration ideas
  - Use the packaging script to produce a flashable bundle
  - Automate flashing via CLI or web tools using the generated manifest
  - Capture serial output to parse PASS/FAIL and generate machine-readable reports

## Dependency Analysis
The test firmware depends on ESP-IDF drivers and the LCD UI module. The test runner depends on the test function table and LCD UI for updates.

```mermaid
graph LR
Main["main.c"] --> Tests["test_hw.c"]
Main --> LCD["lcd_ui.c"]
Tests --> LCD
Tests --> Types["test_defs.h"]
Main --> Types
Tests --> Config["config.h"]
Main --> Config
Build["CMakeLists.txt"] --> Main
SDK["sdkconfig.defaults"] --> Main
```

*Source: [UNRESOLVED: test_firmware/main/main.c — review], [UNRESOLVED: test_firmware/main/test_hw.c — review], [UNRESOLVED: test_firmware/main/lcd_ui.c — review], [UNRESOLVED: test_firmware/main/test_defs.h — review], [UNRESOLVED: test_firmware/main/config.h — review], [UNRESOLVED: test_firmware/CMakeLists.txt — review], [UNRESOLVED: test_firmware/sdkconfig.defaults — review]*
## Performance Considerations
- Memory allocation
  - PSRAM allocation is validated for correctness; ensure similar patterns for memory-intensive tests
- I2S throughput
  - Audio tests rely on precise timing; ensure sample rates and DMA buffers align with configuration
- Display updates
  - Double buffering and strip-based drawing minimize tearing and improve responsiveness
- WiFi scanning
  - Active scans consume more power; limit scan duration and frequency in production tests


## Troubleshooting Guide
- NVS initialization failures
  - The test firmware erases and reinitializes NVS if needed; ensure NVS is accessible
- LCD initialization
  - SPI bus and panel initialization errors are logged; verify wiring and pin mappings
- I2C device probing
  - Probe failures indicate incorrect address or wiring; confirm pull-ups and bus integrity
- Camera capture
  - Frame buffer allocation and JPEG conversion failures require PSRAM availability and correct frame size
- UART tests
  - Ensure correct baud rate and pin configuration; verify device enable signals

## Conclusion
The hardware testing framework provides a robust, menu-driven, and LCD-assisted validation suite for RIG-Puppy modules. It supports audio processing, display, sensors, actuators, and communication interfaces. The modular design allows easy addition of new tests, and the packaging pipeline simplifies distribution and flashing. Integrating these tests into CI/CD enables automated quality assurance and regression detection.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Test Procedure Index
- System Info
- PSRAM
- LCD
- Mic + VAD
- Speaker
- Camera
- IMU
- Servo UART
- Laser
- Button
- WiFi Scan

### Appendix B: Example Integration into CI/CD
- Build the test firmware using ESP-IDF
- Package the firmware using the provided script to generate manifest and flash scripts
- Flash via CLI or web tools
- Monitor serial output to parse PASS/FAIL and generate reports

### Appendix C: Relationship to Main Application
- The main application demonstrates runtime behavior and state transitions; the test firmware focuses on hardware verification
- Both share common drivers and configurations for audio, display, and sensors

## References
- [UNRESOLVED: test_firmware/main/main.c — review]
- [UNRESOLVED: test_firmware/main/test_hw.c — review]
- [UNRESOLVED: test_firmware/main/lcd_ui.c — review]
- [UNRESOLVED: test_firmware/main/test_defs.h — review]
- [UNRESOLVED: test_firmware/main/config.h — review]
- [UNRESOLVED: test_firmware/CMakeLists.txt — review]
- [UNRESOLVED: test_firmware/sdkconfig.defaults — review]
- [UNRESOLVED: test_firmware/scripts/gen_test_bin.py — review]
- [README.md](../../../README.md)
- [UNRESOLVED: docs/RIG-Puppy-TestList.md — review]
- [main.cc](../../../main/main.cc)
- [application.cc](../../../main/application.cc)
