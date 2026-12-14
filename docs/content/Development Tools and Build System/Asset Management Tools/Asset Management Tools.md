# Asset Management Tools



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
This document explains the asset management tools used to prepare, package, and deploy SPIFFS-based assets for embedded devices. It covers the asset generation pipeline from raw resources to optimized binary formats, the SPIFFS asset packing algorithm, file metadata handling, and memory-mapped access patterns. It also documents the model packaging system for speech recognition models (wakenet and multinet), practical examples for extending the system, and OTA-driven asset updates with versioning and rollback considerations.

## Project Structure
The asset management system spans two primary areas:
- Scripts that build and package assets for deployment
- Embedded runtime code that loads and validates assets from the SPIFFS partition

```mermaid
graph TB
subgraph "Build Scripts"
A["scripts/spiffs_assets/README.md"]
B["scripts/spiffs_assets/build.py"]
C["scripts/spiffs_assets/build_all.py"]
D["scripts/spiffs_assets/pack_model.py"]
E["scripts/spiffs_assets/spiffs_assets_gen.py"]
F["scripts/build_default_assets.py"]
G["scripts/gen_lang.py"]
end
subgraph "Embedded Runtime"
H["main/assets.h"]
I["main/assets.cc"]
J["main/boards/lulu-esp32s3/emote.json"]
K["main/boards/lulu-esp32s3/240_240/layout.json"]
L["main/boards/lulu-esp32s3/config.json"]
end
subgraph "Partitions"
M["partitions/v2/README.md"]
N["partitions/v2/16m.csv"]
end
A --> B
B --> E
C --> B
D --> B
F --> E
G --> H
H --> I
I --> J
I --> K
M --> N
```

*Source: [UNRESOLVED: scripts/spiffs_assets/README.md — review], [build.py](../../../../tools/spiffs_assets/build.py), [build_all.py](../../../../tools/spiffs_assets/build_all.py), [pack_model.py](../../../../tools/spiffs_assets/pack_model.py), [spiffs_assets_gen.py](../../../../tools/spiffs_assets/spiffs_assets_gen.py), [build_default_assets.py](../../../../tools/build_default_assets.py), [gen_lang.py](../../../../tools/gen_lang.py), [assets.h](../../../../main/assets.h), [assets.cc](../../../../main/assets.cc), [UNRESOLVED: partitions/v2/README.md — review], [16m.csv](../../../../partitions/16m.csv)*
## Core Components
- Asset builder scripts orchestrate resource ingestion, model packaging, and final SPIFFS binary generation.
- The embedded runtime initializes the assets partition, validates integrity, and exposes assets via memory-mapped access.
- Partition tables define the assets partition and its size per device configuration.

Key responsibilities:
- Build scripts: collect wakenet/multinet models, fonts, emoji sets, and board-specific assets; generate index.json and config.json; produce assets.bin.
- Runtime: mmap the assets partition, verify checksum, populate asset registry, and serve assets to UI and audio subsystems.
- Partitions: define assets partition placement and sizing for different flash capacities.

