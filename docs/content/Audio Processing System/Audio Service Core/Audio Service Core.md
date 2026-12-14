# Audio Service Core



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
This document provides comprehensive documentation for the AudioService core class that orchestrates the entire audio processing pipeline. It explains initialization of codec, Opus encoder/decoder, and resamplers; describes the three concurrent tasks (AudioInputTask, AudioOutputTask, OpusCodecTask); documents the event-driven architecture using FreeRTOS event groups; covers queue management for audio packets and timestamps; and details power management, idle detection, and resource cleanup. It also includes configuration examples and performance tuning guidelines tailored to different audio environments.

## Project Structure
The audio subsystem is organized around a central AudioService coordinator that manages:
- Codec abstraction and hardware I/O
- Audio processors (wake word detection and voice processing)
- Opus encoder/decoder and resampling
- Inter-task queues and synchronization primitives
- Power management and idle detection
- Integration with higher-level application state machine

```mermaid
graph TB
subgraph "Audio Subsystem"
AS["AudioService<br/>Coordinator"]
AC["AudioCodec<br/>I2S/DAC/ADC"]
AP["AudioProcessor<br/>(AFE or None)"]
WW["WakeWord<br/>(AFE or ESP)"]
OC["Opus Encoder/Decoder"]
RS["Resamplers<br/>Input/Output"]
Q1["Encode Queue"]
Q2["Send Queue"]
Q3["Decode Queue"]
Q4["Playback Queue"]
TS["Timestamp Queue"]
end
subgraph "Tasks"
T1["AudioInputTask"]
T2["AudioOutputTask"]
T3["OpusCodecTask"]
end
AS --> AC
AS --> AP
AS --> WW
AS --> OC
AS --> RS
AS --> Q1
AS --> Q2
AS --> Q3
AS --> Q4
AS --> TS
T1 --> Q1
T1 --> Q2
T1 --> TS
T2 --> Q4
T3 --> Q1
T3 --> Q2
T3 --> Q3
T3 --> Q4
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_codec.h](../../../../main/audio/audio_codec.h), [audio_processor.h](../../../../main/audio/audio_processor.h), [wake_word.h](../../../../main/audio/wake_word.h)*
## Core Components
- AudioService: Central coordinator managing initialization, task orchestration, queues, event groups, and power management.
- AudioCodec: Hardware abstraction for I2S input/output and volume/gain controls.
- AudioProcessor: Voice processing pipeline (AFE-based or stub).
- WakeWord: Wake word detection (AFE-based or ESP-based).
- Opus Encoder/Decoder: ESP-ADF wrappers for audio compression and decompression.
- Resamplers: Rate conversion for input/output sample rates.
- Queues: Four primary queues for encode/send/decode/playback and a timestamp queue for server AEC.

Key responsibilities:
- Initialization: Start codec, configure Opus encoder/decoder, set up resamplers, create event group and timers.
- Concurrent tasks: Capture microphone, playback speakers, and perform Opus encode/decode.
- Event-driven coordination: FreeRTOS event groups for wake word, voice processing, and audio testing modes.
- Queue management: Producer/consumer queues with bounded capacity and condition variables.
- Power management: Idle detection and automatic codec power gating.
- Resource cleanup: Proper shutdown and FreeRTOS handle deletion.

## Architecture Overview
The AudioService implements a producer-consumer pipeline with three tasks:
- AudioInputTask: Reads from codec, optionally feeds wake word and audio processor, and pushes tasks to the encode queue.
- OpusCodecTask: Encodes PCM to Opus packets (send queue) and decodes Opus packets to PCM (playback queue).
- AudioOutputTask: Pulls PCM from playback queue and writes to codec.

```mermaid
sequenceDiagram
participant MIC as "Microphone"
participant AC as "AudioCodec"
participant AI as "AudioInputTask"
participant ENC as "OpusEncoder"
participant OC as "OpusCodecTask"
participant DEC as "OpusDecoder"
participant AO as "AudioOutputTask"
participant SPK as "Speaker"
MIC->>AC : ADC samples
AC->>AI : PCM frames
AI->>AI : Optional wake word / processor
AI->>OC : AudioTask (PCM)
OC->>ENC : Encode PCM
ENC-->>OC : Opus packet
OC-->>AI : Send Queue available
AI->>AO : Send Queue -> Packet
AO->>DEC : Decode Opus
DEC-->>AO : PCM frame
AO->>AC : PCM to DAC
AC->>SPK : Audio output
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc)*
## Detailed Component Analysis

