# Noise Suppression Algorithms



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
This document explains the audio front-end noise suppression algorithms and related processing in the system. The focus is on:
- Noise suppression techniques via the Audio Front-End (AFE) including spectral subtraction and Wiener filtering, and adaptive noise cancellation (ANC).
- Automatic gain control (AGC) implementation with dynamic range compression and level normalization.
- Beamforming and microphone array processing capabilities.
- Environmental noise adaptation and real-time parameter adjustment.
- Configuration parameters for different acoustic environments, performance benchmarks, and troubleshooting noisy audio issues.
- Practical integration examples showing processor initialization, parameter tuning, and pipeline integration.

Where applicable, the document maps the implementation to concrete source files and provides diagrams that reflect actual code relationships.

## Project Structure
The audio front-end is implemented around the AudioService orchestration layer, which coordinates the AudioCodec, AFE audio processor, wake word detection, and encoding/decoding. The AFE integrates with ESP-SR AFE to provide noise suppression, VAD, and AEC.

```mermaid
graph TB
subgraph "Application Layer"
APP["Application<br/>State machine and UI"]
end
subgraph "Audio Orchestration"
AS["AudioService<br/>queues, tasks, callbacks"]
APC["AudioProcessor (virtual)"]
AFE["AfeAudioProcessor<br/>ESP-SR AFE wrapper"]
CODEC["Es8388AudioCodec<br/>I2S/DAC/ADC"]
end
subgraph "External Services"
NET["Network Protocol<br/>(MQTT/WebSocket)"]
SRV["Server-side AEC/ASR (optional)"]
end
APP --> AS
AS --> APC
APC --> AFE
AFE --> CODEC
AS --> NET
AS --> SRV
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc), [es8388_audio_codec.cc](../../../../main/audio/codecs/es8388_audio_codec.cc)*
## Core Components
- AudioService: Central orchestrator managing input/output tasks, queues, Opus encoder/decoder, wake word detection, and AFE integration.
- AfeAudioProcessor: Wraps ESP-SR AFE for voice communication, enabling noise suppression, VAD, and AEC.
- Es8388AudioCodec: I2S-based codec providing ADC/DAC and optional reference input for echo cancellation.
- Application: Top-level state machine that controls AEC modes and audio pipeline lifecycle.

Key responsibilities:
- Noise suppression: Enabled via AFE configuration and model selection.
- AGC: Enabled in AFE configuration for automatic gain control.
- VAD: Integrated into AFE for speech activity detection.
- AEC: Device-side AEC via AFE or server-side AEC via protocol.

## Architecture Overview
The audio pipeline captures PCM frames, feeds them to the AFE for processing (noise suppression, AGC, VAD, AEC), encodes to Opus, and sends over the network. On the receive side, Opus is decoded and played through the codec.

```mermaid
sequenceDiagram
participant MIC as "Microphone"
participant CODEC as "Es8388AudioCodec"
participant AS as "AudioService"
participant AFE as "AfeAudioProcessor"
participant ENC as "Opus Encoder"
participant NET as "Network"
MIC->>CODEC : ADC samples
CODEC-->>AS : PCM frames
AS->>AFE : Feed PCM chunks
AFE-->>AS : Processed PCM (NS+AGC+VAD+AEC)
AS->>ENC : Enqueue PCM frames
ENC-->>AS : Opus packets
AS->>NET : Send packets
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc), [audio_service.cc](../../../../main/audio/audio_service.cc)*
## Detailed Component Analysis

