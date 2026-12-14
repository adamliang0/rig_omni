# Asset Management System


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
This document describes the asset management system for an embedded device running ESP-IDF. The system centers around SPIFFS-based resource handling and over-the-air (OTA) updates for both firmware and assets. It covers:
- SPIFFS partitioning strategy for flexible memory layouts and asset categories
- Model and resource packaging workflows for audio models, animations, and configuration data
- OTA mechanisms for remote firmware and asset distribution with rollback capabilities
- Asset loading and caching strategies, including memory-mapped access and integrity validation
- Build system integration for generating and deploying assets
- Relationship between embedded assets and mobile interface resources
- Practical examples for adding/updating assets and troubleshooting loading issues

## Project Structure
The asset management system spans several modules:
- Embedded runtime: asset loading, memory mapping, and OTA update orchestration
- Build scripts: packaging of assets into SPIFFS-compatible binaries
- Partition tables: versioned layouts defining asset storage and OTA partitions

```mermaid
graph TB
subgraph "Embedded Runtime"
A["Assets Manager<br/>(assets.cc/.h)"]
B["OTA Manager<br/>(ota.cc/.h)"]
C["Application Orchestrator<br/>(application.cc/.h)"]
end
subgraph "Build System"
D["build.py<br/>(scripts/spiffs_assets/build.py)"]
E["spiffs_assets_gen.py<br/>(scripts/spiffs_assets/spiffs_assets_gen.py)"]
F["pack_model.py<br/>(scripts/spiffs_assets/pack_model.py)"]
G["build_default_assets.py<br/>(scripts/build_default_assets.py)"]
end
subgraph "Partitions"
H["v2 Partition Tables<br/>(partitions/v2/*.csv)"]
I["Partition README<br/>(partitions/v2/README.md)"]
end
C --> A
C --> B
A --> H
D --> E
D --> F
G --> E
H --> I
```

*Source: [assets.cc](../../../main/assets.cc), [assets.h](../../../main/assets.h), [ota.cc](../../../main/ota.cc), [ota.h](../../../main/ota.h), [application.cc](../../../main/application.cc), [application.h](../../../main/application.h), [build.py](../../../tools/spiffs_assets/build.py), [spiffs_assets_gen.py](../../../tools/spiffs_assets/spiffs_assets_gen.py), [pack_model.py](../../../tools/spiffs_assets/pack_model.py), [build_default_assets.py](../../../tools/build_default_assets.py), [16m.csv](../../../partitions/16m.csv).*


## Core Components
- Assets Manager: Initializes and validates the SPIFFS assets partition, loads resources (fonts, emojis, backgrounds), and supports OTA asset downloads with integrity checks.
- OTA Manager: Checks for firmware updates, performs OTA upgrades, and marks versions as valid to enable rollback.
- Application Orchestrator: Coordinates asset loading at startup, triggers asset OTA downloads, and manages protocol initialization after activation.
- Build Scripts: Package wake word models, fonts, emoji collections, and configuration into a SPIFFS-compatible assets.bin and generate memory-mapped headers.

Key responsibilities:
- SPIFFS partition discovery and memory mapping
- Asset indexing and metadata parsing
- Integrity validation via checksums
- Progressive asset downloads with progress reporting
- Firmware OTA with validation and rollback marking


## Architecture Overview
The system integrates embedded runtime asset loading with a build pipeline that produces SPIFFS-ready assets. OTA updates can refresh firmware and assets independently.

```mermaid
sequenceDiagram
participant App as "Application"
participant Assets as "Assets Manager"
participant OTA as "OTA Manager"
participant Net as "Network"
participant FS as "SPIFFS Partition"
App->>Assets : InitializePartition()
Assets->>FS : Memory-map partition
Assets->>Assets : Validate checksum and index
App->>Assets : Apply() to load fonts/emojis/themes
App->>OTA : CheckVersion()
OTA-->>App : New firmware available?
App->>Net : HTTP GET assets URL
Net-->>App : assets.bin stream
App->>Assets : Download(url, progress)
Assets->>FS : Erase sectors and write assets.bin
Assets->>Assets : Reinitialize partition and apply
App->>OTA : MarkCurrentVersionValid()
```

*Source: [assets.cc](../../../main/assets.cc), [ota.cc](../../../main/ota.cc), [application.cc](../../../main/application.cc).*

## Detailed Component Analysis

### Assets Manager
The Assets Manager encapsulates:
- Partition lifecycle: discovery, memory mapping, and unmap
- Asset indexing: parses index.json and constructs an in-memory map
- Asset retrieval: returns pointers and sizes for requested assets with magic validation
- Theme application: loads fonts, emoji collections, skins, and background images
- OTA asset download: progressive download with sector erasing and integrity verification

