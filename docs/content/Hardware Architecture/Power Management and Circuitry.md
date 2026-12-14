# Power Management and Circuitry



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
This document explains the power management and optimization strategies implemented in the project. It focuses on the USB PD controller (SY6970), battery fuel gauge and charger monitoring (AXP2101), battery voltage and charging state estimation (ADC-based), power-saving timers and sleep modes, dynamic power management via ESP-IDF PM APIs, system reset and factory reset mechanisms, and practical guidance for power budgeting, efficiency, and thermal considerations. The goal is to help developers configure, operate, and optimize the device’s power behavior across normal operation, idle periods, and deep sleep.

## Project Structure
The power-related logic is primarily located under main/boards/common and board-specific configuration under main/boards/lulu-esp32s3. The components include:
- USB PD controller driver (SY6970)
- Power management IC driver (AXP2101)
- ADC-based battery monitoring
- Power-save and sleep timers
- Dynamic power management via ESP-IDF PM APIs
- System reset and factory reset handlers

```mermaid
graph TB
subgraph "Board Layer"
Board["Board (base)"]
LuluCfg["lulu-esp32s3/config.h"]
end
subgraph "Power Monitors"
SY6970["SY6970 USB PD Controller"]
AXP2101["AXP2101 PMIC"]
ADCBM["ADC Battery Monitor"]
end
subgraph "Timers"
PST["PowerSaveTimer"]
SLT["SleepTimer"]
end
subgraph "System"
SR["SystemReset"]
ESP_PM["ESP-IDF PM APIs"]
end
Board --> SY6970
Board --> AXP2101
Board --> ADCBM
Board --> PST
Board --> SLT
Board --> SR
PST --> ESP_PM
SLT --> ESP_PM
```

*Source: [board.cc](../../../main/boards/common/board.cc), [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review], [sy6970.cc](../../../main/boards/common/sy6970.cc), [axp2101.cc](../../../main/boards/common/axp2101.cc), [adc_battery_monitor.cc](../../../main/boards/common/adc_battery_monitor.cc), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [sleep_timer.cc](../../../main/boards/common/sleep_timer.cc), [system_reset.cc](../../../main/boards/common/system_reset.cc)*
## Core Components
- SY6970 USB PD controller: Provides charging status, power-good indication, and battery voltage estimation with a derived percentage.
- AXP2101 PMIC: Reports charging/discharging direction, charging completion, battery level register, temperature, and supports power-off.
- ADC Battery Monitor: Uses an external library to estimate charging state and capacity via ADC sampling and optional hardware charging pin detection.
- PowerSaveTimer: Periodically checks conditions to enter reduced-performance sleep mode and optionally trigger shutdown.
- SleepTimer: Manages light and deep sleep transitions with wake-up sources and LVGL port lifecycle.
- SystemReset: Handles NVS reset and factory reset via GPIO inputs, followed by controlled restart.

## Architecture Overview
The power subsystem integrates hardware monitoring with runtime control loops:
- Hardware drivers expose status and measurements from SY6970 and AXP2101.
- ADC-based monitoring complements hardware state with capacity estimation.
- Timers coordinate entering sleep modes and reducing CPU frequency.
- ESP-IDF power management APIs adjust min/max CPU frequency and enable light sleep.
- SystemReset provides recovery paths for misconfiguration or factory defaults.

```mermaid
sequenceDiagram
participant App as "Application"
participant PST as "PowerSaveTimer"
participant SLT as "SleepTimer"
participant PM as "ESP-IDF PM APIs"
participant SY as "SY6970"
participant AX as "AXP2101"
participant ADC as "ADC Battery Monitor"
App->>PST : SetEnabled(true)
loop Every second
App->>PST : PowerSaveCheck()
PST->>PM : Configure min/max CPU and light sleep
PST->>SY : IsCharging()/IsPowerGood()
PST->>AX : IsCharging()/IsDischarging()
PST->>ADC : IsCharging()/GetBatteryLevel()
end
App->>SLT : SetEnabled(true)
loop Every second
App->>SLT : CheckTimer()
SLT->>PM : Light sleep with timer wakeup
SLT->>SY : Status
SLT->>AX : Status
SLT->>ADC : Status
end
```

