# Automatic Gain Control (AGC)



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
This document explains the Automatic Gain Control (AGC) system in the project, focusing on digital gain stages, AGC loop dynamics, and level normalization algorithms. It covers how AGC is integrated with microphone preamplification, ADC clipping prevention, and speaker volume optimization. It also documents AGC parameter tuning for different input sources, room environments, and user preferences, and describes the relationship between AGC and other audio processing stages such as noise suppression and echo cancellation. Finally, it provides configuration examples, troubleshooting guidance, and performance monitoring techniques.

## Project Structure
The AGC implementation spans several layers:
- Audio capture and playback via the codec layer
- Voice processing pipeline that includes AGC, VAD, noise suppression, and optional AEC
- Encoding/decoding and transport queues
- Optional hardware AGC via device AEC and software AGC simulation in tests

```mermaid
graph TB
subgraph "Hardware"
MIC["Microphone"]
CODEC["Audio Codec<br/>Es8311"]
SPK["Speaker"]
end
subgraph "Software"
AUDIOSRV["AudioService"]
PROC["AfeAudioProcessor<br/>AGC/VAD/NS/AEC"]
ENCDEC["Opus Encoder/Decoder"]
DBG["AudioDebugger"]
end
MIC --> CODEC
CODEC --> AUDIOSRV
AUDIOSRV --> PROC
PROC --> ENCDEC
ENCDEC --> AUDIOSRV
AUDIOSRV --> CODEC
CODEC --> SPK
AUDIOSRV -. optional .-> DBG
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [audio_service.cc](../../../../main/audio/audio_service.cc), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc), [es8311_audio_codec.cc](../../../../main/audio/codecs/es8311_audio_codec.cc)*
## Core Components
- AudioService orchestrates capture, processing, encoding, decoding, and playback. It initializes the codec, sets up encoders/decoders, and manages queues and tasks.
- AfeAudioProcessor integrates the ESP AFE (Audio Front End) which includes AGC, VAD, NS, and AEC. AGC is enabled in the AFE configuration.
- AudioCodec abstracts the hardware codec (e.g., Es8311) and exposes input gain and output volume controls.
- AudioDebugger optionally streams raw PCM for external analysis.

Key AGC-related highlights:
- AGC is enabled in the AFE configuration within AfeAudioProcessor initialization.
- The codec exposes input gain and output volume APIs for preamp and speaker volume control.
- A software AGC simulation exists in the test firmware to demonstrate AGC behavior.

## Architecture Overview
The AGC system operates within the voice processing pipeline. The flow below shows how audio moves from capture through processing and playback, highlighting where AGC is applied.

```mermaid
sequenceDiagram
participant Mic as "Microphone"
participant Codec as "AudioCodec"
participant AS as "AudioService"
participant Proc as "AfeAudioProcessor"
participant AFE as "AFE (AGC/VAD/NS/AEC)"
participant Enc as "Opus Encoder"
participant Net as "Network"
participant Dec as "Opus Decoder"
participant Spk as "Speaker"
Mic->>Codec : Capture PCM
Codec->>AS : Deliver PCM frames
AS->>Proc : Feed PCM frames
Proc->>AFE : Process (AGC/VAD/NS/AEC)
AFE-->>Proc : Normalized PCM
Proc-->>AS : Frames for encoding
AS->>Enc : Encode frames
Enc-->>AS : Opus packets
AS->>Net : Send packets
Net-->>AS : Receive packets
AS->>Dec : Decode packets
Dec-->>AS : PCM frames
AS->>Codec : Playback PCM
Codec-->>Spk : Drive speaker
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc)*
## Detailed Component Analysis