```mermaid
classDiagram
class Assets {
+GetInstance() Assets&
+Download(url, callback) bool
+Apply() bool
+GetAssetData(name, ptr, size) bool
+partition_valid() bool
-InitializePartition() bool
-UnApplyPartition() void
-FindPartition(Assets*) bool
-models_list_ srmodel_list_t*
-partition_valid_ bool
-strategy_ AssetStrategy*
}
class AssetStrategy {
<<interface>>
+Apply(Assets*) bool
+InitializePartition(Assets*) bool
+UnApplyPartition(Assets*) void
+GetAssetData(Assets*, name, ptr, size) bool
}
class LvglStrategy {
+Apply(Assets*) bool
+InitializePartition(Assets*) bool
+UnApplyPartition(Assets*) void
+GetAssetData(Assets*, name, ptr, size) bool
-CalculateChecksum(data, length) uint32
-assets_ map<string, Asset>
-mmap_handle_ esp_partition_mmap_handle_t
-mmap_root_ const char*
-checksum_valid_ bool
}
class EmoteStrategy {
+Apply(Assets*) bool
+InitializePartition(Assets*) bool
+UnApplyPartition(Assets*) void
+GetAssetData(Assets*, name, ptr, size) bool
}
Assets --> AssetStrategy : "delegates to"
AssetStrategy <|-- LvglStrategy
AssetStrategy <|-- EmoteStrategy
```

*Source: [assets.h](../../../main/assets.h), [assets.cc](../../../main/assets.cc).*

Key behaviors:
- Memory-mapped SPIFFS access with checksum validation
- Asset retrieval with magic header verification
- Theme application from index.json fields (fonts, emoji, skins)
- OTA asset download with sector-wise erase and write


### OTA Manager
The OTA Manager:
- Queries a remote endpoint for firmware updates and activation challenges
- Applies MQTT/WebSocket configuration received from the server
- Performs firmware OTA with buffered writes and validation
- Marks current firmware as valid to enable rollback

```mermaid
sequenceDiagram
participant App as "Application"
participant OTA as "OTA Manager"
participant Net as "Network"
participant Flash as "OTA Partitions"
App->>OTA : CheckVersion()
OTA->>Net : HTTP request with headers
Net-->>OTA : JSON with firmware/url/activation
OTA-->>App : HasNewVersion/ActivationChallenge
App->>OTA : StartUpgrade(callback)
OTA->>Net : HTTP GET firmware.bin
Net-->>OTA : Streamed firmware
OTA->>Flash : Begin OTA, write in chunks, end OTA
OTA-->>App : Success/Failure
App->>OTA : MarkCurrentVersionValid()
```

*Source: [ota.cc](../../../main/ota.cc), [ota.h](../../../main/ota.h).*


### Application Orchestration
The Application coordinates:
- Startup asset loading
- Activation and OTA version checks
- Asset OTA download with progress UI updates
- Protocol initialization after activation completes

```mermaid
flowchart TD
Start([Startup]) --> InitAssets["Initialize Assets"]
InitAssets --> CheckAssets["CheckAssetsVersion()"]
CheckAssets --> HasURL{"Has download_url?"}
HasURL --> |Yes| Download["Assets::Download(url, progress)"]
Download --> Apply["Assets::Apply()"]
HasURL --> |No| Apply
Apply --> CheckFW["CheckNewVersion()"]
CheckFW --> HasFW{"HasNewVersion?"}
HasFW --> |Yes| Upgrade["Ota::StartUpgrade()"]
HasFW --> |No| MarkValid["Ota::MarkCurrentVersionValid()"]
Upgrade --> MarkValid
MarkValid --> InitProto["InitializeProtocol()"]
InitProto --> End([Ready])
```

*Source: [application.cc](../../../main/application.cc).*


### Build System and Packaging
The build system transforms source assets into a SPIFFS-compatible binary:
- Collects wake word models, fonts, and emoji collections
- Generates index.json and config.json
- Converts images to optimized formats and merges assets
- Produces assets.bin and memory-mapped header files

```mermaid
flowchart TD
Src["Source Assets<br/>(models/fonts/emojis)"] --> BuildPy["build.py"]
BuildPy --> PackModels["pack_model.py<br/>(srmodels.bin)"]
BuildPy --> IndexCfg["index.json/config.json"]
BuildPy --> Gen["spiffs_assets_gen.py"]
Gen --> Merge["Merge assets into assets.bin"]
Merge --> Header["Generate mmap header"]
Header --> Out["Output assets.bin"]
```

*Source: [build.py](../../../tools/spiffs_assets/build.py), [pack_model.py](../../../tools/spiffs_assets/pack_model.py), [spiffs_assets_gen.py](../../../tools/spiffs_assets/spiffs_assets_gen.py), [build_all.py](../../../tools/spiffs_assets/build_all.py).*


### Partitioning Strategy
Version 2 partitions introduce an assets partition for network-loadable content:
- Replaces the fixed model partition with a configurable assets partition
- Optimizes app partitions to accommodate dynamic content
- Supports ESP32-C3 and 32MB devices with adjusted sizes

```mermaid
graph TB
P1["Partition v1<br/>(fixed model)"]
P2["Partition v2<br/>(assets partition)"]
P2 --> A["nvs"]
P2 --> B["otadata"]
P2 --> C["phy_init"]
P2 --> D["ota_0"]
P2 --> E["ota_1"]
P2 --> F["assets (SPIFFS)"]
```