### AFE Noise Suppression and AGC Implementation
- Noise suppression: The AFE configuration selects a noise suppression model and enables the NS engine. The AFE type for voice communication includes nonlinear noise suppression.
- AGC: Automatic gain control is enabled in the AFE configuration to normalize microphone sensitivity and dynamic range.
- VAD: Voice activity detection is tuned with higher sensitivity and faster silence/speech transitions.
- AEC: Device-side AEC can be toggled; when enabled, VAD is disabled to avoid interference.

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
-output_callback_
-vad_state_change_callback_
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
+EnableDeviceAec(...)
-AudioProcessorTask()
}
class AudioService {
+Initialize(codec)
+Start()
+EnableVoiceProcessing(enable)
+EnableDeviceAec(enable)
+EnableWakeWordDetection(enable)
+EnableAudioTesting(enable)
+PushPacketToDecodeQueue(...)
+PopPacketFromSendQueue()
+PlaySound(...)
+IsVoiceDetected()
}
AudioProcessor <|-- AfeAudioProcessor
AudioService --> AudioProcessor : "owns"
AudioService --> AfeAudioProcessor : "instantiates"
```

*Source: [audio_processor.h](../../../../main/audio/audio_processor.h), [afe_audio_processor.h](../../../../main/audio/processors/afe_audio_processor.h), [audio_service.h](../../../../main/audio/audio_service.h)*
### Automatic Gain Control (AGC) and Dynamic Range Compression
- AGC is enabled in the AFE configuration for voice communication mode, improving microphone sensitivity and suppressing background noise by normalizing input levels.
- The test firmware includes a software AGC simulation demonstrating dynamic range compression and RMS-based gain control, useful for understanding AGC behavior and tuning.

```mermaid
flowchart TD
Start(["Input PCM"]) --> ComputeRMS["Compute RMS amplitude"]
ComputeRMS --> Compare{"Below threshold?"}
Compare --> |Yes| IncreaseGain["Increase gain (attack)"]
Compare --> |No| DecreaseGain["Decrease gain (release)"]
IncreaseGain --> Clamp["Clamp gain within limits"]
DecreaseGain --> Clamp
Clamp --> Output(["Output PCM with AGC"])
```

*Source: [UNRESOLVED: test_firmware/main/test_hw.c — review]*
### Voice Activity Detection (VAD) and Speech Events
- The AFE configuration sets a higher VAD sensitivity and faster silence-to-speech detection thresholds.
- AudioService receives VAD state changes and forwards them to the application layer.

```mermaid
sequenceDiagram
participant AS as "AudioService"
participant AFE as "AfeAudioProcessor"
participant APP as "Application"
AS->>AFE : Start()
loop Processing
AFE-->>AS : VAD state change (speech/silence)
AS-->>APP : on_vad_change callback
end
```

*Source: [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc), [audio_service.cc](../../../../main/audio/audio_service.cc)*
### Adaptive Noise Cancellation (ANC) and Echo Cancellation (AEC)
- Device-side AEC: Controlled via AfeAudioProcessor::EnableDeviceAec. When enabled, VAD is disabled to prevent conflicts; when disabled, VAD is re-enabled.
- Server-side AEC: Supported by the protocol layer; Application manages AEC mode selection.

```mermaid
sequenceDiagram
participant APP as "Application"
participant AS as "AudioService"
participant AFE as "AfeAudioProcessor"
APP->>AS : SetAecMode(mode)
alt Device-side AEC
AS->>AFE : EnableDeviceAec(true)
AFE-->>AFE : disable_vad + enable_aec
else Server-side AEC
AS-->>AS : Use protocol AEC
else Off
AS->>AFE : EnableDeviceAec(false)
AFE-->>AFE : disable_aec + enable_vad
end
```

*Source: [application.cc](../../../../main/application.cc), [audio_service.cc](../../../../main/audio/audio_service.cc), [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc)*
### Beamforming and Microphone Array Processing
- The AFE configuration supports multi-channel input formats (e.g., "MM...R" where M is microphone channels and R is reference).
- The codec supports dual-channel input and optional reference input for echo cancellation, which can be leveraged for beamforming setups.
- The AFE type for voice communication includes nonlinear noise suppression suitable for array processing scenarios.

```mermaid
graph LR
MIC1["Mic 1"] --> AFE["AFE Multi-Channel Input"]
MIC2["Mic 2"] --> AFE
REF["Reference (optional)"] --> AFE
AFE --> PROC["Noise Suppression + Beamforming"]
PROC --> OUT["Processed PCM"]
```

*Source: [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc), [es8388_audio_codec.cc](../../../../main/audio/codecs/es8388_audio_codec.cc)*
### Environmental Noise Adaptation and Real-Time Parameter Adjustment
- The AFE configuration allows selecting noise suppression models and VAD models dynamically at runtime.
- VAD sensitivity and min-noise detection thresholds are tuned to improve responsiveness in varying environments.
- Device-side AEC can be toggled at runtime to adapt to acoustic conditions.

Practical steps:
- Select appropriate NS/VAD models via model lists passed to AFE initialization.
- Adjust VAD thresholds in AFE configuration for environment-specific performance.
- Toggle AEC on/off depending on whether the environment benefits from device-side ANC.

### Configuration Parameters for Different Acoustic Environments
Recommended adjustments based on observed AFE configuration:
- AFE type: Voice communication (includes nonlinear noise suppression).
- AFE mode: High performance.
- AEC mode: VoIP high performance for voice communication.
- VAD mode: Higher sensitivity mode.
- VAD min noise milliseconds: Reduced for faster speech detection.
- AGC: Enabled for dynamic range compression and level normalization.
- Memory allocation: Prefer PSRAM allocation for performance.

Environment-specific guidance:
- Quiet indoor: Lower VAD thresholds, enable AEC if reference input is available.
- Noisy indoor: Enable NS, moderate VAD sensitivity, enable AGC.
- Outdoor: Consider disabling AEC to avoid feedback, rely on NS and AGC.

### Performance Benchmarks and Testing
- The test firmware demonstrates AGC effectiveness by measuring SNR improvements between raw and AGC-processed signals in speech vs. pause conditions.
- Use these metrics to validate noise suppression and AGC tuning in your environment.

Typical measurements:
- SNR improvement with AGC enabled compared to raw signal RMS.
- Pause RMS reduction indicating noise suppression.

### Integration Examples and Code Paths
- Processor initialization and enabling voice processing:
  - [audio_service.cc](../../../../main/audio/audio_service.cc)
- Enabling device-side AEC:
  - [audio_service.cc](../../../../main/audio/audio_service.cc)
  - [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc)
- Pipeline integration (encoding and sending):
  - [audio_service.cc](../../../../main/audio/audio_service.cc)
- Codec setup and reference input:
  - [es8388_audio_codec.cc](../../../../main/audio/codecs/es8388_audio_codec.cc)

## Dependency Analysis
The AudioService composes the AFE audio processor and manages queues and tasks. The AFE processor depends on the codec for input/output and on ESP-SR AFE for signal processing.

```mermaid
graph TB
AS["AudioService"] --> APC["AudioProcessor (virtual)"]
AS --> AFE["AfeAudioProcessor"]
AFE --> CODEC["Es8388AudioCodec"]
AS --> ENCDEC["Opus Encoder/Decoder"]
AS --> NET["Protocol"]
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [afe_audio_processor.h](../../../../main/audio/processors/afe_audio_processor.h), [es8388_audio_codec.h](../../../../main/audio/codecs/es8388_audio_codec.h)*
## Performance Considerations
- PSRAM allocation: Both AFE and codec tasks allocate stacks in PSRAM to reduce CPU load and improve stability under continuous processing.
- Frame sizes: The pipeline uses fixed frame durations (e.g., 60 ms) for Opus encoding and 10 ms chunks for wake word/AFE processing.
- Resampling: When input sample rates differ from 16 kHz, resamplers are used to align with encoder/decoder expectations.

