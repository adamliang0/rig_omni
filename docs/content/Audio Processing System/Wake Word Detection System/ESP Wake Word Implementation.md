# ESP Wake Word Implementation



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
This document explains the ESP wake word detection implementation for non-ESP32-S3 platforms. It covers the architecture, software-based detection algorithms, and the model processing pipeline. It documents initialization sequences, model loading from SPIFFS, detection parameter configuration, the wake word callback mechanism, integration with ESP-SR models, and performance optimization techniques. Platform-specific considerations, memory management, and CPU utilization strategies are included, along with configuration examples and troubleshooting guidance.

## Project Structure
The wake word subsystem is implemented as a set of interchangeable wake word backends that share a common interface. The primary components are:
- Base interface: WakeWord
- Backends:
  - EspWakeWord: Software-based wake word detection using ESP-SR wake net models
  - CustomWakeWord: Multinet-based custom wake word detection with configurable commands and thresholds
  - AfeWakeWord: Hardware-accelerated wake word detection via AFE SR pipeline
- Supporting infrastructure:
  - AudioCodec: Audio input/output abstraction
  - AudioService: Orchestrates audio pipeline, wake word detection, and encoding
  - Assets: SPIFFS-backed model and resource loader
  - Application: Top-level orchestrator that wires wake word detection into the system

```mermaid
graph TB
subgraph "Wake Word Backends"
WW_Iface["WakeWord (Interface)"]
EspWW["EspWakeWord"]
CustomWW["CustomWakeWord"]
AfeWW["AfeWakeWord"]
end
subgraph "Audio Pipeline"
Codec["AudioCodec"]
Service["AudioService"]
App["Application"]
end
subgraph "Model Storage"
SPIFFS["SPIFFS Partition<br/>\"model\""]
Assets["Assets Manager"]
ModelPath["model_path.h"]
end
WW_Iface --> EspWW
WW_Iface --> CustomWW
WW_Iface --> AfeWW
EspWW --> Codec
CustomWW --> Codec
AfeWW --> Codec
Service --> WW_Iface
App --> Service
Assets --> SPIFFS
Assets --> ModelPath
EspWW --> Assets
CustomWW --> Assets
AfeWW --> Assets
```

*Source: [wake_word.h](../../../../main/audio/wake_word.h), [esp_wake_word.h](../../../../main/audio/wake_words/esp_wake_word.h), [custom_wake_word.h](../../../../main/audio/wake_words/custom_wake_word.h), [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h), [audio_codec.h](../../../../main/audio/audio_codec.h), [audio_service.h](../../../../main/audio/audio_service.h), [assets.h](../../../../main/assets.h), [UNRESOLVED: managed_components/espressif__esp-sr/src/include/model_path.h — review]*
## Core Components
- WakeWord interface defines the contract for all wake word backends, including initialization, feeding audio chunks, starting/stopping detection, and retrieving encoded wake word data.
- EspWakeWord implements software-based wake word detection using ESP-SR wake net models. It loads a model list from SPIFFS, creates a wake net instance, and performs detection in chunks.
- CustomWakeWord implements multinet-based custom wake word detection with configurable commands, language, duration, and threshold. It stores wake word audio for later encoding and supports asynchronous Opus encoding.
- AfeWakeWord integrates with the AFE SR pipeline for hardware-accelerated wake word detection, feeding frames into the AFE and fetching results in a dedicated task.
- AudioCodec abstracts I2S input/output and exposes sample rate, channels, and gain controls used by all backends.
- AudioService coordinates wake word detection, audio capture, and encoding, and exposes callbacks for wake word detection events.
- Assets manages SPIFFS partition mapping and provides model/resource access used by the wake word backends.

## Architecture Overview
The wake word detection pipeline is initialized by AudioService, which selects a backend (EspWakeWord, CustomWakeWord, or AfeWakeWord) based on configuration. The selected backend initializes ESP-SR models from the SPIFFS “model” partition via the Assets manager and model_path.h. Detection proceeds in fixed-size audio chunks supplied by AudioCodec. Upon detection, the backend invokes a callback registered with AudioService, which propagates the event to Application.