### AudioService Initialization and Lifecycle
- Codec startup: The codec is started first; sample rates and channels are queried for downstream configuration.
- Opus configuration: Encoder and decoder are opened with fixed frame duration and VBR/DTX settings; frame size and output buffer sizes are computed.
- Resampler setup: Input resampler is created when codec input rate differs from encoder rate; output resampler is created when decoder rate differs from codec output rate.
- AudioProcessor and WakeWord: Processor output callback pushes PCM to encode queue; VAD state updates are propagated via callbacks.
- Power timer: A periodic timer checks idle periods and powers down codec input/output when inactive.

```mermaid
flowchart TD
Start(["Initialize(codec)"]) --> StartCodec["Start codec"]
StartCodec --> OpenDecoder["Open Opus decoder"]
OpenDecoder --> OpenEncoder["Open Opus encoder"]
OpenEncoder --> CheckInputRate{"Input rate == 16kHz?"}
CheckInputRate --> |No| CreateInputResampler["Create input resampler"]
CheckInputRate --> |Yes| InitProcessor["Init AudioProcessor callbacks"]
CreateInputResampler --> InitProcessor
InitProcessor --> CreatePowerTimer["Create power timer"]
CreatePowerTimer --> End(["Ready"])
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc)*
### AudioInputTask: Microphone Data Capture
- Waits on event group bits for audio testing, wake word, or voice processing modes.
- Reads PCM frames from codec; applies input resampler if needed.
- Feeds wake word and/or audio processor depending on active modes.
- For audio testing mode, converts stereo to mono and pushes to a dedicated testing queue.

```mermaid
flowchart TD
Enter(["AudioInputTask loop"]) --> WaitEvents["Wait for event bits"]
WaitEvents --> ModeCheck{"Which mode?"}
ModeCheck --> |Audio Testing| TestPath["Read PCM -> Mono -> Encode to testing queue"]
ModeCheck --> |Wake Word / Processor| ProcPath["Read PCM -> Feed wake word / processor"]
ModeCheck --> |None| WaitEvents
TestPath --> WaitEvents
ProcPath --> WaitEvents
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc)*
### AudioOutputTask: Speaker Playback
- Waits on playback queue availability.
- Enables codec output if needed and writes PCM frames to codec.
- Updates last output time for power management.
- Records timestamps for server AEC when available.

```mermaid
sequenceDiagram
participant AO as "AudioOutputTask"
participant Q as "Playback Queue"
participant AC as "AudioCodec"
AO->>Q : Pop AudioTask
AO->>AC : EnableOutput(true) if needed
AO->>AC : OutputData(pcm)
AO->>AO : Update last output time
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc)*
### OpusCodecTask: Encoding and Decoding Operations
- Encodes PCM to Opus packets for send queue when space is available.
- Decodes Opus packets to PCM for playback queue when space is available.
- Dynamically reconfigures decoder when incoming packet sample rate/frame duration changes.
- Applies output resampler when decoder sample rate differs from codec output rate.

```mermaid
flowchart TD
Loop(["OpusCodecTask loop"]) --> CheckDecode{"Decode queue not empty<br/>and playback queue < max?"}
CheckDecode --> |Yes| Decode["Decode Opus -> PCM"]
Decode --> ResampleOut{"Decoder rate == codec output rate?"}
ResampleOut --> |No| CreateResampler["Create output resampler"]
ResampleOut --> |Yes| EnqueuePlayback["Enqueue PCM to playback queue"]
CheckDecode --> |No| CheckEncode{"Encode queue not empty<br/>and send queue < max?"}
CheckEncode --> |Yes| Encode["Encode PCM -> Opus"]
Encode --> RouteSend{"Route to send or testing?"}
RouteSend --> |Send| EnqueueSend["Enqueue to send queue"]
RouteSend --> |Testing| EnqueueTesting["Enqueue to testing queue"]
CheckEncode --> |No| Loop
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc)*
### Event-Driven Architecture with FreeRTOS Event Groups
- Event bits:
  - Audio testing running
  - Wake word running
  - Voice processor running
  - Playback not empty
