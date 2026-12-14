# Motion Sequencing and Behavioral Actions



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
This document explains the motion sequencing and behavioral action system for the RIG-Puppy robot. It focuses on how actions are defined, sequenced, and executed, including:
- Action loop flag management via set_action_loop_flag()
- The ACTION_DONE state tracking and action counters
- Predefined action sequences (sit, stand, tail wag, happy behaviors, etc.)
- The action execution framework, timing coordination across five servos, and smooth transition algorithms
- The relationship between audio triggers and physical actions, including gesture synchronization with voice responses
- The control_mode variable and its impact on movement vs. direct-angle control
- Action parameterization, velocity control, and safety interlocks preventing conflicting actions
- Integration with external triggers (audio, touch, commands) and autonomous behavior patterns
- Examples of custom action creation, chaining, and performance optimization for smooth motion

## Project Structure
The motion and behavior system is centered around the “XGO” subsystem in the lulu-esp32s3 board module, with tight integration to the application’s audio pipeline and state machine. Key modules:
- Motion control and actions: xgo.h/.cc, xgo_action.h/.cc
- Board-level tools and action triggers: lulu-esp32s3.cc
- Audio pipeline: audio_service.h/.cc
- Application orchestration: application.h/.cc
- Protocol bridge: protocol.h/.cc
- Device state machine: device_state_machine.h/.cc
- Touch and buttons: button.h/.cc

```mermaid
graph TB
subgraph "Motion Layer"
XGO["xgo.cc<br/>xgo.h"]
XGO_ACT["xgo_action.cc<br/>xgo_action.h"]
end
subgraph "Behavior Layer"
BOARD["lulu-esp32s3.cc<br/>Board Tools"]
end
subgraph "Audio Pipeline"
APP["application.cc<br/>application.h"]
AUD["audio_service.cc<br/>audio_service.h"]
PROT["protocol.cc<br/>protocol.h"]
end
subgraph "System"
DSM["device_state_machine.cc<br/>device_state_machine.h"]
BTN["button.cc<br/>button.h"]
end
APP --> AUD
APP --> PROT
APP --> DSM
AUD --> PROT
BOARD --> XGO
XGO --> XGO_ACT
APP --> BOARD
APP --> BTN
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [application.cc](../../../main/application.cc), [application.h](../../../main/application.h), [audio_service.cc](../../../main/audio/audio_service.cc), [audio_service.h](../../../main/audio/audio_service.h), [protocol.cc](../../../main/protocols/protocol.cc), [protocol.h](../../../main/protocols/protocol.h), [device_state_machine.cc](../../../main/device_state_machine.cc), [device_state_machine.h](../../../main/device_state_machine.h), [button.cc](../../../main/boards/common/button.cc), [button.h](../../../main/boards/common/button.h)*
## Core Components
- Action engine and loop:
  - Action_ID drives the current action selection.
  - ACTION_DONE and Action_Counter track per-action progression and completion.
  - action_loop() advances ACTION_DONE when the loop flag is set, enabling automatic cycling.
  - set_action_loop_flag() toggles continuous looping of actions.
- Motion control:
  - xgo_control() orchestrates movement vs. actions, invoking xgo_action() periodically.
  - move() computes desired servo positions based on vx/vyaw and control_mode.
  - set_motor_angle()/set_motor_pos() translate angles/positions to servo commands.
- Action library:
  - Predefined actions (Wave, Naughty, Lookup, Rolling, Angry, Swimming, Pee, Stretch, Bouncing, Shaking, Sit, Scratch, Hug, Keep_Sit, Sit_Reset).
  - Each action defines a timeline with durations and timepoints, updating motor_speed and motor positions.
- Safety and calibration:
  - Zero-position calibration and stall detection prevent mechanical conflicts.
  - Clear_State() resets motion and clears flags safely.

## Architecture Overview
The motion system integrates tightly with the application’s audio and state machine:
- AudioService detects wake words and VAD, signaling state changes.
- Application manages device states and dispatches events to open/close audio channels.
- Protocol bridges incoming messages (e.g., TTS start/stop) to drive actions and gestures.
- Board tools expose actions as MCP tools, allowing remote invocation.

```mermaid
sequenceDiagram
participant User as "User"
participant App as "Application"
participant Audio as "AudioService"
participant Proto as "Protocol"
participant Board as "Board Tools"
participant Motion as "xgo_control/xgo_action"
User->>App : "Wake word / Command"
App->>Audio : "Enable wake word / VAD"
Audio-->>App : "on_wake_word_detected / on_vad_change"
App->>Proto : "Open audio channel / Send listen start"
Proto-->>App : "Incoming JSON (TTS start)"
App->>Board : "Invoke action tool (e.g., Wave/Hug)"
Board->>Motion : "Set Action_ID / Clear State"
Motion-->>Motion : "xgo_action() executes frame"
Motion-->>User : "Gesture synchronized with audio playback"
```

*Source: [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [audio_service.cc](../../../main/audio/audio_service.cc), [protocol.cc](../../../main/protocols/protocol.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review]*
## Detailed Component Analysis

### Action Loop and State Tracking
- Action loop flag management:
  - set_action_loop_flag(flag) sets Action_ID and actionLoop_FLAG to start or stop looping.
- ACTION_DONE and counters:
  - ACTION_DONE increments when the loop flag is set, advancing the action sequence after a threshold.
  - Updated_Counter() increments the counter for the current Action_ID and resets others.
- Action selection:
  - xgo_action() switches on Action_ID and invokes the corresponding action function.

```mermaid
flowchart TD
Start(["Entry: xgo_action()"]) --> CheckID["Check Action_ID"]
CheckID --> Switch{"Switch to Action"}
Switch --> |Wave| Wave["Execute Wave()"]
Switch --> |Naughty| Naughty["Execute Naughty()"]
Switch --> |Lookup| Lookup["Execute Lookup()"]
Switch --> |Rolling| Rolling["Execute Rolling()"]
Switch --> |Angry| Angry["Execute Angry()"]
Switch --> |Swimming| Swimming["Execute Swimming()"]
Switch --> |Pee| Pee["Execute Pee()"]
Switch --> |Stretch| Stretch["Execute Stretch()"]
Switch --> |Bouncing| Bouncing["Execute Bouncing()"]
Switch --> |Shaking| Shaking["Execute Shaking()"]
Switch --> |Sit| Sit["Execute Sit()"]
Switch --> |Scratch| Scratch["Execute Scratch()"]
Switch --> |Hug| Hug["Execute Hug()"]
Switch --> |Keep_Sit| Keep_Sit["Execute Keep_Sit()"]
Switch --> |Sit_Reset| Sit_Reset["Execute Sit_Reset()"]
Switch --> |reset| Reset["Clear_State(2)"]
Switch --> |default| Default["Reset Action_ID=0"]
Wave --> Update["Updated_Counter()"]
Naughty --> Update
Lookup --> Update
Rolling --> Update
Angry --> Update
Swimming --> Update
Pee --> Update
Stretch --> Update
Bouncing --> Update
Shaking --> Update
Sit --> Update
Scratch --> Update
Hug --> Update
Keep_Sit --> Update
Sit_Reset --> Update
Reset --> End(["Exit"])
Default --> End
Update --> End
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.h — review]*
### Action Execution Framework and Timing Coordination
- Frame timing:
  - TS defines the base time unit for action timing.
  - Each action computes timepoints from durations and uses Action_Counter to branch into phases.
