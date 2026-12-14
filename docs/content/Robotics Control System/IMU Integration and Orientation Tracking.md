# IMU Integration and Orientation Tracking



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
This document explains the Inertial Measurement Unit (IMU) integration and orientation tracking system used for head movement detection and attention behaviors. It covers sensor configuration, data acquisition, coordinate system conventions, orientation calculation, and the integration with servo motors and visual displays. It also documents calibration procedures, drift considerations, filtering opportunities, threshold-based movement detection, and audio-triggered behaviors.

## Project Structure
The IMU system resides in the board-specific module for the Lulu ESP32-S3 platform. Key elements:
- IMU driver for ICM42670P via I2C
- Motor control and servo communication over UART
- Display abstraction and emotion-driven visuals
- Application orchestration and task scheduling

```mermaid
graph TB
APP["Application<br/>main.cc + application.h"]
IMU["IMU Driver<br/>imu.cc + imu.h"]
CFG["Board Config<br/>config.h"]
XGO["Servo Control<br/>xgo.cc + xgo.h"]
ACT["Actions Library<br/>xgo_action.cc + xgo_action.h"]
DISP["Display Abstraction<br/>display.h"]
EMO["Emote Catalog<br/>emote.json"]
APP --> IMU
APP --> XGO
APP --> DISP
DISP --> EMO
XGO --> ACT
IMU --> CFG
XGO --> CFG
```

*Source: [main.cc](../../../main/main.cc), [application.h](../../../main/application.h), [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/imu.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.h — review], [display.h](../../../main/display/display.h), [UNRESOLVED: main/boards/lulu-esp32s3/emote.json — review]*
## Core Components
- IMU driver for ICM42670P: initializes I2C master, probes device, configures power and range, reads acceleration, and computes pitch and roll angles from gravity vector.
- Servo controller: parses BLE/XGO-style commands, manages motor enable/disable, zero-position calibration, and sends periodic motor commands.
- Actions library: defines timed sequences to drive servos for expressive behaviors.
- Display abstraction: provides emotion APIs used during calibration and normal operation.
- Emote catalog: JSON list of animations mapped to emotions.

Key external references:
- I2C pins and task intervals are configured in board config.
- Servo control uses UART with a proprietary framing protocol.

## Architecture Overview
The system integrates IMU orientation with servo motor control and visual feedback:
- IMU periodically reads acceleration and computes pitch and roll.
- Servo control consumes IMU-derived motion cues and BLE/XGO commands to set desired positions.
- Actions library provides predefined poses and motions.
- Display updates emotion states during calibration and normal modes.

```mermaid
sequenceDiagram
participant IMU as "IMU Driver"
participant CFG as "Board Config"
participant XGO as "Servo Controller"
participant ACT as "Actions Library"
participant DISP as "Display"
IMU->>CFG : "Use I2C pins"
IMU->>IMU : "Initialize I2C + probe device"
IMU->>IMU : "Configure power/range"
IMU->>XGO : "Provide pitch/roll (via globals)"
XGO->>ACT : "Select actions or walk gait"
ACT-->>XGO : "Desired motor positions"
XGO->>XGO : "Send UART commands to servos"
DISP->>DISP : "Set emotion (e.g., calibration)"
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [display.h](../../../main/display/display.h)*
## Detailed Component Analysis

### IMU Sensor Configuration and Data Acquisition
- I2C initialization uses dedicated pins and frequency.
- Device probing verifies chip identity.
- Power and range registers are written to wake the sensor and set measurement scales.
- Acceleration data is read from a 6-axis FIFO-like register block and converted to m/s².
- Orientation angles are computed from the gravity vector using inverse trigonometric functions.

```mermaid
flowchart TD
Start(["IMU Init"]) --> I2C["Create I2C Master Bus"]
I2C --> Probe["Probe Device Address"]
Probe --> Verify["Read WHO_AM_I and compare"]
Verify --> Configure["Write Power/Range Registers"]
Configure --> Ready(["IMU Ready"])
ReadStart(["Read Once"]) --> ReadAccel["Read 6-Axis Acceleration"]
ReadAccel --> Convert["Convert to m/s^2"]
Convert --> Compute["Compute Pitch and Roll from Gravity Vector"]
Compute --> Export["Export Globals: pitch, roll"]
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review]*
### Coordinate System and Orientation Tracking
- The IMU driver computes pitch and roll from the Y and Z axes for pitch, and from X and Z axes for roll, using the gravity vector.
- These angles reflect head tilt and rotation relative to the device’s local frame.
- Yaw is exported but not currently computed in the driver; it would require a magnetometer or extended fusion.

