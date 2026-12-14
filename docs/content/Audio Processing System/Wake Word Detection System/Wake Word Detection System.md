# Wake Word Detection System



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
This document explains the wake word detection system used in the project. It covers the wake word architecture, platform-specific implementations (AFE wake word for ESP32-S3 and ESP wake word for other targets), model loading and initialization, detection thresholds, callback integration with the main audio pipeline, custom wake word training and filtering, and performance/power optimization strategies for continuous listening modes.

## Project Structure
The wake word system is implemented as a pluggable interface with platform-specific backends and integrates with the central audio pipeline.

```mermaid
graph TB
subgraph "Audio Pipeline"
AS["AudioService<br/>Central orchestrator"]
AP["AudioProcessor<br/>(optional)"]
AC["AudioCodec"]
end
subgraph "Wake Word Backends"
WWI["WakeWord (interface)"]
AFE["AfeWakeWord<br/>(ESP32-S3)"]
ESPWW["EspWakeWord<br/>(Other targets)"]
MN["CustomWakeWord<br/>(Multinet)"]
end
AS --> WWI
WWI --> AFE
WWI --> ESPWW
WWI --> MN
AS --> AC
AS --> AP
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc), [wake_word.h](../../../../main/audio/wake_word.h), [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h), [esp_wake_word.h](../../../../main/audio/wake_words/esp_wake_word.h), [custom_wake_word.h](../../../../main/audio/wake_words/custom_wake_word.h)*
## Core Components
- WakeWord interface defines the contract for wake word backends.
- AfeWakeWord: AFE-based wake word for ESP32-S3 with high-performance AFE configuration and Opus encoding support.
- EspWakeWord: ESP-IDF wake word backend for non-ESP32-S3 targets.
- CustomWakeWord: Multinet-based custom wake word with configurable commands, thresholds, and durations.
- AudioService: Central controller that initializes, selects, and runs the appropriate wake word backend, coordinates with the audio pipeline, and exposes callbacks.

Key responsibilities:
- Model discovery and initialization via model lists.
- Frame-based feeding and detection loop.
- Callback dispatch to the audio pipeline.
- Optional Opus encoding of captured wake word audio for downstream processing.

## Architecture Overview
The system dynamically selects a wake word backend based on the target and available models. The AudioService manages lifecycle, event groups, and queues, while each backend encapsulates detection logic and optional audio capture/encoding.

```mermaid
sequenceDiagram
participant APP as "Application"
participant AS as "AudioService"
participant WW as "WakeWord Backend"
participant AC as "AudioCodec"
participant Q as "Encode/Playback Queues"
APP->>AS : SetModelsList(models_list)
AS->>AS : Select backend by target and model availability
AS->>WW : Initialize(codec, models_list)
WW-->>AS : OK or error
APP->>AS : EnableWakeWordDetection(true)
AS->>WW : Start()
AS->>AC : Start()
loop Audio input loop
AS->>AC : ReadAudioData()
AC-->>AS : PCM frame
AS->>WW : Feed(frame)
alt Detected
WW-->>AS : OnWakeWordDetected(wake_word)
AS->>AS : EncodeWakeWord()
AS->>Q : Push encoded packet
end
end
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc)*
## Detailed Component Analysis

### WakeWord Interface
Defines the unified API for all wake word backends:
- Initialize: prepare codec and model list.
- Feed: submit PCM frames for detection.
- OnWakeWordDetected: register callback for detection events.
- Start/Stop: control lifecycle.
- GetFeedSize: required frame size per backend.
- EncodeWakeWordData/GetWakeWordOpus: optional capture and Opus encoding.
- GetLastDetectedWakeWord: last detected wake word.

### AfeWakeWord (ESP32-S3)
- Initializes ESP-SR AFE with high-performance settings and preferred core/priority.
- Uses AFE SR interface to feed PCM frames and fetch detection results.
- Maintains a ring buffer of recent PCM chunks for later encoding.
- Encodes captured audio to Opus in a dedicated static task with PSRAM stack.
- Detects wake word and triggers the registered callback.

