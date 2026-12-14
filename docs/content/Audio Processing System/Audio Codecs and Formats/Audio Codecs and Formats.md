# Audio Codecs and Formats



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
This document explains the audio codec implementations and format support in the project. It focuses on:
- Codec abstraction layer and hardware-specific implementations for ES8311, ES8374, ES8388, ES8389, and a specialized Box codec.
- The OGG demuxer for streaming audio, including Opus container parsing and metadata extraction.
- Initialization sequences, parameter validation, error handling, and format conversion processes.
- Practical configuration guidance for different audio quality scenarios and troubleshooting tips.

## Project Structure
The audio subsystem is organized around a base codec interface and multiple hardware-specific implementations. An OGG demuxer extracts Opus frames and sample rate metadata from OGG containers.

```mermaid
graph TB
subgraph "Audio Abstraction"
AC["AudioCodec<br/>Base class"]
end
subgraph "Hardware Codecs"
E11["Es8311AudioCodec"]
E74["Es8374AudioCodec"]
E88["Es8388AudioCodec"]
E89["Es8389AudioCodec"]
BOX["BoxAudioCodec"]
DUM["DummyAudioCodec"]
NOA["NoAudioCodec family"]
end
subgraph "Demuxer"
OGG["OggDemuxer"]
end
AC --> E11
AC --> E74
AC --> E88
AC --> E89
AC --> BOX
AC --> DUM
AC --> NOA
OGG --> AC
```

*Source: [audio_codec.h](../../../../main/audio/audio_codec.h), [es8311_audio_codec.h](../../../../main/audio/codecs/es8311_audio_codec.h), [es8374_audio_codec.h](../../../../main/audio/codecs/es8374_audio_codec.h), [es8388_audio_codec.h](../../../../main/audio/codecs/es8388_audio_codec.h), [es8389_audio_codec.h](../../../../main/audio/codecs/es8389_audio_codec.h), [box_audio_codec.h](../../../../main/audio/codecs/box_audio_codec.h), [dummy_audio_codec.h](../../../../main/audio/codecs/dummy_audio_codec.h), [no_audio_codec.h](../../../../main/audio/codecs/no_audio_codec.h), [ogg_demuxer.h](../../../../main/audio/demuxer/ogg_demuxer.h)*
## Core Components
- AudioCodec: Base interface defining I/O, enabling/disabling, and common state (sample rates, channels, gains, volumes). It delegates actual I2S/I2C operations to derived classes.
- Hardware codecs: Implementers for ES83xx series and a specialized Box codec, each initializing I2S channels and codec devices via esp_codec_dev APIs.
- OggDemuxer: Streaming demuxer for OGG/Opus that parses page headers, segment tables, and extracts OpusHead/OpusTags to deliver Opus packets with detected sample rate.

Key responsibilities:
- Volume/gain control and persistence.
- Duplex vs simplex operation and channel configuration.
- Device open/close lifecycle and mutex-protected access to codec devices.
- OGG page parsing and Opus metadata extraction.

## Architecture Overview
The system composes a codec abstraction with hardware-specific implementations and an OGG demuxer. The demuxer feeds Opus packets and sample rate metadata to the upper layers, which typically route them to encoding or playback pipelines.

```mermaid
sequenceDiagram
participant SRC as "OGG Stream Source"
participant DMX as "OggDemuxer"
participant CB as "OnDemuxerFinished Callback"
participant CODEC as "AudioCodec Impl"
SRC->>DMX : "Process(data, size)"
DMX->>DMX : "Parse Ogg page header"
DMX->>DMX : "Parse segment table"
DMX->>DMX : "Accumulate packet data"
DMX->>CB : "Invoke callback(Opus packet, sample_rate, len)"
CB->>CODEC : "Provide decoded Opus frame"
CODEC-->>CB : "Acknowledge consumption"
```

*Source: [ogg_demuxer.cc](../../../../main/audio/demuxer/ogg_demuxer.cc), [ogg_demuxer.h](../../../../main/audio/demuxer/ogg_demuxer.h)*
## Detailed Component Analysis