```mermaid
flowchart TD
Accel["Gravity Vector (X,Y,Z)"] --> PitchCalc["Pitch = atan2(Y,Z)"]
Accel --> RollCalc["Roll = atan2(X,Z)"]
PitchCalc --> Output["Export pitch"]
RollCalc --> Output
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review]*
### Integration with Servo Motors for Head Movement
- Servo control is driven by BLE/XGO commands and internal logic.
- The control loop periodically sets desired positions and sends UART packets to servos.
- Calibration writes zero positions to flash and enables/disables motors accordingly.
- A triple-click gesture toggles calibration mode and updates display emotion.

```mermaid
sequenceDiagram
participant BLE as "BLE/XGO Commands"
participant XGO as "Servo Controller"
participant UART as "UART to Servos"
participant DISP as "Display"
BLE->>XGO : "Set speeds/actions"
XGO->>XGO : "Compute desired positions"
XGO->>UART : "Send motor commands"
DISP->>DISP : "Set emotion (e.g., calibration)"
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [display.h](../../../main/display/display.h)*
### Actions Library and Attention Behaviors
- Actions define timed sequences that set motor positions for expressive behaviors.
- Each action uses a time-sliced counter and phase-based math to produce smooth motion.
- Normal state resets servos to a baseline pose.

```mermaid
flowchart TD
StartAct(["Action Selected"]) --> Loop["Increment Counter"]
Loop --> Eval{"Evaluate Timepoints"}
Eval --> |Within Segment| Apply["Set Motor Positions"]
Eval --> |End Segment| Clear["Clear State / Next Action"]
Apply --> Loop
Clear --> Loop
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review]*
### Visual Display Integration for Emotions
- Display interface exposes emotion setting used during calibration and normal operation.
- Emote catalog enumerates available animations and their playback characteristics.

```mermaid
classDiagram
class Display {
+SetEmotion(emotion)
+ShowNotification(msg, duration)
+SetChatMessage(role, content)
}
class EmoteCatalog {
+entries
}
Display --> EmoteCatalog : "uses"
```

*Source: [display.h](../../../main/display/display.h), [UNRESOLVED: main/boards/lulu-esp32s3/emote.json — review]*
## Dependency Analysis
- IMU depends on board configuration for I2C pin mapping and task timing.
- Servo control depends on UART pin configuration and motor constants.
- Actions depend on the servo control interface and time-slice constants.
- Display and emote catalog are decoupled from IMU and motor logic.

```mermaid
graph LR
IMU["imu.cc"] --> CFG["config.h"]
XGO["xgo.cc"] --> CFG
XGO --> ACT["xgo_action.cc"]
DISP["display.h"] --> EMO["emote.json"]
APP["main.cc + application.h"] --> IMU
APP --> XGO
APP --> DISP
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [display.h](../../../main/display/display.h), [UNRESOLVED: main/boards/lulu-esp32s3/emote.json — review], [main.cc](../../../main/main.cc), [application.h](../../../main/application.h)*
## Performance Considerations
- IMU sampling interval is governed by the RX task interval defined in board configuration.
- Servo command rate is controlled by the XGO task interval; tuning affects responsiveness and power consumption.
- Converting raw acceleration to m/s² and computing trigonometric functions introduces computational overhead; consider moving computations to a lower-priority task if needed.
- UART throughput and checksum verification add latency; batching commands can reduce overhead.


## Troubleshooting Guide
Common issues and mitigations:
- IMU not detected or incorrect WHO_AM_I: verify I2C pull-ups, address, and wiring; confirm board configuration pin assignments.
- No orientation data: ensure power and range registers are written after initialization; check read function return codes.
- Drifting angles: implement a simple low-pass filter on acceleration readings; periodically re-reference the vertical axis when the device is stationary.
- Jittery servo movement: increase the XGO task interval slightly to smooth out UART bursts; apply position smoothing in the control loop.
- Calibration anomalies: confirm flash erase/write operations succeed; ensure zero positions are within valid ranges before enabling motors.
- Triple-click gesture not recognized: adjust debouncing thresholds and timing windows; verify GPIO level transitions.

## Conclusion
The IMU integration provides robust pitch and roll estimation suitable for head movement detection. Combined with servo control and a rich actions library, it enables expressive attention behaviors and visual feedback. While yaw is not currently computed, future enhancements can incorporate gyroscope integration or magnetometer fusion for full 3D orientation tracking.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Sensor Fusion Techniques (Conceptual)
- Extend the driver to read gyroscope and magnetometer data.
- Implement complementary or Kalman filtering to fuse acceleration (gravity), angular rate, and magnetic heading.
- Use a small buffer of recent samples to compute stable estimates and reduce noise.


### Filtering Algorithms for Noise Reduction
- Low-pass filters: smooth acceleration and angular rate signals.
- Median filters: reduce impulse noise in static conditions.
- Moving average: stabilize estimates over short windows.


### Threshold Detection for Movement Events
- Define magnitude thresholds for acceleration changes to detect head nodding or shaking.
- Use hysteresis to avoid chatter around thresholds.
- Combine with orientation thresholds (e.g., minimum tilt) for gaze-like behaviors.


### Integration with Audio-Triggered Behaviors
- Use voice detection flags from the application layer to trigger attention behaviors.
- Map audio events to action selection in the actions library.
- Synchronize display emotions with audio triggers for coherent feedback.

## References
- [UNRESOLVED: main/boards/lulu-esp32s3/imu.cc — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/imu.h — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo.h — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.h — review]
- [display.h](../../../main/display/display.h)
- [UNRESOLVED: main/boards/lulu-esp32s3/emote.json — review]
- [main.cc](../../../main/main.cc)
- [application.h](../../../main/application.h)
