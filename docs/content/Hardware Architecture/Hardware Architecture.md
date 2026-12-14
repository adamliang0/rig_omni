# Hardware Architecture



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
This document describes the hardware architecture of the RIG-Puppy robot platform built around the ESP32-S3 SoC. It focuses on the LULU board abstraction, the ESP32-S3 N16R8 configuration (16 MB flash, 8 MB octal PSRAM), and the integration of peripherals including a GC9A01 round LCD, five-axis servo motors controlled via UART/XGO, an I2S digital microphone, an I2S DAC speaker, and an optional OV2640 camera. It also documents pin assignments, I2C/SPI/I2S bus configurations, power management, GPIO usage patterns, interrupts, real-time constraints, thermal and power optimization, and debugging interfaces.

## Project Structure
The hardware architecture is implemented as a board abstraction layered over ESP-IDF drivers and middleware. The LULU board class initializes and orchestrates:
- SPI for GC9A01 LCD
- I2C for IMU and PMIC
- I2S for audio input/output
- UART for XGO servo control
- Camera subsystem for OV2640
- Power save timer for duty-cycling

```mermaid
graph TB
subgraph "Application Layer"
APP["Application"]
WIFI["Network/Wi-Fi"]
AUDIO["Audio Service"]
DISPLAY["Display"]
CAMERA["Camera"]
end
subgraph "Board Abstraction"
LULU["LuluEsp32s3Board"]
BOARD_BASE["Board (Base)"]
end
subgraph "Peripherals"
LCD["GC9A01 LCD<br/>SPI"]
IMU["ICM42670P IMU<br/>I2C"]
MIC["Digital Mic<br/>I2S"]
SPK["DAC Speaker<br/>I2S"]
XGO["XGO Servo UART"]
CAM["OV2640 Camera<br/>DCI"]
LASER["Laser GPIO"]
end
subgraph "MCUs/SoC"
ESP32S3["ESP32-S3 N16R8<br/>16MB Flash + 8MB PSRAM"]
end
APP --> WIFI
APP --> AUDIO
APP --> DISPLAY
APP --> CAMERA
APP --> LULU
LULU --> BOARD_BASE
LULU --> LCD
LULU --> IMU
LULU --> MIC
LULU --> SPK
LULU --> XGO
LULU --> CAM
LULU --> LASER
LULU --> ESP32S3
LCD --> ESP32S3
IMU --> ESP32S3
MIC --> ESP32S3
SPK --> ESP32S3
XGO --> ESP32S3
CAM --> ESP32S3
LASER --> ESP32S3
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [board.h](../../../main/boards/common/board.h), [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]*
## Core Components
- LULU Board Abstraction: Implements board lifecycle, peripheral initialization, tasks, and tooling APIs.
- GC9A01 LCD: SPI-driven round display with configurable orientation and color order.
- IMU (ICM42670P): I2C-accelerometer/gyroscope for posture estimation.
- Audio: I2S simplex or duplex configuration for digital mic and DAC speaker.
- XGO Servos: UART-based control for five-axis servo motors.
- OV2640 Camera: DCI interface with PSRAM-backed frame buffers.
- Power Management: Power save timer and PM configuration; optional PMIC support.

## Architecture Overview
The LULU board initializes buses and devices, spawns periodic tasks for servo control and sensor reads, and exposes a unified board interface for higher layers. The ESP32-S3 integrates peripherals with dedicated DMA channels and memory regions (PSRAM for camera).

```mermaid
sequenceDiagram
participant Boot as "Boot"
participant Board as "LuluEsp32s3Board"
participant SPI as "SPI Bus"
participant LCD as "GC9A01 Panel"
participant I2C as "I2C Bus"
participant IMU as "ICM42670P"
participant I2S as "I2S Bus"
participant UART as "UART (XGO)"
participant CAM as "OV2640"
Boot->>Board : Construct board
Board->>SPI : Initialize SPI (LCD pins)
Board->>LCD : Install panel IO + driver
Board->>I2C : Initialize I2C (IMU pins)
Board->>IMU : Probe + configure sensors
Board->>I2S : Configure audio codec (simplex/duplex)
Board->>UART : Configure XGO UART
Board->>CAM : Initialize camera (DCI, PSRAM FB)
Board->>Board : Create control tasks (servo + IMU)
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]*
## Detailed Component Analysis

### ESP32-S3 N16R8 Hardware Platform
- Flash: 16 MB (as indicated by partition tables and configuration).
- PSRAM: 8 MB octal (used for camera frame buffers).
- Real-time tasks: Dedicated cores pinned tasks for servo control and sensor reads.
- Power management: PM lock and light sleep via power save timer.