```mermaid
sequenceDiagram
participant App as "Application"
participant AS as "AudioService"
participant WW as "WakeWord Backend"
participant AC as "AudioCodec"
participant SPFS as "SPIFFS \"model\" Partition"
participant AM as "Assets Manager"
App->>AS : Initialize(codec)
AS->>WW : Initialize(codec, models_list?)
WW->>AM : Load model list from SPIFFS
AM-->>WW : srmodel_list_t*
WW->>WW : Create wake net/multinet instance
AS->>AC : Start I2S capture
loop Audio capture loop
AC-->>AS : PCM chunks
AS->>WW : Feed(pcm_chunk)
WW->>WW : Detect (chunk)
alt Detected
WW-->>AS : OnWakeWordDetected(wake_word)
AS-->>App : Callback (wake word)
end
end
```

*Source: [audio_service.h](../../../../main/audio/audio_service.h), [esp_wake_word.cc](../../../../main/audio/wake_words/esp_wake_word.cc), [custom_wake_word.cc](../../../../main/audio/wake_words/custom_wake_word.cc), [afe_wake_word.cc](../../../../main/audio/wake_words/afe_wake_word.cc), [assets.cc](../../../../main/assets.cc)*
## Detailed Component Analysis

### EspWakeWord: Software-Based Wake Word Detection
EspWakeWord uses ESP-SR wake net models to perform software-based detection. It initializes a model list from the “model” SPIFFS partition, selects the first available wake net model, and creates a wake net instance with a detection mode. It feeds PCM data into the detector in chunks sized according to the model’s requirements and triggers a callback upon detection.

Key behaviors:
- Initialization: Loads srmodel_list_t from SPIFFS, selects the first model, retrieves interface handle, and creates a wake net instance with a detection mode.
- Feed: Buffers input PCM (downmixes to mono if stereo), detects in chunks, clears buffers on detection, and invokes the callback.
- Callback: Propagates the detected wake word string to the registered callback.

```mermaid
classDiagram
class WakeWord {
+Initialize(codec, models_list) bool
+Feed(data) void
+OnWakeWordDetected(callback) void
+Start() void
+Stop() void
+GetFeedSize() size_t
+EncodeWakeWordData() void
+GetWakeWordOpus(opus) bool
+GetLastDetectedWakeWord() string
}
class EspWakeWord {
-wakenet_iface_
-wakenet_data_
-wakenet_model_
-codec_
-running_
-wake_word_detected_callback_
-last_detected_wake_word_
-input_buffer_
-input_buffer_mutex_
+Initialize(codec, models_list) bool
+Feed(data) void
+OnWakeWordDetected(callback) void
+Start() void
+Stop() void
+GetFeedSize() size_t
+EncodeWakeWordData() void
+GetWakeWordOpus(opus) bool
+GetLastDetectedWakeWord() string
}
WakeWord <|.. EspWakeWord
```

*Source: [wake_word.h](../../../../main/audio/wake_word.h), [esp_wake_word.h](../../../../main/audio/wake_words/esp_wake_word.h)*
### CustomWakeWord: Multinet-Based Custom Commands
CustomWakeWord implements multinet-based detection with configurable commands and thresholds. It parses an index.json from SPIFFS to configure language, duration, threshold, and command definitions. It stores recent PCM chunks for later encoding and provides asynchronous Opus encoding via a dedicated task.

Key behaviors:
- Initialization: Loads srmodel_list_t from SPIFFS, filters for multinet models, applies language fallback, sets detection threshold, and registers speech commands.
- Feed: Buffers PCM, detects in chunks, cleans detection state on timeout, and triggers callback for matched commands marked as “wake”.
- Encoding: Asynchronously encodes stored PCM chunks to Opus packets and signals completion.

```mermaid
sequenceDiagram
participant AS as "AudioService"
participant CW as "CustomWakeWord"
participant AC as "AudioCodec"
participant AM as "Assets"
participant Enc as "Opus Encoder Task"
AS->>CW : Initialize(codec, models_list?)
CW->>AM : Parse index.json and load commands
CW->>CW : Create multinet instance and set threshold
loop Audio capture loop
AC-->>AS : PCM chunks
AS->>CW : Feed(pcm_chunk)
CW->>CW : StoreWakeWordData(pcm_chunk)
CW->>CW : detect()
alt Detected "wake"
CW-->>AS : OnWakeWordDetected(last_detected_wake_word_)
end
end
AS->>CW : EncodeWakeWordData()
CW->>Enc : Start encoding task
Enc-->>CW : Packets ready
AS->>CW : GetWakeWordOpus(opus)
CW-->>AS : Next packet
```