- Servo control:
  - set_motor_pos() writes desired positions relative to zero offsets.
  - set_motor_angle() converts angles to raw positions and calls set_motor_pos().
  - motor_speed controls movement speed globally.
- Movement vs. action:
  - xgo_control() alternates between move() and xgo_action() to keep motion smooth and responsive.

```mermaid
sequenceDiagram
participant Loop as "Main Loop"
participant Control as "xgo_control()"
participant Move as "move()"
participant Action as "xgo_action()"
participant Motor as "SetMotorAngle/SetMotorPos"
Loop->>Control : "Periodic tick"
alt Action_ID == 0
Control->>Move : "Compute walk/gait"
Move->>Motor : "Send desired angles"
else Action active
Control->>Action : "Execute current action frame"
Action->>Motor : "Set positions/speed per phase"
end
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review]*
### Predefined Action Sequences
Below are the major actions and their characteristics. Each action defines a timeline with durations and timepoints, and updates motor positions and speeds accordingly.

- Sit family:
  - Sit(): gradual lowering and settling into a seated pose, then holding.
  - Keep_Sit(): holds the seated pose indefinitely.
  - Sit_Reset(): returns from sitting to standing.
- Expressive behaviors:
  - Wave(): waving motion with oscillation and pauses.
  - Naughty(): playful shaking with sinusoidal offsets.
  - Lookup(): head-up scanning motion with periodic toggles.
  - Rolling(): body rolling motion with phase modulation.
  - Angry(): angry posture with alternating side shifts.
  - Swimming(): swimming-like limb coordination with waveforms.
  - Pee(): rhythmic contraction/relaxation with pauses.
  - Stretch(): dynamic stretching with acceleration and oscillation.
  - Bouncing(): vertical bouncing motion.
  - Shaking(): head/shake motion with phase modulation.
- Affection:
  - Scratch(): scratch motion with alternating arms and holding.
  - Hug(): embrace motion with coordinated arm and leg positions.

```mermaid
classDiagram
class ActionEngine {
+uint8_t Action_ID
+uint8_t ACTION_DONE
+uint16_t Action_Counter[ACTION_NUMBER]
+set_action_loop_flag(flag)
+Updated_Counter()
+Clear_State(mode)
+xgo_action()
}
class MotionControl {
+float vx
+float vyaw
+uint16_t motor_speed
+int control_mode
+move()
+set_motor_angle(a1,a2,a3,a4,a5)
+set_motor_pos(p1,p2,p3,p4,p5)
}
class Actions {
+Wave()
+Naughty()
+Lookup()
+Rolling()
+Angry()
+Swimming()
+Pee()
+Stretch()
+Bouncing()
+Shaking()
+Sit()
+Keep_Sit()
+Sit_Reset()
+Scratch()
+Hug()
}
ActionEngine --> Actions : "selects"
MotionControl --> ActionEngine : "invokes"
MotionControl --> Actions : "executes"
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review]*
### Control Mode and Safety Interlocks
- control_mode:
  - 0: movement mode; vx/vyaw drive gait via move().
  - 1: direct-angle control; set_motor_angle() sends absolute angles.