### AFE AGC and Voice Processing Pipeline
The AFE configuration enables AGC and sets VAD sensitivity and modes. The processor task fetches processed frames and emits normalized PCM to downstream components. VAD state changes are propagated to the service.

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
class AfeAudioProcessor {
-event_group_
-afe_iface_
-afe_data_
-codec_
-frame_samples_
-is_speaking_
-input_buffer_
-output_buffer_
-task_stack_
-task_tcb_
+Initialize(...)
+Feed(...)
+Start()
+Stop()
+IsRunning()
+OnOutput(...)
+OnVadStateChange(...)
+GetFeedSize()
+EnableDeviceAec(enable)
-AudioProcessorTask()
}
class AudioService {
+Initialize(codec)
+Start()
+Stop()
+EnableVoiceProcessing(enable)
+EnableDeviceAec(enable)
+PushPacketToDecodeQueue(...)
+PopPacketFromSendQueue()
-AudioInputTask()
-AudioOutputTask()
-OpusCodecTask()
}
AudioProcessor <|-- AfeAudioProcessor
AudioService --> AudioProcessor : "owns and feeds"
```

*Source: [audio_processor.h](../../../../main/audio/audio_processor.h), [afe_audio_processor.h](../../../../main/audio/processors/afe_audio_processor.h), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc), [audio_service.cc](../../../../main/audio/audio_service.cc)*
### Software AGC Simulation (Test Firmware)
A lightweight software AGC demonstrates the AGC loop dynamics:
- Target RMS drives desired gain
- Attack/release coefficients control rise/fall speed
- Clamp desired gain within bounds
- Apply gain to input RMS to produce output RMS

```mermaid
flowchart TD
Start(["Enter soft_agc_process"]) --> CheckZero["input_rms < 1?"]
CheckZero --> |Yes| ReturnRaw["Return input_rms"]
CheckZero --> |No| ComputeGain["desired_gain = target_rms / input_rms"]
ComputeGain --> ClampHigh["desired_gain > 20.0?"]
ClampHigh --> |Yes| CapHigh["desired_gain = 20.0"]
ClampHigh --> |No| ClampLow["desired_gain < 0.1?"]
ClampLow --> |Yes| CapLow["desired_gain = 0.1"]
ClampLow --> |No| KeepGain["Use desired_gain"]
CapHigh --> GainComp["Compare desired_gain vs current gain"]
CapLow --> GainComp
KeepGain --> GainComp
GainComp --> |desired < gain| Attack["gain = gain*(1 - attack_coef) + desired_gain*attack_coef"]
GainComp --> |otherwise| Release["gain = gain*(1 - release_coef) + desired_gain*release_coef"]
Attack --> Output["Return input_rms * gain"]
Release --> Output
```

*Source: [UNRESOLVED: test_firmware/main/test_hw.c — review]*
### Codec Input Gain and Output Volume
The codec layer exposes:
- Input gain adjustment for microphone preamplification
- Output volume control for speaker playback
These APIs are used to prevent ADC clipping and optimize speaker volume.

```mermaid
classDiagram
class AudioCodec {
+SetInputGain(gain)
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
+InputData(data)
+OutputData(data)
+Start()
+duplex()
+input_sample_rate()
+output_sample_rate()
+input_channels()
+output_channels()
+output_volume()
+input_gain()
}
class Es8311AudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
-UpdateDeviceState()
-Read(...)
-Write(...)
}
AudioCodec <|-- Es8311AudioCodec
```

*Source: [audio_codec.h](../../../../main/audio/audio_codec.h), [es8311_audio_codec.h](../../../../main/audio/codecs/es8311_audio_codec.h), [es8311_audio_codec.cc](../../../../main/audio/codecs/es8311_audio_codec.cc)*
### Device AEC Toggle and AGC Interaction
AudioService allows enabling/disabling device AEC, which toggles between VAD and AEC modes in the AFE. While AGC remains enabled, AEC affects echo cancellation and can influence perceived loudness and stability.

```mermaid
sequenceDiagram
participant AS as "AudioService"
participant Proc as "AfeAudioProcessor"
participant AFE as "AFE"
AS->>Proc : EnableDeviceAec(enable)
alt enable == true
Proc->>AFE : disable_vad() + enable_aec()
else
Proc->>AFE : disable_aec() + enable_vad()
end
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc)*
## Dependency Analysis
- AudioService depends on AudioCodec for I/O and on AfeAudioProcessor for voice processing.
- AfeAudioProcessor depends on the ESP AFE library and exposes AGC/VAD/NS/AEC capabilities.
- AudioDebugger is optional and streams raw PCM for external analysis.