*Source: [custom_wake_word.cc](../../../../main/audio/wake_words/custom_wake_word.cc), [custom_wake_word.cc](../../../../main/audio/wake_words/custom_wake_word.cc), [custom_wake_word.cc](../../../../main/audio/wake_words/custom_wake_word.cc), [assets.cc](../../../../main/assets.cc)*
### AfeWakeWord: Hardware-Accelerated Detection
AfeWakeWord integrates with the AFE SR pipeline for hardware-accelerated wake word detection. It configures AFE with preferred core/priority and allocates PSRAM-backed task stacks. A dedicated detection task continuously fetches results from the AFE and triggers the wake word callback upon detection.

Key behaviors:
- Initialization: Initializes srmodel_list_t, discovers wake net models, builds AFE configuration with AFE_TYPE_SR and AFE_MODE_HIGH_PERF, allocates static task stack in PSRAM, and starts the detection task.
- Feed: Buffers PCM and feeds it to AFE in sizes determined by the AFE interface.
- Detection: Runs a loop waiting for detection events, stores PCM for encoding, and triggers the callback.

```mermaid
flowchart TD
Init(["Initialize"]) --> LoadModels["Load srmodel_list_t from SPIFFS"]
LoadModels --> BuildAFE["Build AFE config (high perf, PSRAM stack)"]
BuildAFE --> CreateAFE["Create AFE instance"]
CreateAFE --> StartTask["Start detection task"]
StartTask --> Loop["Event loop: Wait for running flag"]
Loop --> Fetch["Fetch result from AFE"]
Fetch --> Store["Store PCM for encoding"]
Store --> Check{"Wakenet detected?"}
Check --> |Yes| Stop["Stop detection"]
Stop --> Callback["Invoke wake word callback"]
Check --> |No| Loop
```

*Source: [afe_wake_word.cc](../../../../main/audio/wake_words/afe_wake_word.cc), [afe_wake_word.cc](../../../../main/audio/wake_words/afe_wake_word.cc)*
### Model Loading from SPIFFS and Configuration
Model loading is performed via the Assets manager, which maps the SPIFFS partition and reads model metadata and resources. The model_path.h header provides the model namespace used by ESP-SR APIs. The build script reads sdkconfig to determine which wake word backend to enable and extracts custom wake word configuration.

Key behaviors:
- Assets mapping: Validates partition, maps SPIFFS region, and exposes indexed assets including index.json and model binaries.
- Model selection: esp_srmodel_init("model") loads models from the “model” partition. The wake word backends select appropriate models (wake net or multinet) and configure detection parameters.
- Build-time configuration: The build script reads sdkconfig to enable a specific backend and extract custom wake word parameters (name, display text, threshold).

```mermaid
sequenceDiagram
participant Build as "Build Script"
participant SDK as "sdkconfig"
participant AS as "Assets Manager"
participant SPIFFS as "SPIFFS Partition"
participant WW as "WakeWord Backend"
Build->>SDK : Read wake word config
SDK-->>Build : Use_* flags, custom params
WW->>AS : GetAssetData(index.json)
AS->>SPIFFS : Map partition and read index.json
SPIFFS-->>AS : JSON bytes
AS-->>WW : Parsed model list and assets
```

*Source: [assets.cc](../../../../main/assets.cc), [build_default_assets.py](../../../../tools/build_default_assets.py)*
## Dependency Analysis
The wake word backends depend on ESP-SR interfaces and the AudioCodec for audio acquisition. They share the WakeWord interface, enabling runtime selection. AudioService composes the backends and provides callbacks to Application. Assets supplies model lists and resources from SPIFFS.

```mermaid
graph LR
WW_Iface["WakeWord Interface"] --> EspWW["EspWakeWord"]
WW_Iface --> CustomWW["CustomWakeWord"]
WW_Iface --> AfeWW["AfeWakeWord"]
EspWW --> Codec["AudioCodec"]
CustomWW --> Codec
AfeWW --> Codec
EspWW --> Assets["Assets Manager"]
CustomWW --> Assets
AfeWW --> Assets
Service["AudioService"] --> WW_Iface
App["Application"] --> Service
```