- Safety interlocks:
  - Stall detection monitors position error and torque thresholds to prevent motor binding.
  - Zero-position calibration ensures consistent baseline.
  - Clear_State() resets motion and clears flags to avoid conflicts.

```mermaid
flowchart TD
A["Input: control_mode"] --> B{"control_mode == 0?"}
B --> |Yes| C["move(): compute DesPos from vx/vyaw"]
B --> |No| D["set_motor_angle(): set absolute angles"]
C --> E["SetMotorAngle(angle[], motor_speed)"]
D --> E
E --> F["SendMotorCommand() to servos"]
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review]*
### Audio Triggers and Gesture Synchronization
- Wake word and VAD:
  - AudioService detects wake words and VAD changes, signaling Application.
  - Application opens audio channels and transitions device states.
- Incoming audio and gestures:
  - Protocol receives TTS start/stop events; Application sets device state and plays sounds.
  - Board tools invoke actions (e.g., Wave, Hug) in sync with audio playback.
- Triple-click calibration:
  - A hardware button triple-click toggles calibration mode and saves zero positions.

```mermaid
sequenceDiagram
participant Mic as "Microphone"
participant AS as "AudioService"
participant App as "Application"
participant Proto as "Protocol"
participant Board as "Board Tools"
participant XGO as "xgo_control/xgo_action"
Mic->>AS : "Audio frames"
AS-->>App : "on_wake_word_detected / on_vad_change"
App->>Proto : "Open audio channel"
Proto-->>App : "Incoming JSON (TTS start)"
App->>Board : "Invoke action tool"
Board->>XGO : "Set Action_ID / Clear State"
AS-->>App : "PlaySound() queued"
App-->>AS : "PushPacketToDecodeQueue()"
AS-->>Mic : "Playback synchronized with gesture"
```

*Source: [audio_service.cc](../../../main/audio/audio_service.cc), [application.cc](../../../main/application.cc), [application.cc](../../../main/application.cc), [protocol.cc](../../../main/protocols/protocol.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review]*
### External Triggers and Autonomous Patterns
- Touch:
  - Triple-click on GPIO triggers calibration mode and zero-position saving.
- Commands:
  - Board tools expose actions as MCP tools; setting Action_ID triggers actions.
- Autonomous behavior:
  - Application state machine governs transitions; audio events influence state and action invocation.

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> Listening : "Wake word / Start"
Listening --> Speaking : "TTS start"
Speaking --> Idle : "TTS stop"
Idle --> Calibrating : "Triple-click"
Calibrating --> Idle : "Save zero positions"
```