- Tasks coordinate via event bits; enabling/disabling modes toggles bits to start/stop processing paths.

```mermaid
flowchart TD
Modes["Event Bits"] --> Testing["AS_EVENT_AUDIO_TESTING_RUNNING"]
Modes --> Wake["AS_EVENT_WAKE_WORD_RUNNING"]
Modes --> Proc["AS_EVENT_AUDIO_PROCESSOR_RUNNING"]
Modes --> Play["AS_EVENT_PLAYBACK_NOT_EMPTY"]
Testing --> AI["AudioInputTask"]
Wake --> AI
Proc --> AI
Play --> AO["AudioOutputTask"]
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc)*
### Queue Management System
- Encode queue: Holds AudioTask items (PCM frames) produced by AudioInputTask.
- Send queue: Holds encoded Opus packets for transmission.
- Decode queue: Holds incoming Opus packets for playback.
- Playback queue: Holds PCM frames for speaker output.
- Timestamp queue: Maintains timestamps for server AEC alignment.
- Synchronization: Mutex and condition variables protect queues; bounded capacities prevent unbounded memory growth.

```mermaid
graph LR
AI["AudioInputTask"] --> EQ["Encode Queue"]
EQ --> OC["OpusCodecTask"]
OC --> SQ["Send Queue"]
OC --> DQ["Decode Queue"]
DQ --> OC
OC --> PQ["Playback Queue"]
PQ --> AO["AudioOutputTask"]
OC --> TS["Timestamp Queue"]
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [audio_service.cc](../../../../main/audio/audio_service.cc)*
### Power Management and Idle Detection
- Periodic power timer checks last input/output activity.
- Powers down codec input/output after timeout to conserve energy.
- Timer interval switches to shorter intervals when codec is active to reduce latency.