### GC9A01 240x240 Round LCD
- SPI interface: MOSI, SCLK, DC, CS, RST configured.
- Panel IO and driver installed with specific color order and inversion/mirror/swap settings.
- Refresh via panel IO SPI with configurable PCLK and queue depth.

```mermaid
sequenceDiagram
participant Board as "LuluEsp32s3Board"
participant SPI as "SPI3 Host"
participant IO as "Panel IO (SPI)"
participant Panel as "GC9A01 Driver"
Board->>SPI : Initialize bus (mosi/sclk)
Board->>IO : Create panel IO (cs/dc/pclk)
Board->>Panel : Create panel (reset, bits per pixel)
Panel->>Panel : Reset + init + invert + mirror + swap
Panel->>Panel : Turn display on
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]*
### Five-Axis Servo Motors (XGO UART)
- UART configuration for XGO control with 1 Mbps baud.
- Two periodic tasks:
  - Control loop sending motor commands at a fixed interval.
  - RX loop reading feedback and IMU data at a slower interval.
- Tools expose actions and motor angle setting via MCP server.

```mermaid
flowchart TD
Start(["Initialize XGO UART"]) --> TxTask["xgo_task<br/>send motor cmds"]
Start --> RxTask["xgo_rx_task<br/>read feedback + IMU"]
TxTask --> Interval1["delay XGO_TASK_INTERVAL_MS"]
RxTask --> Interval2["delay XGO_RX_TASK_INTERVAL_MS"]
Interval1 --> TxTask
Interval2 --> RxTask
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]*
### I2S Digital Microphone and DAC Speaker
- Sample rates configured for input/output.
- Two modes:
  - Simplex: Separate mic and speaker pins.
  - Duplex: Shared pins for input/output.
- Audio codec base class manages I2S channels, gains, volumes, and duplex mode.

```mermaid
classDiagram
class AudioCodec {
+bool duplex()
+void EnableInput(bool)
+void EnableOutput(bool)
+void SetInputGain(float)
+void SetOutputVolume(int)
+void Start()
+bool InputData(vector<int16_t>)
+void OutputData(vector<int16_t>)
}
```

*Source: [audio_codec.h](../../../main/audio/audio_codec.h)*
### Optional OV2640 Camera
- DCI interface with XCLK, PCLK, HREF, VSYNC, D0–D7, SIOC/SIOD for SCCB.
- Frame buffer allocation in PSRAM; supports RGB565 capture and JPEG upload pipeline.
- Preview path uses PSRAM buffers; encoder runs in a separate thread.

```mermaid
sequenceDiagram
participant Cam as "OV2640"
participant DCI as "DCI Bus"
participant PSRAM as "PSRAM"
participant Board as "Esp32Camera"
participant Net as "Network"
Cam->>DCI : Output RGB565 frames
DCI->>Board : Latest frame buffer
Board->>PSRAM : Allocate/swap preview buffer
Board->>Board : Capture() returns true
Board->>Net : Upload JPEG (multipart)
Net-->>Board : Status 200 OK
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [esp32_camera.cc](../../../main/boards/common/esp32_camera.cc), [esp32_camera.cc](../../../main/boards/common/esp32_camera.cc), [esp32_camera.cc](../../../main/boards/common/esp32_camera.cc)*
### IMU I2C (ICM42670P)
- I2C master bus configured with pull-ups and probe.
- WHO_AM_I verification and register programming for accelerometer/gyroscope.
- Exported attitude estimates (roll, pitch, yaw) and acceleration.

```mermaid
sequenceDiagram
participant Board as "LuluEsp32s3Board"
participant I2C as "I2C Master"
participant Dev as "ICM42670P"
Board->>I2C : Create bus (SDA/SCL)
I2C->>Dev : Probe address
Board->>Dev : Read WHO_AM_I
Board->>Dev : Write config registers
Board->>Dev : Read accel data
Dev-->>Board : roll/pitch/yaw
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review]*
### Power Management and Thermal Considerations
- Power save timer periodically reduces CPU frequency and enters light sleep when idle.
- Disables audio input and temporarily halts wake word detection during sleep.
- PM lock used by LVGL display to maintain performance during rendering bursts.
- Optional PMIC monitoring via SY6970 interface.

```mermaid
flowchart TD
Idle["No activity for threshold"] --> SleepCheck{"Sleep threshold reached?"}
SleepCheck --> |Yes| EnterSleep["Configure PM for sleep<br/>disable audio input<br/>pause wake word"]
SleepCheck --> |No| Continue["Continue normal operation"]
EnterSleep --> WakeEvent["Activity detected"]
WakeEvent --> ExitSleep["Restore PM config<br/>re-enable audio/wake word"]
```