*Source: [wake_word.h](../../../../main/audio/wake_word.h), [esp_wake_word.h](../../../../main/audio/wake_words/esp_wake_word.h), [custom_wake_word.h](../../../../main/audio/wake_words/custom_wake_word.h), [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h), [audio_codec.h](../../../../main/audio/audio_codec.h), [audio_service.h](../../../../main/audio/audio_service.h), [assets.h](../../../../main/assets.h)*
## Performance Considerations
- Chunk sizing: Backends rely on model-provided chunk sizes to balance latency and accuracy. EspWakeWord and CustomWakeWord compute chunk sizes from the model interface; AfeWakeWord uses AFE-provided feed/fetch sizes.
- Memory allocation: AfeWakeWord and CustomWakeWord allocate static task stacks in PSRAM to reduce DRAM pressure and improve real-time performance.
- Threading: AfeWakeWord runs detection in a dedicated task; CustomWakeWord runs encoding in a separate task to avoid blocking the audio pipeline.
- CPU utilization: AFE-based detection offloads work to hardware accelerators. Software-based detection should be tuned to the detection threshold and chunk size to minimize false positives and missed detections.
- Power and idle: AudioService tracks power-related timers and can gate audio tasks to save power when idle.


## Troubleshooting Guide
Common issues and resolutions:
- No model found or initialization failure:
  - Verify the “model” SPIFFS partition is present and contains valid model assets.
  - Confirm model_path.h and Assets mapping are functional.
- Detection not triggering:
  - Check detection chunk size and sample rate match the model requirements.
  - Adjust detection threshold for CustomWakeWord or ensure proper wake word configuration.
- Audio quality or artifacts:
  - Validate AudioCodec settings (sample rate, channels, gain).
  - Ensure I2S DMA descriptors and frame sizes are configured appropriately.
- Memory errors or PSRAM allocation failures:
  - Confirm PSRAM is enabled and sufficient capacity exists for static task stacks.
  - Review partition layout and ensure the “model” partition size accommodates models.

## Conclusion
The ESP wake word implementation provides three complementary detection strategies: software-based EspWakeWord, multinet-based CustomWakeWord, and hardware-accelerated AfeWakeWord. All backends integrate with ESP-SR models loaded from SPIFFS via Assets and model_path.h, and they expose a unified WakeWord interface for seamless selection and operation. Proper configuration of detection parameters, memory allocation, and threading ensures robust performance across non-ESP32-S3 platforms.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Examples
- Enabling a backend via sdkconfig:
  - Use the build script to read sdkconfig and enable a specific backend (EspWakeWord, CustomWakeWord, or AfeWakeWord).
- Custom wake word configuration:
  - Define wake word name, display text, and threshold in sdkconfig; the build script converts threshold to a decimal value for runtime use.
- SPIFFS partition layout:
  - Ensure the “model” partition exists and is large enough to hold the selected models and assets.

## References
- [esp_wake_word.h](../../../../main/audio/wake_words/esp_wake_word.h)
- [esp_wake_word.cc](../../../../main/audio/wake_words/esp_wake_word.cc)
- [custom_wake_word.h](../../../../main/audio/wake_words/custom_wake_word.h)
- [custom_wake_word.cc](../../../../main/audio/wake_words/custom_wake_word.cc)
- [afe_wake_word.h](../../../../main/audio/wake_words/afe_wake_word.h)
- [afe_wake_word.cc](../../../../main/audio/wake_words/afe_wake_word.cc)
- [wake_word.h](../../../../main/audio/wake_word.h)
- [audio_codec.h](../../../../main/audio/audio_codec.h)
- [audio_service.h](../../../../main/audio/audio_service.h)
- [assets.h](../../../../main/assets.h)
- [assets.cc](../../../../main/assets.cc)
- [application.h](../../../../main/application.h)
- [build_default_assets.py](../../../../tools/build_default_assets.py)
- [UNRESOLVED: managed_components/espressif__esp-sr/src/include/model_path.h — review]
- [UNRESOLVED: partitions/v1/4m_esp-hi.csv — review]