```mermaid
flowchart TD
Tick["Timer tick"] --> CheckIn["Check input elapsed"]
CheckIn --> InTimeout{"> AUDIO_POWER_TIMEOUT_MS?"}
InTimeout --> |Yes| DisableIn["Disable codec input"]
InTimeout --> |No| CheckOut["Check output elapsed"]
DisableIn --> CheckOut
CheckOut --> OutTimeout{"> AUDIO_POWER_TIMEOUT_MS?"}
OutTimeout --> |Yes| DisableOut["Disable codec output"]
OutTimeout --> |No| Done["Done"]
DisableOut --> Done
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.h](../../../../main/audio/audio_service.h)*
### Codec Abstraction and Hardware Options
- AudioCodec defines the interface for I2S-based hardware with input/output enablement, volume/gain control, and data transfer.
- Concrete implementations include ES8388 and ES8389 codecs, supporting duplex operation and external amplification pins.

```mermaid
classDiagram
class AudioCodec {
+SetOutputVolume(volume)
+SetInputGain(gain)
+EnableInput(enable)
+EnableOutput(enable)
+OutputData(data)
+InputData(data)
+Start()
+input_sample_rate()
+output_sample_rate()
+input_channels()
+output_channels()
+input_enabled()
+output_enabled()
}
class Es8388AudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
}
class Es8389AudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
}
AudioCodec <|-- Es8388AudioCodec
AudioCodec <|-- Es8389AudioCodec
```

*Source: [audio_codec.h](../../../../main/audio/audio_codec.h), [es8388_audio_codec.h](../../../../main/audio/codecs/es8388_audio_codec.h), [es8389_audio_codec.h](../../../../main/audio/codecs/es8389_audio_codec.h)*
### Audio Processor and Wake Word Integration
- AudioProcessor interface supports initialization, feeding PCM, starting/stopping, and VAD state callbacks.
- WakeWord interface supports initialization, feeding PCM, wake word detection callbacks, and encoding captured wake word data.
- AFE-based implementations provide advanced features on supported targets.

```mermaid
classDiagram
class AudioProcessor {
+Initialize(codec, frame_duration_ms, models_list)
+Feed(data)
+Start()
+Stop()
+IsRunning()
+OnOutput(callback)
+OnVadStateChange(callback)
+GetFeedSize()
+EnableDeviceAec(enable)
}
class WakeWord {
+Initialize(codec, models_list)
+Feed(data)
+OnWakeWordDetected(callback)
+Start()
+Stop()
+GetFeedSize()
+EncodeWakeWordData()
+GetWakeWordOpus(opus)
+GetLastDetectedWakeWord()
}
class AfeAudioProcessor
class AfeWakeWord
AudioProcessor <|-- AfeAudioProcessor
WakeWord <|-- AfeWakeWord
```

*Source: [audio_processor.h](../../../../main/audio/audio_processor.h), [wake_word.h](../../../../main/audio/wake_word.h), [afe_audio_processor.h](../../../../main/audio/processors/afe_audio_processor.h), [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h)*
### Sound Playback Pipeline (OGG Demuxer)
- Incoming OGG audio is demuxed to raw Opus frames; demuxer emits decoded PCM with sample rate and payload.
- Decoded PCM is pushed to the decode queue for playback.

```mermaid
sequenceDiagram
participant APP as "Application"
participant AS as "AudioService"
participant OD as "OggDemuxer"
participant DQ as "Decode Queue"
APP->>AS : PlaySound(OGG bytes)
AS->>OD : Reset + Process
OD-->>AS : OnDemuxerFinished(data, sample_rate, size)
AS->>DQ : Push AudioStreamPacket
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [ogg_demuxer.h](../../../../main/audio/demuxer/ogg_demuxer.h)*
### Integration with Application State Machine
- Application initializes AudioService, registers callbacks, and drives audio operations based on device state transitions.
- Events from AudioService (send queue available, wake word detected, VAD change) are forwarded to the main event loop.

```mermaid
sequenceDiagram
participant APP as "Application"
participant AS as "AudioService"
APP->>AS : Initialize(codec)
APP->>AS : Start()
AS-->>APP : on_send_queue_available
AS-->>APP : on_wake_word_detected
AS-->>APP : on_vad_change
APP->>APP : Handle events (MAIN_EVENT_*)
```

*Source: [application.cc](../../../../main/application.cc), [application.cc](../../../../main/application.cc), [audio_service.h](../../../../main/audio/audio_service.h)*
## Dependency Analysis
- AudioService depends on:
  - AudioCodec for hardware I/O
  - AudioProcessor for voice processing
  - WakeWord for wake word detection
  - ESP-ADF Opus encoder/decoder and resamplers
  - FreeRTOS for tasks, event groups, and timers
- Coupling:
  - AudioService coordinates queues and event bits; tasks are loosely coupled via shared state.
  - Processor/WakeWord are swappable implementations behind interfaces.
- External integrations:
  - Board abstraction supplies the codec instance.
  - Application orchestrates lifecycle and state transitions.