```mermaid
classDiagram
class WakeWord {
+Initialize(codec, models_list)
+Feed(data)
+OnWakeWordDetected(cb)
+Start()
+Stop()
+GetFeedSize()
+EncodeWakeWordData()
+GetWakeWordOpus(opus)
+GetLastDetectedWakeWord()
}
class AfeWakeWord {
-afe_iface_
-afe_data_
-wakenet_model_
-wake_words_
-event_group_
-wake_word_detected_callback_
-codec_
-last_detected_wake_word_
-input_buffer_
-wake_word_pcm_
-wake_word_opus_
-detection_task_stack_
+Initialize(...)
+Feed(...)
+OnWakeWordDetected(...)
+Start()
+Stop()
+GetFeedSize()
+EncodeWakeWordData()
+GetWakeWordOpus(...)
+GetLastDetectedWakeWord()
-AudioDetectionTask()
-StoreWakeWordData(...)
}
WakeWord <|-- AfeWakeWord
```

*Source: [wake_word.h](../../../../main/audio/wake_word.h), [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h)*
### EspWakeWord (Other Targets)
- Initializes ESP-IDF wake word interface from model list.
- Feeds PCM frames (downmixing to left channel if stereo).
- Detects wake word and stops further processing until re-enabled.

```mermaid
classDiagram
class EspWakeWord {
-wakenet_iface_
-wakenet_data_
-wakenet_model_
-codec_
-running_
-wake_word_detected_callback_
-last_detected_wake_word_
-input_buffer_
+Initialize(...)
+Feed(...)
+OnWakeWordDetected(...)
+Start()
+Stop()
+GetFeedSize()
+EncodeWakeWordData()
+GetWakeWordOpus(...)
+GetLastDetectedWakeWord()
}
WakeWord <|-- EspWakeWord
```

*Source: [wake_word.h](../../../../main/audio/wake_word.h), [esp_wake_word.h](../../../../main/audio/wake_words/esp_wake_word.h)*
### CustomWakeWord (Multinet-based)
- Loads multinet models filtered by language and duration.
- Supports configurable commands and detection threshold.
- Captures wake word audio and encodes to Opus similarly to AFE backend.
- Integrates with the asset index to discover model configuration.

```mermaid
classDiagram
class CustomWakeWord {
-multinet_
-multinet_model_data_
-models_
-mn_name_
-language_
-duration_
-threshold_
-commands_
-wake_word_detected_callback_
-codec_
-last_detected_wake_word_
-running_
-input_buffer_
-wake_word_pcm_
-wake_word_opus_
+Initialize(...)
+Feed(...)
+OnWakeWordDetected(...)
+Start()
+Stop()
+GetFeedSize()
+EncodeWakeWordData()
+GetWakeWordOpus(...)
+GetLastDetectedWakeWord()
-StoreWakeWordData(...)
-ParseWakenetModelConfig()
}
WakeWord <|-- CustomWakeWord
```

*Source: [wake_word.h](../../../../main/audio/wake_word.h), [custom_wake_word.h](../../../../main/audio/wake_words/custom_wake_word.h)*
### AudioService Integration
- Dynamically selects backend based on target and model availability.
- Initializes Opus encoder/decoder and resamplers.
- Runs audio input loop, feeds wake word and optional audio processor.
- Dispatches wake word detection via callback to the application.
- Manages power-aware input/output enabling/disabling.