*Source: [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [sleep_timer.cc](../../../main/boards/common/sleep_timer.cc), [sy6970.cc](../../../main/boards/common/sy6970.cc), [axp2101.cc](../../../main/boards/common/axp2101.cc), [adc_battery_monitor.cc](../../../main/boards/common/adc_battery_monitor.cc)*
## Detailed Component Analysis

### SY6970 USB PD Controller
- Functionality:
  - Charging status decoding from a status register.
  - Power-good detection via a status bit.
  - Battery voltage calculation from a register value with offset and scale.
  - Charge target voltage calculation from a register field.
  - Derived battery level percentage bounded by minimum and maximum thresholds.
  - Power-off command via register write.
- Input voltage ranges and charging characteristics:
  - Battery voltage register is converted to millivolts with a fixed offset and step.
  - Charge target voltage register yields the programmed termination threshold.
  - Percentage is computed as a normalized linear interpolation between a minimum and maximum voltage, capped at 100.
- Practical implications:
  - Use IsCharging() and IsPowerGood() to gate operations during charging.
  - Use GetBatteryVoltage() and GetChargeTargetVoltage() to estimate health and detect abnormal states.
  - Use GetBatteryLevel() for UI reporting and thresholds.

```mermaid
flowchart TD
Start(["Entry"]) --> ReadStatus["Read status register bits"]
ReadStatus --> IsCharging{"Charging != 0?"}
IsCharging --> |No| NotCharging["Not charging"]
IsCharging --> |Yes| CalcVbat["Read battery voltage register<br/>Apply offset and scale"]
CalcVbat --> CalcVlim["Read charge target voltage register<br/>Compute limit"]
CalcVlim --> ComputePercent["Compute percent from min..max range<br/>Cap at 100"]
ComputePercent --> Done(["Exit"])
NotCharging --> Done
```

*Source: [sy6970.cc](../../../main/boards/common/sy6970.cc)*
### AXP2101 Power Management IC
- Functionality:
  - Determines current direction (charge/discharge) from a status byte.
  - Indicates charging completion via a status bit.
  - Reads battery level and temperature registers.
  - Initiates power-off by setting a control bit.
- Practical implications:
  - Use IsCharging()/IsDischarging() to confirm power path direction.
  - Use IsChargingDone() to decide when to reduce monitoring cadence.
  - Use GetTemperature() for thermal-aware behavior and throttling.

```mermaid
classDiagram
class Axp2101 {
+Axp2101(i2c_bus, addr)
+IsCharging() bool
+IsDischarging() bool
+IsChargingDone() bool
+GetBatteryLevel() int
+GetTemperature() float
+PowerOff() void
-GetBatteryCurrentDirection() int
}
```

*Source: [axp2101.h](../../../main/boards/common/axp2101.h), [axp2101.cc](../../../main/boards/common/axp2101.cc)*
### ADC-Based Battery Monitoring
- Functionality:
  - Initializes ADC with attenuation and channel selection.
  - Optionally detects charging via a dedicated GPIO pin.
  - Periodically queries charging state and capacity via an ADC estimation library.
  - Emits change callbacks when charging state flips.
- Practical implications:
  - Use IsCharging()/IsDischarging() for coarse state decisions.
  - Use GetBatteryLevel() for periodic UI updates and thresholds.
  - Provide a charging pin to leverage hardware detection for robustness.

```mermaid
sequenceDiagram
participant Timer as "Periodic Timer"
participant ADC as "AdcBatteryMonitor"
participant Est as "ADC Estimation Library"
participant GPIO as "Charging Pin"
Timer->>ADC : CheckBatteryStatus()
ADC->>Est : get_charging_state()
alt Hardware pin configured
ADC->>GPIO : read pin level
GPIO-->>ADC : high/low
else No pin
ADC->>ADC : fallback to estimation
end
ADC-->>ADC : emit callback if changed
```

*Source: [adc_battery_monitor.cc](../../../main/boards/common/adc_battery_monitor.cc)*
### Power Saving Timers and Sleep Mode
- PowerSaveTimer:
  - Periodic check to enter reduced CPU frequency and light sleep after a configurable delay.
  - Temporarily disables wake word detection and audio input to minimize leakage.
  - Restores original CPU policy and re-enables components on exit.
  - Supports optional shutdown callback after another delay.
- SleepTimer:
  - Manages light sleep with timer-based wakeups and deep sleep after another delay.
  - Coordinates LVGL port suspend/resume around sleep.
  - Disables wake word detection during light sleep.
- Dynamic Voltage Scaling:
  - Uses ESP-IDF power management configuration to set min/max CPU frequencies and enable light sleep.

```mermaid
sequenceDiagram
participant App as "Application"
participant PST as "PowerSaveTimer"
participant PM as "ESP-IDF PM"
participant AUD as "AudioService"
participant DISP as "Display"
App->>PST : SetEnabled(true)
loop Every second
App->>PST : PowerSaveCheck()
alt Threshold reached
PST->>AUD : EnableWakeWordDetection(false)
PST->>DISP : Disable audio input
PST->>PM : Configure min/max CPU + light sleep
else Not yet
PST->>PST : Reset counter
end
end
App->>PST : WakeUp()
PST->>PM : Restore CPU policy
PST->>AUD : EnableWakeWordDetection(true)
```

*Source: [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)*
### System Reset Mechanisms
- GPIO-driven reset:
  - Two buttons are configured as inputs with pull-ups; pressing triggers actions.
  - One resets NVS flash; another erases OTA metadata and reboots after a countdown.
- Factory reset flow:
  - Erase otadata partition, log countdown, then restart the system.

```mermaid
flowchart TD
Start(["Boot"]) --> ReadBtns["Read reset pins"]
ReadBtns --> Factory{"Factory reset pressed?"}
Factory --> |Yes| EraseOTA["Erase otadata partition"]
EraseOTA --> Countdown["Countdown then restart"]
Factory --> |No| NVSReset{"NVS reset pressed?"}
NVSReset --> |Yes| ResetNVS["Erase and re-init NVS flash"]
NVSReset --> |No| RunApp["Continue normal boot"]
Countdown --> Restart["esp_restart()"]
```

*Source: [system_reset.cc](../../../main/boards/common/system_reset.cc)*
## Dependency Analysis
- Board base class defines virtual interfaces for battery and power controls; concrete implementations can integrate SY6970, AXP2101, and ADC monitors.
- PowerSaveTimer and SleepTimer depend on Application state and ESP-IDF timers and PM APIs.
- ADC Battery Monitor depends on an external estimation library and optional GPIO pin.
- SY6970 and AXP2101 are I2C devices; their base class is shared with other I2C peripherals.

```mermaid
graph LR
Board["Board (base)"] --> SY6970["SY6970"]
Board --> AXP2101["AXP2101"]
Board --> ADCBM["ADC Battery Monitor"]
Board --> PST["PowerSaveTimer"]
Board --> SLT["SleepTimer"]
Board --> SR["SystemReset"]
PST --> ESP_PM["ESP-IDF PM APIs"]
SLT --> ESP_PM
SLT --> LVGL["LVGL Port"]
```

*Source: [board.h](../../../main/boards/common/board.h), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [sleep_timer.cc](../../../main/boards/common/sleep_timer.cc)*
## Performance Considerations
- CPU frequency scaling:
  - PowerSaveTimer configures min/max CPU frequency and enables light sleep to reduce dynamic power.
  - Restore original CPU policy on wake to maintain responsiveness.
- Audio and display impact:
  - Temporarily disabling audio input and wake word detection reduces leakage during sleep.
  - LVGL port suspend/resume minimizes display activity during light sleep.
- Monitoring cadence:
  - ADC-based monitoring runs periodically; reduce frequency when sleeping to conserve power.
- Thermal awareness:
  - Use AXP2101 temperature readings to trigger throttling or extended sleep windows.


## Troubleshooting Guide
- Charging state flapping:
  - Verify hardware charging pin wiring if using ADC monitor fallback logic.
  - Confirm SY6970 status bits for power-good and charging state coherence.
- Battery level jumps or exceeds 100%:
  - SY6970 percentage computation caps at 100; ensure minimum and maximum thresholds are reasonable.
- Sleep mode not triggering:
  - Check Application.canEnterSleepMode() and settings enabling sleep mode.
  - Ensure timers are started and not stopped prematurely.
- Deep sleep not resuming:
  - Confirm timer wakeup source is configured before entering deep sleep.
  - Validate wake cause handling after wakeup.
- Factory reset not erasing OTA metadata:
  - Ensure the correct partition subtype is found and erased.

## Conclusion
The project implements a layered power management strategy combining hardware monitoring (SY6970 and AXP2101), ADC-based estimation, and runtime control via timers and ESP-IDF PM APIs. Together, these components enable efficient power savings, safe sleep transitions, and robust recovery mechanisms. Proper configuration of thresholds, sleep timings, and component gating ensures long battery life and responsive operation.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Power Budgeting and Efficiency Guidance
- Estimate average current draw by summing active components and their quiescent currents.
- Account for converter inefficiencies (DC-DC, LDO) and cable/connector resistances.
- Use sleep timers to reduce duty cycle; leverage light sleep to keep minimal responsiveness.
- Monitor AXP2101 temperature to avoid thermal derating.


### Low-Power Operation Modes Checklist
- Disable unused peripherals and sensors.
- Reduce screen brightness and refresh rate.
- Use light sleep with periodic wakeups for maintenance tasks.
- Gate audio input and wake word detection during sleep.
- Apply factory reset only when necessary to recover from persistent issues.

## References
- [axp2101.cc](../../../main/boards/common/axp2101.cc)
- [axp2101.h](../../../main/boards/common/axp2101.h)
- [sy6970.cc](../../../main/boards/common/sy6970.cc)
- [sy6970.h](../../../main/boards/common/sy6970.h)
- [adc_battery_monitor.cc](../../../main/boards/common/adc_battery_monitor.cc)
- [adc_battery_monitor.h](../../../main/boards/common/adc_battery_monitor.h)
- [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)
- [power_save_timer.h](../../../main/boards/common/power_save_timer.h)
- [sleep_timer.cc](../../../main/boards/common/sleep_timer.cc)
- [sleep_timer.h](../../../main/boards/common/sleep_timer.h)
- [system_reset.cc](../../../main/boards/common/system_reset.cc)
- [system_reset.h](../../../main/boards/common/system_reset.h)
- [board.cc](../../../main/boards/common/board.cc)
- [board.h](../../../main/boards/common/board.h)
- [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]