Recommendations:
- Prefer high-performance AFE mode for voice communication.
- Keep VAD thresholds tuned for the environment to minimize false positives/negatives.
- Monitor queue depths to avoid latency spikes.

## Troubleshooting Guide
Common noisy audio issues and remedies:
- Excess background noise:
  - Verify NS model is selected and enabled in AFE configuration.
  - Increase AGC aggressiveness by adjusting VAD thresholds and ensuring AGC remains enabled.
- Poor speech intelligibility:
  - Reduce AEC if reference input is not beneficial in the environment.
  - Switch to high-performance AFE mode and ensure PSRAM allocation is active.
- Intermittent speech detection:
  - Increase VAD sensitivity and reduce vad_min_noise_ms for faster transitions.
- Codec gain mismatch:
  - Confirm input gain settings and analog output volume are appropriate for the hardware.

Validation tips:
- Use the built-in audio testing mode to capture short segments and measure RMS and SNR.
- Compare AGC vs. raw signal performance using the software AGC simulation as a reference.

## Conclusion
The system integrates ESP-SR AFE for robust noise suppression, AGC, VAD, and AEC within a clean audio pipeline orchestrated by AudioService. Device-side AEC can be toggled for environment-specific optimization, while server-side AEC is available via the protocol layer. The provided configuration parameters and testing utilities enable effective tuning and troubleshooting for diverse acoustic environments.

## Appendices

### AFE Configuration Reference
- AFE type: Voice communication (includes nonlinear noise suppression).
- AFE mode: High performance.
- AEC mode: VoIP high performance for voice communication.
- VAD mode: Higher sensitivity mode.
- VAD min noise milliseconds: Reduced for faster speech detection.
- AGC: Enabled for dynamic range compression.
- Memory allocation: Prefer PSRAM allocation.

## References
- [afe_audio_processor.h](../../../../main/audio/processors/afe_audio_processor.h)
- [afe_audio_processor.cc](../../../../main/audio/processors/afe_audio_processor.cc)
- [audio_processor.h](../../../../main/audio/audio_processor.h)
- [audio_service.h](../../../../main/audio/audio_service.h)
- [audio_service.cc](../../../../main/audio/audio_service.cc)
- [application.h](../../../../main/application.h)
- [application.cc](../../../../main/application.cc)
- [es8388_audio_codec.h](../../../../main/audio/codecs/es8388_audio_codec.h)
- [es8388_audio_codec.cc](../../../../main/audio/codecs/es8388_audio_codec.cc)
- [UNRESOLVED: test_firmware/main/test_hw.c — review]