*Source: [16m.csv](../../../partitions/16m.csv).*


## Dependency Analysis
- Assets Manager depends on:
  - SPIFFS partition APIs for discovery and mapping
  - LVGL/CBIN integrations for fonts and images
  - JSON parsing for index metadata
- OTA Manager depends on:
  - HTTP client for downloading firmware and activation
  - OTA partition APIs for writing and validating firmware
- Application orchestrates both and coordinates UI updates and protocol initialization.

```mermaid
graph LR
App["Application"] --> AM["Assets Manager"]
App --> OM["OTA Manager"]
AM --> SPI["SPIFFS Partition APIs"]
AM --> JSON["cJSON"]
OM --> HTTP["HTTP Client"]
OM --> OTA["OTA Partition APIs"]
```

*Source: [assets.cc](../../../main/assets.cc), [ota.cc](../../../main/ota.cc), [application.cc](../../../main/application.cc).*


## Performance Considerations
- Memory-mapped assets reduce CPU overhead and improve access latency.
- Sector-wise erase during OTA asset downloads minimizes wear and aligns with flash geometry.
- Buffered firmware writes and chunked asset downloads prevent timeouts and reduce memory pressure.
- Checksum validation ensures data integrity without recalculating entire partitions on every boot.
- Image conversion to optimized formats reduces storage footprint and speeds rendering.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Assets partition not found or invalid:
  - Verify partition label and size in the partition table.
  - Confirm assets.bin was built with matching partition size.
- Asset loading failures:
  - Check index.json validity and presence of referenced assets.
  - Ensure asset magic header matches expected format.
- OTA asset download errors:
  - Validate network connectivity and URL accessibility.
  - Confirm partition size is sufficient for assets.bin.
  - Monitor progress and speed callbacks for partial transfers.
- Firmware OTA validation failures:
  - Inspect HTTP status codes and streamed content length.
  - Ensure OTA partition availability and correct offsets.
- Rollback not triggered:
  - Call the version validation marker after successful OTA.


## Conclusion
The asset management system provides a robust, SPIFFS-backed solution for storing and updating UI resources, models, and configuration data. It integrates seamlessly with OTA workflows to enable remote firmware and asset updates with integrity checks and rollback support. The build pipeline simplifies packaging and deployment across different hardware configurations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Adding New Assets
- Place source assets under the build assets directory.
- Update index.json to reference new assets or use the build scripts to generate it.
- Rebuild assets.bin and flash the assets partition.


### Updating Existing Resources
- Modify source files and rerun the build pipeline.
- For OTA asset updates, set the download URL and trigger the asset download flow.


### Asset Loading Strategies
- Lazy loading: defer loading until resources are needed.
- Caching: keep frequently used assets in memory-mapped regions.
- Validation: rely on checksums and magic headers to ensure integrity.


### Version Management and Rollback
- Firmware OTA validation occurs during write; successful completion sets the boot partition.
- Mark current firmware as valid to enable rollback; otherwise, pending verification remains.


## References
- [assets.cc](../../../main/assets.cc)
- [assets.h](../../../main/assets.h)
- [ota.cc](../../../main/ota.cc)
- [ota.h](../../../main/ota.h)
- [application.cc](../../../main/application.cc)
- [application.h](../../../main/application.h)
- [build.py](../../../tools/spiffs_assets/build.py)
- [spiffs_assets_gen.py](../../../tools/spiffs_assets/spiffs_assets_gen.py)
- [pack_model.py](../../../tools/spiffs_assets/pack_model.py)
- [build_default_assets.py](../../../tools/build_default_assets.py)
- [16 MB partition table](../../../partitions/16m.csv)
- [Asset build orchestration](../../../tools/spiffs_assets/build_all.py)
- [assets.cc:30-65](../../../main/assets.cc#L30-L65)
- [assets.h:23-87](../../../main/assets.h#L23-L87)
- [ota.cc:77-245](../../../main/ota.cc#L77-L245)
- [ota.h:10-59](../../../main/ota.h#L10-L59)
- [application.cc:62-178](../../../main/application.cc#L62-L178)
- [application.cc:358-414](../../../main/application.cc#L358-L414)
- [assets.cc:57-65](../../../main/assets.cc#L57-L65)
- [assets.cc:130-196](../../../main/assets.cc#L130-L196)
- [assets.cc:214-356](../../../main/assets.cc#L214-L356)
- [assets.cc:426-560](../../../main/assets.cc#L426-L560)
- [ota.cc:267-387](../../../main/ota.cc#L267-L387)
- [ota.cc:247-265](../../../main/ota.cc#L247-L265)
- [build.py:264-291](../../../tools/spiffs_assets/build.py#L264-L291)
- [spiffs_assets_gen.py:391-491](../../../tools/spiffs_assets/spiffs_assets_gen.py#L391-L491)
- [assets.cc:122-196](../../../main/assets.cc#L122-L196)
- [assets.cc:198-212](../../../main/assets.cc#L198-L212)