```mermaid
graph LR
AS["AudioService"] --> AC["AudioCodec"]
AS --> AP["AfeAudioProcessor"]
AP --> AFE["ESP AFE (AGC/VAD/NS/AEC)"]
AS -. optional .-> AD["AudioDebugger"]
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc), [audio_debugger.h](../../../../main/audio/processors/audio_debugger.h)*
## Performance Considerations
- AGC responsiveness: Attack and decay coefficients determine how quickly the system adapts to level changes. Lower attack/decay values increase responsiveness but may cause audible pumping if too aggressive.
- Frame duration: Longer frames smooth RMS estimation but increase latency; shorter frames reduce latency but may be noisier.
- Buffering and queues: Ensure adequate queue depths to avoid stalls during encoding/decoding and playback.
- Hardware AGC vs software AGC: Hardware AGC reduces CPU load and provides consistent behavior across platforms; software AGC is useful for experimentation and tuning.
- Power management: The codec automatically powers down inputs/outputs after inactivity to save power.


## Troubleshooting Guide
Common AGC-related issues and remedies:
- Microphone too quiet
  - Increase codec input gain to boost microphone preamplification.
  - Verify AGC is enabled in the AFE configuration.
- Distorted or clipped audio
  - Reduce input gain to prevent ADC saturation.
  - Monitor peak levels and adjust accordingly.
- Speaker too loud or quiet
  - Adjust codec output volume for speaker playback.
- Echo or instability
  - Enable device AEC via AudioService to improve echo cancellation.
  - Ensure proper VAD thresholds and NS settings.
- Noisy background
  - Confirm noise suppression is enabled in the AFE configuration.
  - Tune VAD sensitivity to avoid false positives.
- Monitoring
  - Use AudioDebugger to stream raw PCM for external analysis.
  - Observe VAD state transitions and adjust thresholds.

## Conclusion
The AGC system integrates hardware-based AGC via the ESP AFE with configurable microphone preamplification and speaker volume control. The pipeline supports VAD, noise suppression, and AEC, enabling robust voice processing across diverse environments. Proper tuning of AGC parameters, combined with input/output gain control and AEC, yields optimal audio quality and user experience.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### AGC Parameter Tuning Guidelines
- Target level (RMS): Choose a target RMS that keeps speech intelligible without clipping. Start with moderate values and adjust based on measured pause RMS.
- Attack coefficient: Lower values adapt faster but risk audible pumping; higher values are smoother but slower.
- Decay coefficient: Balance responsiveness to speech onset and stability during pauses.
- Input gain: Increase for weak microphones; decrease to avoid clipping near loud sounds.
- Output volume: Set to comfortable listening levels; avoid excessive volume that causes distortion.


### Configuration Examples
- Enable voice processing with AGC/VAD/NS/AEC:
  - Call AudioService::EnableVoiceProcessing(true) to initialize and start AfeAudioProcessor.
- Enable device AEC:
  - Call AudioService::EnableDeviceAec(true) to switch AFE to AEC mode.
- Adjust input gain:
  - Use AudioCodec::SetInputGain(value) to increase microphone preamplification.
- Adjust output volume:
  - Use AudioCodec::SetOutputVolume(value) to control speaker volume.

## References
- [UNRESOLVED: test_firmware/main/test_hw.c — review]
- [audio_service.h](../../../../main/audio/audio_service.h)
- [audio_service.cc](../../../../main/audio/audio_service.cc)
- [audio_processor.h](../../../../main/audio/audio_processor.h)
- [afe_audio_processor.h](../../../../main/audio/processors/afe_audio_processor.h)
- [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc)
- [audio_codec.h](../../../../main/audio/audio_codec.h)
- [es8311_audio_codec.h](../../../../main/audio/codecs/es8311_audio_codec.h)
- [es8311_audio_codec.cc](../../../../main/audio/codecs/es8311_audio_codec.cc)
- [audio_debugger.h](../../../../main/audio/processors/audio_debugger.h)
- [audio_debugger.cc](../../../../main/audio/processors/audio_debugger.cc)