## Architecture Overview
The asset pipeline transforms raw resources into a memory-mapped SPIFFS image consumed by the embedded application.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Build as "build.py"
participant Pack as "pack_model.py"
participant Gen as "spiffs_assets_gen.py"
participant FS as "SPIFFS Partition"
participant App as "Embedded Runtime"
Dev->>Build : Invoke with model/font/emoji/board params
Build->>Pack : Package SR models (wakenet/multinet)
Pack-->>Build : srmodels.bin
Build->>Gen : Generate config.json and assets.bin
Gen-->>FS : Write assets.bin to assets partition
App->>FS : Initialize partition and mmap
App->>App : Verify checksum and build asset registry
App-->>Dev : Serve assets (fonts, emojis, models)
```

*Source: [build.py](../../../../tools/spiffs_assets/build.py), [pack_model.py](../../../../tools/spiffs_assets/pack_model.py), [spiffs_assets_gen.py](../../../../tools/spiffs_assets/spiffs_assets_gen.py), [assets.cc](../../../../main/assets.cc)*
## Detailed Component Analysis

### Asset Builder Pipeline
The builder orchestrates:
- Model packaging for SR models (wakenet/multinet) into a single binary
- Collection of fonts and emoji sets
- Board-specific assets (emojis, icons, layout)
- Index and configuration generation
- Final SPIFFS binary packaging

```mermaid
flowchart TD
Start(["Start build"]) --> CheckInputs["Validate inputs<br/>--wakenet_model/--text_font/--emoji_collection/--target_board"]
CheckInputs --> ProcessModels["Process SR models<br/>copy + pack_model.py"]
ProcessModels --> ProcessFonts["Process text font<br/>copy to assets"]
ProcessFonts --> ProcessEmojis["Process emoji collection<br/>scan PNG/GIF"]
ProcessEmojis --> ProcessBoard["Process board assets<br/>load emote.json + layout.json"]
ProcessBoard --> GenIndex["Generate index.json<br/>version + refs"]
GenIndex --> GenConfig["Generate config.json<br/>paths + formats"]
GenConfig --> PackSPIFFS["spiffs_assets_gen.py<br/>copy + pack + header"]
PackSPIFFS --> End(["assets.bin ready"])
```

*Source: [build.py](../../../../tools/spiffs_assets/build.py), [pack_model.py](../../../../tools/spiffs_assets/pack_model.py), [spiffs_assets_gen.py](../../../../tools/spiffs_assets/spiffs_assets_gen.py)*
### SPIFFS Asset Packing Algorithm
The packing algorithm merges files into a single binary with a header, a fixed-size asset table, and concatenated data. It computes a checksum over the assembled payload and writes metadata for memory-mapped access.

```mermaid
flowchart TD
Init(["Init merged_data + file_info_list"]) --> Scan["Scan target_path<br/>skip config.json"]
Scan --> ReadFile["Read file bytes"]
ReadFile --> Prefix["Write 0x5A5A prefix"]
Prefix --> AppendData["Append file data to merged_data"]
AppendData --> NextFile{"More files?"}
NextFile --> |Yes| Scan
NextFile --> |No| BuildTable["Build mmap table<br/>fixed-width names + sizes + offsets"]
BuildTable --> Compute["Compute checksum over table+data"]
Compute --> Header["Write header:<br/>files_count + checksum + length"]
Header --> Output["Write assets.bin<br/>and generate mmap header"]
```

*Source: [spiffs_assets_gen.py](../../../../tools/spiffs_assets/spiffs_assets_gen.py)*
### Memory-Mapped Access Pattern
The embedded runtime maps the assets partition and validates integrity before exposing assets by name.

```mermaid
sequenceDiagram
participant App as "Assets Runtime"
participant Part as "Partition"
participant MMap as "Memory Map"
participant Reg as "Asset Registry"
App->>Part : Find partition by label
Part-->>App : Partition descriptor
App->>MMap : esp_partition_mmap()
MMap-->>App : mmap_root_
App->>App : Read header (count, checksum, length)
App->>App : Validate length vs partition size
App->>App : Compute checksum over table+data
App->>Reg : Populate registry (name->(size, offset))
App-->>Caller : GetAssetData(name) returns ptr,size
```

*Source: [assets.cc](../../../../main/assets.cc)*
### Model Packaging System (Wakenet/Multinet)
The model packaging system aggregates multiple model files into a single binary with structured metadata for indexing and loading.

```mermaid
flowchart TD
Walk["Walk model directories"] --> Group["Group files by model name"]
Group --> BuildHeader["Compute header length:<br/>model count + file counts + names + offsets"]
BuildHeader --> PackMeta["Pack model_info_t:<br/>model_name[32], file_count,<br/>file_name[32], start, len"]
PackMeta --> Concat["Concatenate all model data"]
Concat --> WriteBin["Write srmodels.bin"]
```

*Source: [pack_model.py](../../../../tools/spiffs_assets/pack_model.py)*
### Board-Specific Asset Processing
Board configurations drive which assets are included and how they are presented (emojis, icons, layout).

- Emoji definitions are read from emote.json and copied into assets with optional properties (loop, fps).
- Layout definitions from layout.json are included for UI composition.
- Icons and special assets are collected from the board’s resource directory.

### Language Resource Generation
Language assets are merged with fallbacks and compiled into headers for fast access.

```mermaid
flowchart TD
LoadBase["Load en-US base language.json"] --> LoadUser["Load user language.json"]
LoadUser --> MergeStrings["Merge strings (user overrides base)"]
MergeStrings --> CollectSounds["Collect sound files (user + common)"]
CollectSounds --> Generate["Generate lang_config.h<br/>with strings and sound views"]
```

*Source: [gen_lang.py](../../../../tools/gen_lang.py)*
### OTA Asset Updates and Rollback
The runtime supports downloading new assets over HTTP, erasing sectors as needed, writing new content, and reinitializing the partition.

```mermaid
sequenceDiagram
participant App as "Application"
participant Net as "Network"
participant Part as "Assets Partition"
participant MMap as "Memory Map"
App->>MMap : Unapply current mapping
App->>Net : HTTP GET assets.bin
Net-->>App : Streamed bytes
App->>Part : Erase sectors as needed
App->>Part : Write bytes to partition
App->>MMap : Reinitialize mmap
MMap-->>App : Validated registry
App-->>Caller : Assets ready
```

*Source: [assets.cc](../../../../main/assets.cc)*
## Dependency Analysis
The asset system integrates build-time scripts with runtime components and partition definitions.

```mermaid
graph LR
BuildPy["build.py"] --> PackModel["pack_model.py"]
BuildPy --> SPIFFS["spiffs_assets_gen.py"]
BuildAll["build_all.py"] --> BuildPy
DefaultAssets["build_default_assets.py"] --> SPIFFS
GenLang["gen_lang.py"] --> AssetsH["assets.h"]
AssetsH --> AssetsCC["assets.cc"]
PartV2["partitions/v2/README.md"] --> PartCSV["partitions/v2/16m.csv"]
AssetsCC --> PartV2
```

*Source: [build.py](../../../../tools/spiffs_assets/build.py), [pack_model.py](../../../../tools/spiffs_assets/pack_model.py), [spiffs_assets_gen.py](../../../../tools/spiffs_assets/spiffs_assets_gen.py), [build_all.py](../../../../tools/spiffs_assets/build_all.py), [build_default_assets.py](../../../../tools/build_default_assets.py), [gen_lang.py](../../../../tools/gen_lang.py), [assets.h](../../../../main/assets.h), [assets.cc](../../../../main/assets.cc), [UNRESOLVED: partitions/v2/README.md — review], [16m.csv](../../../../partitions/16m.csv)*
## Performance Considerations
- SPIFFS packing: The packing algorithm writes a fixed-width asset table followed by concatenated data, enabling O(1) random access by name after initial parsing.
- Memory mapping: The runtime validates the entire payload with a checksum and constructs a name-to-offset map, minimizing repeated IO.
- Image optimization: The SPIFFS generator supports splitting images and converting to compressed formats (e.g., QOI/SIMG) to reduce storage footprint.
- OTA streaming: Downloads are streamed with sector-wise erase/write to minimize RAM usage and improve resilience.


## Troubleshooting Guide
Common issues and resolutions:
- assets.bin larger than partition: The packing tool checks partition size and exits with an error if exceeded. Increase assets partition size or reduce asset content.
- Asset checksum mismatch: The runtime recalculates the checksum and compares against stored value; mismatches indicate corruption or partial writes.
- Missing assets: Ensure index.json references are correct and assets are present in the built assets directory before packaging.
- OTA failures: Verify network connectivity, partition availability, and sufficient free sectors prior to writing.

## Conclusion
The asset management system provides a robust pipeline for building, validating, and deploying embedded assets. It leverages SPIFFS packaging, memory-mapped access, and OTA updates to deliver flexible, scalable asset delivery for speech recognition models and UI resources.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Adding a new asset type
  - Extend the builder to include new directories or files in the assets directory and update index.json accordingly.
  - Ensure the runtime can locate and parse the new asset type (e.g., register handlers for new keys in index.json).
  - Reference: [build.py](../../../../tools/spiffs_assets/build.py), [assets.cc](../../../../main/assets.cc)

- Configuring asset priorities
  - Adjust the order of processing in the builder to influence inclusion and naming precedence.
  - Reference: [build.py](../../../../tools/spiffs_assets/build.py)

- Optimizing storage utilization
  - Enable image compression and splitting where supported by the SPIFFS generator.
  - Reference: [spiffs_assets_gen.py](../../../../tools/spiffs_assets/spiffs_assets_gen.py)

- Asset versioning and OTA updates
  - Use index.json versioning and runtime checks to manage compatibility.
  - Download and apply assets via HTTP with sector-wise erase and write.
  - Reference: [assets.cc](../../../../main/assets.cc), [assets.cc](../../../../main/assets.cc)

- Partition sizing for assets
  - Choose appropriate partition tables for target flash sizes and device families.
  - Reference: [UNRESOLVED: partitions/v2/README.md — review], [16m.csv](../../../../partitions/16m.csv)

## References
- [UNRESOLVED: scripts/spiffs_assets/README.md — review]
- [build.py](../../../../tools/spiffs_assets/build.py)
- [build_all.py](../../../../tools/spiffs_assets/build_all.py)
- [pack_model.py](../../../../tools/spiffs_assets/pack_model.py)
- [spiffs_assets_gen.py](../../../../tools/spiffs_assets/spiffs_assets_gen.py)
- [assets.h](../../../../main/assets.h)
- [assets.cc](../../../../main/assets.cc)
- [build_default_assets.py](../../../../tools/build_default_assets.py)
- [gen_lang.py](../../../../tools/gen_lang.py)
- [UNRESOLVED: partitions/v2/README.md — review]
- [16m.csv](../../../../partitions/16m.csv)
- [UNRESOLVED: main/boards/lulu-esp32s3/emote.json — review]
- [layout.json](../../../../main/boards/puppy/240_240/layout.json)
- [config.json](../../../../main/boards/puppy/config.json)