```mermaid
sequenceDiagram
participant AS as "AudioService"
participant WW as "WakeWord Backend"
participant AC as "AudioCodec"
participant CB as "Callbacks"
AS->>AS : SetModelsList(models_list)
AS->>AS : Select backend (AFE/Multinet/ESP)
AS->>WW : Initialize(codec, models_list)
AS->>AC : Start()
loop Input Loop
AS->>AC : ReadAudioData()
AC-->>AS : PCM frame
AS->>WW : Feed(frame)
alt Detected
WW-->>AS : OnWakeWordDetected(word)
AS->>CB : on_wake_word_detected(word)
AS->>AS : EncodeWakeWord()
end
end
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc), [audio_service.cc](../../../../main/audio/audio_service.cc)*
## Dependency Analysis
- Platform selection:
  - ESP32-S3/P4: Prefer AFE-based wake word when available; otherwise Multinet.
  - Other targets: ESP wake word if available.
- Model filtering:
  - AFE: ESP-SR wake word models (prefix-based).
  - Multinet: ESP-MN models filtered by language/duration/threshold.
  - ESP: ESP-WN models via ESP-IDF interface.
- Hardware-specific optimizations:
  - AFE backend allocates static task stacks in PSRAM and sets preferred core/priority.
  - Opus encoder configured for low-latency, adaptive bitrate with DTX/VBR.

```mermaid
graph LR
T["Target: ESP32-S3/P4?"] --> |Yes| F1["Filter: ESP_MN or ESP_WN"]
T --> |No| F2["Filter: ESP_WN"]
F1 --> |ESP_MN| CM["CustomWakeWord"]
F1 --> |ESP_WN| AF["AfeWakeWord"]
F2 --> |ESP_WN| ES["EspWakeWord"]
```

*Source: [audio_service.cc](../../../../main/audio/audio_service.cc), [custom_wake_word.cc](../../../../main/audio/wake_words/custom_wake_word.cc), [afe_wake_word.cc](../../../../main/audio/wake_words/afe_wake_word.cc), [esp_wake_word.cc](../../../../main/audio/wake_words/esp_wake_word.cc)*
## Performance Considerations
- Memory and stack:
  - Static tasks for detection and encoding use PSRAM allocations to reduce DRAM pressure.
  - Preferred core and priority set for deterministic AFE processing.
- Encoding:
  - Opus encoder configured for 16 kHz, mono, variable bitrate, DTX, and 60 ms frames.
- Power management:
  - Audio input/output automatically disabled after inactivity timeouts to save power.
- Resampling:
  - Input resampler used when ADC sample rate differs from internal processing rate.

Recommendations:
- Keep wake word detection enabled only during active listening to minimize CPU usage.
- Tune detection threshold to balance sensitivity vs. false positives.
- Use Multinet duration to constrain recognition window for faster response.

## Troubleshooting Guide
Common issues and resolutions:
- No wake word backend selected:
  - Ensure models are present and filtered correctly for the target.
  - Verify model list passed to AudioService.
- Detection not triggering:
  - Confirm wake word is initialized and Start() called.
  - Check that Feed() receives frames sized according to GetFeedSize().
- False positives:
  - Increase detection threshold for Multinet.
  - Reduce duration to shorten recognition window.
  - Verify microphone placement and environment noise.
- Power-related issues:
  - Confirm power timer logic is active and codec input/output are disabled after idle periods.
- Encoding failures:
  - Ensure Opus encoder is configured and frame sizes match encoder expectations.

## Conclusion
The wake word system provides a flexible, platform-aware architecture supporting AFE-based detection on ESP32-S3, ESP wake word on other targets, and custom Multinet-based wake words. It integrates tightly with the audio pipeline, supports optional Opus encoding of captured audio, and includes power-aware operation and performance optimizations suitable for continuous listening modes.

## Appendices

### Configuration Examples and Options
- Target and board configuration:
  - ESP32-S3 board configuration indicates PSRAM availability and target type.
  - Emote configuration references assets used by the system.
- Custom wake word configuration:
  - Build-time configuration supports setting wake word, display text, and threshold.
  - Threshold is normalized to a 0.0–1.0 range for runtime use.

### SDK and Build Notes
- General defaults and partition tables.
- ESP32-S3-specific defaults including SPIRAM and board type.

## References
- [wake_word.h](../../../../main/audio/wake_word.h)
- [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h)
- [afe_wake_word.cc](../../../../main/audio/wake_words/afe_wake_word.cc)
- [esp_wake_word.h](../../../../main/audio/wake_words/esp_wake_word.h)
- [esp_wake_word.cc](../../../../main/audio/wake_words/esp_wake_word.cc)
- [custom_wake_word.h](../../../../main/audio/wake_words/custom_wake_word.h)
- [custom_wake_word.cc](../../../../main/audio/wake_words/custom_wake_word.cc)
- [audio_service.h](../../../../main/audio/audio_service.h)
- [audio_service.cc](../../../../main/audio/audio_service.cc)
- [sdkconfig.defaults](../../../../sdkconfig.defaults)
- [sdkconfig.defaults.esp32s3](../../../../sdkconfig.defaults.esp32s3)
- [config.json](../../../../main/boards/puppy/config.json)
- [UNRESOLVED: main/boards/lulu-esp32s3/emote_config.json — review]
- [build_default_assets.py](../../../../tools/build_default_assets.py)