```mermaid
graph TB
AS["AudioService"] --> AC["AudioCodec"]
AS --> AP["AudioProcessor"]
AS --> WW["WakeWord"]
AS --> OC["Opus (ESP-ADF)"]
AS --> RS["Resamplers (ESP-AE)"]
AS --> EG["FreeRTOS EventGroup"]
AS --> TM["FreeRTOS Timer"]
AS --> BRD["Board"]
BRD --> AC
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [board.h](../../../../main/boards/common/board.h)*
## Performance Considerations
- Frame duration: Fixed at 60 ms for encoder/decoder; impacts latency and CPU usage.
- Queue sizing:
  - Encode queue max: 2 tasks
  - Playback queue max: 2 tasks
  - Decode queue max: proportional to 2400 ms window
  - Send queue max: proportional to 2400 ms window
  - Timestamp queue max: 3 timestamps
- Stack allocation: PSRAM-backed static stacks for tasks to reduce heap pressure.
- Resampling: Input resampler when codec input rate differs from encoder rate; output resampler when decoder rate differs from codec output rate.
- Power management: Idle timeouts reduce power; short timer intervals when devices are active.
- Recommendations:
  - Tune frame duration for latency vs. CPU trade-offs.
  - Monitor queue depths; adjust model list or processing complexity to keep queues under load.
  - Ensure adequate PSRAM allocation for static stacks.
  - Validate sample rate compatibility between server and codec to minimize resampling overhead.


## Troubleshooting Guide
- Encoder/decoder creation failures:
  - Check return codes from open operations and verify configuration parameters.
- Resampler creation failures:
  - Verify rate conversion configurations and ensure resampler handles are closed before recreation.
- Queue saturation:
  - Monitor queue sizes; implement backpressure or increase queue capacity if needed.
- Idle power-down:
  - Confirm power timer is active and last input/output timestamps are being updated.
- Wake word or processor not triggering:
  - Verify event bits are set and tasks are running; check initialization and start calls.
- Sound playback issues:
  - Ensure OGG demuxer finishes and packets are pushed to decode queue; confirm codec output is enabled.

## Conclusion
AudioService provides a robust, event-driven audio pipeline with clear separation of concerns. Its design enables efficient concurrent processing, flexible codec support, and power-aware operation. By tuning queue sizes, frame durations, and resampling parameters, developers can adapt the system to diverse audio environments while maintaining stability and responsiveness.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Examples and Tuning Guidelines
- Opus encoder configuration:
  - Sample rate: 16 kHz
  - Channels: Mono
  - Bitrate: Auto
  - Frame duration: 60 ms
  - Application mode: Audio
  - Complexity: 0
  - FEC: Disabled
  - DTX: Enabled
  - VBR: Enabled
- Queue sizing:
  - MAX_ENCODE_TASKS_IN_QUEUE: 2
  - MAX_PLAYBACK_TASKS_IN_QUEUE: 2
  - MAX_DECODE_PACKETS_IN_QUEUE: 2400 / frame_duration_ms
  - MAX_SEND_PACKETS_IN_QUEUE: 2400 / frame_duration_ms
  - MAX_TIMESTAMPS_IN_QUEUE: 3
- Power management:
  - AUDIO_POWER_TIMEOUT_MS: 15000
  - AUDIO_POWER_CHECK_INTERVAL_MS: 1000
- Audio testing:
  - AUDIO_TESTING_MAX_DURATION_MS: 10000

## References
- [audio_service.h](../../../../main/audio/audio_service.h)
- [audio_service.cc](../../../../main/audio/audio_service.cc)
- [audio_codec.h](../../../../main/audio/audio_codec.h)
- [audio_codec.cc](../../../../main/audio/audio_codec.cc)
- [audio_processor.h](../../../../main/audio/audio_processor.h)
- [wake_word.h](../../../../main/audio/wake_word.h)
- [afe_audio_processor.h](../../../../main/audio/processors/afe_audio_processor.h)
- [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h)
- [es8388_audio_codec.h](../../../../main/audio/codecs/es8388_audio_codec.h)
- [es8389_audio_codec.h](../../../../main/audio/codecs/es8389_audio_codec.h)
- [ogg_demuxer.h](../../../../main/audio/demuxer/ogg_demuxer.h)
- [application.h](../../../../main/application.h)
- [application.cc](../../../../main/application.cc)
- [board.h](../../../../main/boards/common/board.h)