*Source: [device_state_machine.cc](../../../main/device_state_machine.cc), [application.cc](../../../main/application.cc), [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [button.cc](../../../main/boards/common/button.cc)*
### Custom Action Creation and Chaining
- Creating a custom action:
  - Define a new action function in xgo_action.cc with a unique ID and add it to the switch in xgo_action().
  - Compute timepoints from durations and use Action_Counter to branch into phases.
  - Update motor positions and speeds per phase; call Clear_State(1) at the end to signal completion.
- Action chaining:
  - Use Clear_State(2) to reset motion and then set Action_ID to the next action to chain.
  - Alternatively, leverage set_action_loop_flag() to cycle through a predefined set of actions.

## Dependency Analysis
- Internal dependencies:
  - xgo.cc depends on xgo_action.h for action definitions and control flags.
  - lulu-esp32s3.cc registers MCP tools that set Action_ID or call Clear_State().
  - application.cc integrates AudioService and Protocol to orchestrate audio-driven actions.
- External integrations:
  - Protocol.h/cc defines the JSON interface for TTS and listen events.
  - DeviceStateMachine.h/cc validates state transitions triggered by audio and user input.

```mermaid
graph LR
XGO["xgo.cc"] --> XAH["xgo_action.h"]
XGO --> XAC["xgo_action.cc"]
LULU["lulu-esp32s3.cc"] --> XGO
APP["application.cc"] --> AUD["audio_service.h/cc"]
APP --> PROT["protocol.h/cc"]
APP --> DSM["device_state_machine.h/cc"]
```

*Source: [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.h — review], [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review], [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [application.cc](../../../main/application.cc), [audio_service.h](../../../main/audio/audio_service.h), [audio_service.cc](../../../main/audio/audio_service.cc), [protocol.h](../../../main/protocols/protocol.h), [protocol.cc](../../../main/protocols/protocol.cc), [device_state_machine.h](../../../main/device_state_machine.h), [device_state_machine.cc](../../../main/device_state_machine.cc)*
## Performance Considerations
- Frame pacing:
  - TS determines timing granularity; keep durations aligned to multiples of TS for predictable phases.
- Velocity control:
  - motor_speed scales movement smoothness; use moderate speeds for complex coordinated motions.
- Alternation strategy:
  - xgo_control() alternates move() and xgo_action() to balance locomotion and actions.
- Stall prevention:
  - Enable stall detection and adjust speeds/loads to avoid binding.
- Calibration:
  - Proper zero-position calibration reduces jitter and improves repeatability.


## Troubleshooting Guide
- Actions not triggering:
  - Verify Action_ID is set and control_mode is 0 for actions.
  - Ensure set_action_loop_flag() is used appropriately for continuous loops.
- Gestures not synchronized with audio:
  - Confirm AudioService is playing and Protocol is sending TTS events.
  - Check that Board tools invoke actions and Clear_State() is called before starting actions.
- Mechanical binding or stalls:
  - Enable stall detection and review logs for stall events.
  - Reduce motor_speed or simplify action phases.
- Calibration issues:
  - Triple-click to re-enter calibration and save zero positions.

## Conclusion
The motion sequencing and behavioral action system combines precise timing, coordinated multi-servo control, and robust safety mechanisms. By leveraging action loops, state tracking, and audio-driven triggers, it enables expressive, synchronized gestures that enhance user interaction. The modular design allows easy extension with custom actions and safe chaining, while integrated stall detection and calibration ensure reliable operation.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Reference: Key APIs and Variables
- Action loop and selection
  - set_action_loop_flag(flag): toggle continuous action looping
  - Action_ID: current action selector
  - ACTION_DONE: completion tracker for action sequencing
  - Updated_Counter(): increment per-action counter
  - Clear_State(mode): reset motion and flags
- Motion control
  - control_mode: 0 for movement, 1 for direct-angle control
  - move(): compute desired positions from vx/vyaw
  - set_motor_angle(a1,a2,a3,a4,a5): set servo angles
  - set_motor_pos(p1,p2,p3,p4,p5): set raw positions
  - motor_speed: global velocity for coordinated motion
- External triggers
  - Board tools: self.dog.* actions
  - AudioService: wake word/VAD callbacks
  - Protocol: TTS start/stop events

## References
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.h — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo_action.cc — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo.h — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/xgo.cc — review]
- [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]
- [audio_service.h](../../../main/audio/audio_service.h)
- [audio_service.cc](../../../main/audio/audio_service.cc)
- [application.h](../../../main/application.h)
- [application.cc](../../../main/application.cc)
- [protocol.h](../../../main/protocols/protocol.h)
- [protocol.cc](../../../main/protocols/protocol.cc)
- [device_state_machine.h](../../../main/device_state_machine.h)
- [device_state_machine.cc](../../../main/device_state_machine.cc)
- [button.h](../../../main/boards/common/button.h)
- [button.cc](../../../main/boards/common/button.cc)