*Source: [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [lvgl_display.h](../../../main/display/lvgl_display/lvgl_display.h)*
### GPIO Usage Patterns and Interrupts
- Boot button with long-press detection using a one-shot timer.
- Laser control via dedicated GPIO configured as output.
- IMU I2C shares SDA/SCL with camera SCCB on different I2C ports to avoid conflicts.
- Boot button uses internal pull-up; other pins configured for peripheral use.

### Real-Time Constraints
- Servo control and sensor read tasks run at fixed intervals to maintain deterministic timing.
- Display updates and camera capture use DMA and PSRAM to minimize CPU load.
- Audio I2S operates with DMA descriptors and fixed frame sizes for jitter control.

### Hardware Debugging Interfaces
- NVS reset via long-press of the boot button triggers a visual emotion and erases NVS.
- Device status JSON includes IMU state and readings for diagnostics.
- Logging via ESP-IDF logging macros for initialization and runtime events.

## Dependency Analysis
The LULU board composes multiple subsystems with explicit dependencies and minimal coupling.

```mermaid
graph LR
LULU["LuluEsp32s3Board"] --> SPI["SPI Bus"]
LULU --> I2C["I2C Bus"]
LULU --> I2S["I2S Bus"]
LULU --> UART["UART (XGO)"]
LULU --> CAM["OV2640 Camera"]
LULU --> IMU["ICM42670P"]
LULU --> DISP["LVGL Display"]
LULU --> AUD["Audio Codec"]
LULU --> PM["Power Save Timer"]
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]*
## Performance Considerations
- Prefer PSRAM for camera frame buffers to reduce CPU bandwidth and latency.
- Use DMA and fixed-size buffers for audio to avoid jitter.
- Keep display updates synchronized with VSYNC or refresh boundaries when possible.
- Tune power save thresholds to balance idle power savings with responsiveness.
- Avoid sharing I2C buses between high-speed and sensitive sensors without proper port separation.

## Troubleshooting Guide
- IMU not detected: Verify I2C address probing and pull-up resistors; check bus selection for conflicts with camera SCCB.
- Camera capture fails: Confirm PSRAM availability and frame buffer allocation; verify XCLK frequency and DCI timings.
- Servo jitter or missed commands: Adjust task intervals and ensure deterministic scheduling; verify UART baud and cable integrity.
- Audio glitches: Check I2S DMA descriptors and sample rate alignment; disable power save during audio sessions.
- Boot button misfires: Ensure internal pull-up is enabled and debounce logic is not conflicting with long-press timer.

## Conclusion
The LULU board integrates a wide range of peripherals around the ESP32-S3 N16R8, leveraging dedicated buses and PSRAM for real-time performance. The board abstraction cleanly separates hardware concerns from application logic, enabling modular development and maintenance. Proper configuration of I2C/SPI/I2S, careful GPIO usage, and power management strategies are essential for reliable operation under real-time constraints.

## Appendices

### Pin Assignments Summary
- LCD: MOSI, SCLK, DC, CS, RST
- IMU I2C: SDA, SCL
- Audio I2S: BCLK, LRC, DOUT (and DIN in duplex)
- XGO UART: TX, RX
- Camera: D0–D7, PCLK, VSYNC, HREF, SIOC, SIOD, XCLK
- Laser: Dedicated GPIO output

### Datasheets and References
- GC9A01 LCD driver: Integrated via ESP-IDF panel driver.
- ICM42670P IMU: I2C interface and register programming implemented in-board.
- OV2640 Camera: DCI interface with ESP-IDF camera driver.
- SY6970 PMIC: I2C-based charging/status monitoring interface.

## References
- [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]
- [config.json](../../../main/boards/puppy/config.json)
- [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]
- [board.h](../../../main/boards/common/board.h)
- [board.cc](../../../main/boards/common/board.cc)
- [UNRESOLVED: main/boards/lulu-esp32s3/imu.h — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review]
- [esp32_camera.h](../../../main/boards/common/esp32_camera.h)
- [esp32_camera.cc](../../../main/boards/common/esp32_camera.cc)
- [lvgl_display.h](../../../main/display/lvgl_display/lvgl_display.h)
- [audio_codec.h](../../../main/audio/audio_codec.h)
- [power_save_timer.h](../../../main/boards/common/power_save_timer.h)
- [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)
- [sy6970.h](../../../main/boards/common/sy6970.h)