### AudioCodec Abstraction Layer
- Purpose: Unified interface for input/output, enabling/disabling, and state management.
- Notable behaviors:
  - Output volume persistence via Settings.
  - Input gain and output volume setters with logging.
  - Start routine reads persisted output volume and validates it.
  - Read/Write delegation to derived classes.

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
-Read(dest, samples)*
-Write(data, samples)*
}
```

*Source: [audio_codec.h](../../../../main/audio/audio_codec.h)*
### ES8311 Audio Codec
- Capabilities: Full-duplex I2S with ES8311 DAC/ADC via esp_codec_dev.
- Initialization:
  - Creates I2S channels in STD mode for both TX/RX.
  - Initializes codec control via I2C and GPIO interfaces.
  - Opens codec device with 16-bit, mono, configured sample rate.
- Features:
  - Output volume control via codec device.
  - Input gain control.
  - Optional PA pin control with inversion support.

```mermaid
classDiagram
class Es8311AudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
-Read(dest, samples)
-Write(data, samples)
-CreateDuplexChannels(...)
-UpdateDeviceState()
}
AudioCodec <|-- Es8311AudioCodec
```

*Source: [es8311_audio_codec.h](../../../../main/audio/codecs/es8311_audio_codec.h), [es8311_audio_codec.cc](../../../../main/audio/codecs/es8311_audio_codec.cc)*
### ES8374 Audio Codec
- Capabilities: Separate input/output codec devices with ES8374.
- Initialization:
  - Creates I2S channels in STD mode.
  - Builds separate esp_codec_dev handles for input and output.
- Features:
  - Per-direction open/close with sample info.
  - Output volume control and optional PA pin activation.

```mermaid
classDiagram
class Es8374AudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
-Read(dest, samples)
-Write(data, samples)
-CreateDuplexChannels(...)
}
AudioCodec <|-- Es8374AudioCodec
```

*Source: [es8374_audio_codec.h](../../../../main/audio/codecs/es8374_audio_codec.h), [es8374_audio_codec.cc](../../../../main/audio/codecs/es8374_audio_codec.cc)*
### ES8388 Audio Codec
- Capabilities: Full-duplex with optional echo-cancel reference input.
- Initialization:
  - Creates I2S channels in STD mode.
  - Uses ES8388 codec device with master mode and PA control.
- Features:
  - Reference input support toggles channel count/mask.
  - Sets analog headphone/spkr volumes to 0 dB by default.
  - Input gain or reference PGA programming depending on mode.

```mermaid
classDiagram
class Es8388AudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
-Read(dest, samples)
-Write(data, samples)
-CreateDuplexChannels(...)
}
AudioCodec <|-- Es8388AudioCodec
```

*Source: [es8388_audio_codec.h](../../../../main/audio/codecs/es8388_audio_codec.h), [es8388_audio_codec.cc](../../../../main/audio/codecs/es8388_audio_codec.cc)*
### ES8389 Audio Codec
- Capabilities: Full-duplex with ES8389.
- Initialization:
  - Creates I2S channels in STD mode.
  - Builds separate input/output codec devices.
- Features:
  - Output volume control and optional PA pin activation.
  - Input gain control during enable.

```mermaid
classDiagram
class Es8389AudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
-Read(dest, samples)
-Write(data, samples)
-CreateDuplexChannels(...)
}
AudioCodec <|-- Es8389AudioCodec
```

*Source: [es8389_audio_codec.h](../../../../main/audio/codecs/es8389_audio_codec.h), [es8389_audio_codec.cc](../../../../main/audio/codecs/es8389_audio_codec.cc)*
### Box Audio Codec (Specialized)
- Capabilities: Dual-codec setup with ES8311 for DAC and ES7210 for ADC via shared I2S/TDM.
- Initialization:
  - Creates TX channel in STD mode and RX channel in TDM mode.
  - Initializes separate codec devices for output/input.
- Features:
  - Output volume control via codec device.
  - Input gain per channel and optional reference channel mask.
  - Mutex-protected enable/disable to coordinate codec device access.

```mermaid
classDiagram
class BoxAudioCodec {
+SetOutputVolume(volume)
+EnableInput(enable)
+EnableOutput(enable)
-Read(dest, samples)
-Write(data, samples)
-CreateDuplexChannels(mclk,bclk,ws,dout,din)
}
AudioCodec <|-- BoxAudioCodec
```

*Source: [box_audio_codec.h](../../../../main/audio/codecs/box_audio_codec.h), [box_audio_codec.cc](../../../../main/audio/codecs/box_audio_codec.cc)*
### Dummy and No-Audio Codecs
- DummyAudioCodec: Minimal implementation returning zero samples for read/write; useful for testing or stubbing.
- NoAudioCodec family: Pure I2S implementations without external codecs:
  - NoAudioCodecDuplex: Full-duplex with 32-bit slots and mono mapping.
  - NoAudioCodecSimplex: Separate TX/RX channels for speaker and mic.
  - NoAudioCodecSimplexPdm: Speaker in STD mode, mic in PDM mode (platform-dependent).

```mermaid
classDiagram
class DummyAudioCodec {
-Read(dest, samples)
-Write(data, samples)
}
class NoAudioCodec {
-Write(data, samples)
-Read(dest, samples)
-EnableInput(enable)
-EnableOutput(enable)
}
class NoAudioCodecDuplex
class NoAudioCodecSimplex
class NoAudioCodecSimplexPdm
AudioCodec <|-- DummyAudioCodec
AudioCodec <|-- NoAudioCodec
NoAudioCodec <|-- NoAudioCodecDuplex
NoAudioCodec <|-- NoAudioCodecSimplex
NoAudioCodec <|-- NoAudioCodecSimplexPdm
```

*Source: [dummy_audio_codec.h](../../../../main/audio/codecs/dummy_audio_codec.h), [dummy_audio_codec.cc](../../../../main/audio/codecs/dummy_audio_codec.cc), [no_audio_codec.h](../../../../main/audio/codecs/no_audio_codec.h), [no_audio_codec.cc](../../../../main/audio/codecs/no_audio_codec.cc)*
### OggDemuxer: OGG/Opus Streaming Parser
- Purpose: Incrementally parse OGG pages, reconstruct Opus packets, and extract OpusHead sample rate.
- States:
  - FIND_PAGE: Locate "OggS" page signature.
  - PARSE_HEADER: Validate version and read segment count.
  - PARSE_SEGMENTS: Load segment table.
  - PARSE_DATA: Accumulate packet data across segments, detect "OpusHead"/"OpusTags".
- Outputs:
  - Emits finished packets via callback with detected sample rate.
  - Tracks continuation across pages and segments.

```mermaid
flowchart TD
Start(["Process(data,size)"]) --> FindPage["Find 'OggS'"]
FindPage --> Header["Parse Page Header"]
Header --> Seg["Parse Segment Table"]
Seg --> Data["Accumulate Packet Data"]
Data --> CheckHead{"OpusHead seen?"}
CheckHead --> |No| NextSeg["Next Segment"]
NextSeg --> Data
CheckHead --> |Yes| CheckTags{"OpusTags seen?"}
CheckTags --> |No| NextSeg
CheckTags --> |Yes| Emit["Invoke callback(Opus packet, sample_rate, len)"]
Emit --> Reset["Reset packet buffer"]
Reset --> FindPage
```

*Source: [ogg_demuxer.cc](../../../../main/audio/demuxer/ogg_demuxer.cc)*
## Dependency Analysis
- Codec implementations depend on:
  - ESP-IDF I2S driver for DMA channels and clock/slot configurations.
  - esp_codec_dev for codec control and device open/read/write.
  - I2C master for codec register programming.
- OggDemuxer depends on:
  - Fixed-size buffers to avoid dynamic allocation.
  - Callback mechanism to deliver parsed packets upstream.

```mermaid
graph LR
I2S["ESP-IDF I2S Driver"] --> CODECDEV["esp_codec_dev"]
I2C["I2C Master"] --> CODECDEV
CODECDEV --> HW["ES83xx/Codec Devices"]
HW --> IMPL["Hardware Codec Classes"]
OGG["OggDemuxer"] --> IMPL
```

*Source: [es8311_audio_codec.cc](../../../../main/audio/codecs/es8311_audio_codec.cc), [es8374_audio_codec.cc](../../../../main/audio/codecs/es8374_audio_codec.cc), [es8388_audio_codec.cc](../../../../main/audio/codecs/es8388_audio_codec.cc), [es8389_audio_codec.cc](../../../../main/audio/codecs/es8389_audio_codec.cc), [box_audio_codec.cc](../../../../main/audio/codecs/box_audio_codec.cc), [ogg_demuxer.cc](../../../../main/audio/demuxer/ogg_demuxer.cc)*
## Performance Considerations
- I2S DMA descriptors and frame sizes are tuned for low-latency capture/playback.
- Codec device open/close operations are guarded by mutex to prevent concurrent access.
- OggDemuxer uses fixed-size buffers to minimize heap usage and GC pressure during streaming.
- Volume scaling in NoAudioCodec uses integer arithmetic with saturation to avoid overflow.


## Troubleshooting Guide
Common issues and strategies:
- Codec initialization failures:
  - Verify I2C address and bus handle passed to codec constructors.
  - Ensure MCLK/BCLK/WS/DIN/DOUT wiring matches I2S configuration.
  - Confirm sample rates match between I2S and codec device open calls.
- No sound or distorted audio:
  - Check output volume and input gain settings; ensure EnableOutput/EnableInput invoked.
  - For ES8388 with reference input, confirm channel mask includes reference channel.
- OGG/Opus playback problems:
  - Ensure the stream contains "OpusHead" and "OpusTags"; demuxer ignores pages without them.
  - Validate that the callback receives non-zero-length packets and correct sample rate.
- PDM microphone support:
  - PDM RX requires platform support; absence logs an error and disables PDM path.

## Conclusion
The audio subsystem provides a robust abstraction over multiple hardware codecs and a lightweight OGG demuxer for Opus streams. The implementations emphasize deterministic I2S configuration, safe codec device lifecycle management, and efficient streaming demuxing. By following the initialization and configuration patterns documented here, developers can integrate reliable audio capture and playback across diverse hardware platforms.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Codec Initialization Sequences (Overview)
- ES83xx families:
  - Create I2S channels in STD mode.
  - Initialize codec control via I2C and GPIO.
  - Open codec device with appropriate sample info and set volume/gain.
- ES8388 with reference input:
  - Configure channel mask to include reference channel when enabled.
- Box codec:
  - Initialize TX in STD mode and RX in TDM mode; create separate input/output codec devices.

### Parameter Validation and Error Handling
- AudioCodec:
  - Validates and persists output volume; logs warnings for extreme values.
- OggDemuxer:
  - Robust page header validation; resets state on errors.
  - Logs warnings for incomplete data bodies and packet buffer overflow conditions.

### Format Conversion and Bitstream Handling
- NoAudioCodec family:
  - Converts 16-bit PCM to 32-bit for I2S write with volume scaling.
  - Reads 32-bit I2S data and shifts to 16-bit PCM with clamping.
- OggDemuxer:
  - Extracts Opus packets from OGG pages; delivers raw Opus frames with detected sample rate.

### Cloud Services Compatibility Notes
- Opus packets delivered by OggDemuxer are suitable for streaming to cloud speech services expecting Opus frames.
- Ensure the selected sample rate matches the service requirements; the demuxer reports the sample rate parsed from OpusHead.

## References
- [audio_codec.h](../../../../main/audio/audio_codec.h)
- [audio_codec.cc](../../../../main/audio/audio_codec.cc)
- [ogg_demuxer.h](../../../../main/audio/demuxer/ogg_demuxer.h)
- [ogg_demuxer.cc](../../../../main/audio/demuxer/ogg_demuxer.cc)
- [es8311_audio_codec.h](../../../../main/audio/codecs/es8311_audio_codec.h)
- [es8311_audio_codec.cc](../../../../main/audio/codecs/es8311_audio_codec.cc)
- [es8374_audio_codec.h](../../../../main/audio/codecs/es8374_audio_codec.h)
- [es8374_audio_codec.cc](../../../../main/audio/codecs/es8374_audio_codec.cc)
- [es8388_audio_codec.h](../../../../main/audio/codecs/es8388_audio_codec.h)
- [es8388_audio_codec.cc](../../../../main/audio/codecs/es8388_audio_codec.cc)
- [es8389_audio_codec.h](../../../../main/audio/codecs/es8389_audio_codec.h)
- [es8389_audio_codec.cc](../../../../main/audio/codecs/es8389_audio_codec.cc)
- [box_audio_codec.h](../../../../main/audio/codecs/box_audio_codec.h)
- [box_audio_codec.cc](../../../../main/audio/codecs/box_audio_codec.cc)
- [dummy_audio_codec.h](../../../../main/audio/codecs/dummy_audio_codec.h)
- [dummy_audio_codec.cc](../../../../main/audio/codecs/dummy_audio_codec.cc)
- [no_audio_codec.h](../../../../main/audio/codecs/no_audio_codec.h)
- [no_audio_codec.cc](../../../../main/audio/codecs/no_audio_codec.cc)
