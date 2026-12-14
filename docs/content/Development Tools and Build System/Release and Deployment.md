# Release and Deployment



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
This document explains the firmware release management and deployment automation for the project, covering:
- Firmware packaging and version control
- OTA update mechanism, rollback, and staged rollout strategies
- Distribution channels and artifact management
- Security considerations and integrity verification
- Large-scale device deployment and monitoring
- Practical examples for customizing workflows and handling emergency updates

It synthesizes the repository’s build and release scripts, OTA client implementation, and partition layout to provide a complete picture of the release pipeline from build completion to device deployment.

## Project Structure
The release and deployment system spans several areas:
- Build and packaging scripts under scripts/
- OTA client implementation under main/
- Version and partition metadata under root and partitions/

```mermaid
graph TB
subgraph "Build and Packaging Scripts"
S1["scripts/release.py"]
S2["scripts/gen_bin_package.py"]
S3["scripts/versions.py"]
end
subgraph "OTA Client"
O1["main/ota.h"]
O2["main/ota.cc"]
O3["main/system_info.h"]
O4["main/application.h"]
end
subgraph "Version and Partitions"
V1["CMakeLists.txt"]
V2["main/CMakeLists.txt"]
P1["partitions/v2/16m.csv"]
B1["main/boards/lulu-esp32s3/config.json"]
end
S1 --> S2
S2 --> S3
O1 --> O2
O2 --> O3
O4 --> O2
V1 --> V2
V2 --> P1
V2 --> B1
```

*Source: [UNRESOLVED: scripts/release.py — review], [gen_bin_package.py](../../../tools/gen_bin_package.py), [UNRESOLVED: scripts/versions.py — review], [ota.h](../../../main/ota.h), [ota.cc](../../../main/ota.cc), [system_info.h](../../../main/system_info.h), [application.h](../../../main/application.h), [CMakeLists.txt](../../../CMakeLists.txt), [CMakeLists.txt](../../../main/CMakeLists.txt), [16m.csv](../../../partitions/16m.csv), [config.json](../../../main/boards/puppy/config.json)*
## Core Components
- Release packaging and board variant orchestration
- Binary packaging and manifest generation
- OTA client with version checking, activation, and upgrade
- Version extraction and artifact upload
- Partition layout enabling dual-app OTA

Key responsibilities:
- scripts/release.py: Compiles per-board variants, merges binaries, and zips artifacts with versioned filenames.
- scripts/gen_bin_package.py: Copies partition images and generates manifests for full, app-only, and assets-only flashing.
- main/ota.*: Implements version check, activation handshake, OTA upgrade, and rollback marking.
- scripts/versions.py: Reads merged binaries, extracts app metadata, uploads to OSS, and posts to a server.
- partitions/v2/16m.csv: Defines dual-app OTA partitions for safe rollback.
- CMakeLists.txt and main/CMakeLists.txt: Provide project version and board selection logic.

## Architecture Overview
The release pipeline integrates local build automation with remote distribution and device-side OTA.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant Rel as "scripts/release.py"
participant IDF as "ESP-IDF Build"
participant Zip as "Zip Artifact"
participant Bin as "scripts/gen_bin_package.py"
participant Ver as "scripts/versions.py"
participant OSS as "OSS Bucket"
participant Srv as "Versions Server"
participant FW as "Device Firmware"
Dev->>Rel : Trigger release for board(s)
Rel->>IDF : set-target + build + merge-bin
IDF-->>Rel : merged-binary.bin
Rel->>Zip : Package v{ver}_{board}.zip
Dev->>Bin : Generate bin + manifests
Bin-->>Dev : bin/ with bootloader/partition/app/assets
Dev->>Ver : Run versions.py on releases/*
Ver->>Ver : Extract metadata from merged-binary.bin
Ver->>OSS : Upload release artifacts
Ver->>Srv : POST info.json with firmware URL
FW->>FW : OTA CheckVersion via HTTP
FW->>FW : Activate (optional) and Upgrade
FW->>FW : MarkValid to confirm rollback safety
```

*Source: [UNRESOLVED: scripts/release.py — review], [gen_bin_package.py](../../../tools/gen_bin_package.py), [UNRESOLVED: scripts/versions.py — review], [ota.cc](../../../main/ota.cc), [ota.cc](../../../main/ota.cc), [ota.cc](../../../main/ota.cc)*
## Detailed Component Analysis

### Firmware Packaging and Version Control
- Version sourcing: The project version is defined in the root CMakeLists and propagated to the build system.
- Board variants: scripts/release.py enumerates boards and builds named variants, writing versioned ZIP artifacts.
- Binary merging: The build produces a merged binary suitable for flashing; packaging scripts also generate separate partition images and manifests for flexible distribution.

```mermaid
flowchart TD
Start(["Start Release"]) --> ReadVer["Read PROJECT_VER from CMakeLists.txt"]
ReadVer --> ListBoards["Collect board variants from main/boards/*/config.json"]
ListBoards --> ForEachBoard{"For each board"}
ForEachBoard --> |Build| SetTarget["idf.py set-target"]
SetTarget --> AppendSdk["Append sdkconfig_append and auto-select rules"]
AppendSdk --> BuildApp["idf.py build with macros"]
BuildApp --> MergeBin["idf.py merge-bin"]
MergeBin --> ZipArt["Zip merged-binary.bin to releases/v{ver}_{name}.zip"]
ZipArt --> NextBoard["Next board"]
NextBoard --> |Done| End(["End"])
```

*Source: [UNRESOLVED: scripts/release.py — review], [UNRESOLVED: scripts/release.py — review], [UNRESOLVED: scripts/release.py — review], [CMakeLists.txt](../../../CMakeLists.txt)*
### Binary Packaging and Manifest Generation
- The packaging script copies partition images and generates three manifests:
  - Full flash: bootloader + partition table + app + assets
  - App-only: app at offset for delta updates
  - Assets-only: assets SPIFFS partition for resource updates
- This enables staged rollouts and efficient distribution.

```mermaid
flowchart TD
A["Run gen_bin_package.py"] --> B["Copy bootloader.bin, partition-table.bin, rig-puppy.bin, assets.bin"]
B --> C["Generate manifest.json (full)"]
C --> D["Generate manifest_app.json (app-only)"]
D --> E["Generate manifest_assets.json (assets-only)"]
E --> F["Print summary and output path"]
```

*Source: [gen_bin_package.py](../../../tools/gen_bin_package.py), [gen_bin_package.py](../../../tools/gen_bin_package.py)*
### OTA Update Mechanism
- Version checking: The device queries a server endpoint for firmware metadata, parses JSON, and decides whether to upgrade.
- Activation: Optional activation flow supports device attestation using HMAC when serial number is present.
- Upgrade: Downloads firmware, validates image header, writes OTA partitions sequentially, and sets the boot partition.
- Rollback: Marks current app as valid after successful boot; otherwise, device remains on the previous partition.

```mermaid
sequenceDiagram
participant App as "Application"
participant OTA as "Ota"
participant Net as "Network"
participant Srv as "OTA Server"
participant Part as "OTA Partition"
App->>OTA : CheckVersion()
OTA->>Srv : GET/POST version endpoint
Srv-->>OTA : JSON {firmware : {version,url}, activation, mqtt, websocket, server_time}
OTA->>OTA : Parse and compare versions
alt New version available
App->>OTA : Activate() (optional)
OTA->>Srv : POST activation payload
Srv-->>OTA : 200 OK or 202 Retry
App->>OTA : StartUpgrade()
OTA->>Net : Open GET firmware_url
Net-->>OTA : Stream firmware
OTA->>Part : Write OTA image
OTA->>Part : esp_ota_set_boot_partition
else No upgrade
OTA-->>App : No action
end
```

*Source: [ota.cc](../../../main/ota.cc), [ota.cc](../../../main/ota.cc), [ota.cc](../../../main/ota.cc)*
### Artifact Management and Distribution
- Artifact extraction: scripts/versions.py reads merged binaries, extracts app metadata, and generates info.json.
- Upload: Artifacts are uploaded to OSS with a firmware URL embedded in info.json.
- Registration: info.json is posted to a versions server for discovery and rollout orchestration.

```mermaid
flowchart TD
Scan["Scan releases/ for v*.zip"] --> Unzip["Extract to releases/<tag>/"]
Unzip --> ReadBin["Read merged-binary.bin and parse app partition"]
ReadBin --> GenInfo["Write info.json with chip, board, version, size, URL"]
GenInfo --> Upload["Upload all files to OSS"]
Upload --> Post["POST info.json to Versions Server"]
Post --> Done["Ready for OTA clients"]
```

*Source: [UNRESOLVED: scripts/versions.py — review], [UNRESOLVED: scripts/versions.py — review]*
### Partition Layout and Rollback Safety
- Dual-app partitions enable rollback: the device boots from one OTA slot and installs to the other, marking the new image as bootable upon success.
- The partition table defines two app slots and a shared assets partition.

```mermaid
graph LR
Boot["Bootloader"] --> PT["Partition Table"]
PT --> O1["ota_0 (app)"]
PT --> O2["ota_1 (app)"]
PT --> NVS["nvs (data)"]
PT --> OTADATA["otadata (data)"]
PT --> PHY["phy_init (data)"]
PT --> ASSETS["assets (spiffs/data)"]
O1 -.->|Boot From| Boot
O2 -.->|Boot From| Boot
```

*Source: [16m.csv](../../../partitions/16m.csv)*
### Version Control and Board Variants
- Board selection and configuration are driven by CMake logic and board-specific config.json files.
- scripts/release.py validates board types against CMake definitions and collects variants for packaging.

```mermaid
flowchart TD
A["main/CMakeLists.txt"] --> B{"Board Type Match?"}
B --> |Yes| C["Set BOARD_TYPE and include board sources"]
B --> |No| D["Report error and exit"]
C --> E["Build with sdkconfig_append and auto-select rules"]
E --> F["merge-bin and zip"]
```

*Source: [CMakeLists.txt](../../../main/CMakeLists.txt), [UNRESOLVED: scripts/release.py — review], [UNRESOLVED: scripts/release.py — review]*
## Dependency Analysis
- scripts/release.py depends on ESP-IDF tooling and board config files to orchestrate builds and packaging.
- scripts/gen_bin_package.py depends on build outputs and writes deterministic manifests for distribution.
- scripts/versions.py depends on OSS credentials and a versions server endpoint to publish artifacts.
- main/ota.cc depends on ESP-IDF OTA APIs and board/network abstractions for secure upgrades.

```mermaid
graph TB
R["scripts/release.py"] --> G["scripts/gen_bin_package.py"]
G --> V["scripts/versions.py"]
V --> OSS["OSS Bucket"]
V --> SRV["Versions Server"]
OTA["main/ota.cc"] --> PART["Dual OTA Partitions"]
APP["main/application.h"] --> OTA
SYS["main/system_info.h"] --> OTA
```

*Source: [UNRESOLVED: scripts/release.py — review], [gen_bin_package.py](../../../tools/gen_bin_package.py), [UNRESOLVED: scripts/versions.py — review], [ota.cc](../../../main/ota.cc), [application.h](../../../main/application.h), [system_info.h](../../../main/system_info.h), [16m.csv](../../../partitions/16m.csv)*
## Performance Considerations
- OTA streaming: Firmware is downloaded in chunks and written sequentially to minimize memory footprint.
- Progress reporting: Periodic progress and throughput logging aid monitoring during upgrades.
- Partition alignment: Using predefined offsets and page sizes ensures efficient flash writes.
- Manifest-based updates: App-only and assets-only manifests reduce bandwidth and improve reliability for partial updates.


## Troubleshooting Guide
Common issues and remedies:
- Build failures: Verify board type exists in main/CMakeLists and that config.json is present for the selected board.
- Missing version: Ensure PROJECT_VER is set in CMakeLists and propagated to build metadata.
- OTA validation errors: Confirm firmware image integrity and that the OTA partition is correctly sized in the partition table.
- Activation failures: Check activation challenge/response and HMAC availability on the device.
- Distribution registration: Ensure OSS credentials and versions server token are configured; review server responses for upload errors.

## Conclusion
The repository provides a robust, script-driven release pipeline with strong OTA capabilities:
- Automated packaging and manifest generation support flexible distribution.
- Dual-app OTA partitions enable safe rollbacks.
- Activation and integrity checks strengthen security.
- Artifact upload and server registration streamline large-scale deployments.

Adopting staged rollouts, emergency update procedures, and continuous monitoring yields reliable, production-grade firmware delivery.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Workflows and Strategies
- Staged rollouts:
  - Use manifest_app.json for incremental app updates to reduce risk.
  - Gradually increase the rollout percentage and monitor device logs.
- Emergency updates:
  - Force-install via firmware.force in the OTA response to bypass version comparison.
  - Ensure activation is performed to validate device identity before upgrade.
- Security hardening:
  - Enforce HTTPS endpoints for OTA and activation.
  - Validate firmware signatures and enforce partition boundaries.
- Monitoring:
  - Track OTA progress callbacks and device-reported metrics from system_info.
  - Aggregate server logs and device telemetry for anomaly detection.

## References
- [UNRESOLVED: scripts/release.py — review]
- [gen_bin_package.py](../../../tools/gen_bin_package.py)
- [UNRESOLVED: scripts/versions.py — review]
- [ota.h](../../../main/ota.h)
- [ota.cc](../../../main/ota.cc)
- [CMakeLists.txt](../../../CMakeLists.txt)
- [CMakeLists.txt](../../../main/CMakeLists.txt)
- [system_info.h](../../../main/system_info.h)
- [application.h](../../../main/application.h)
- [16m.csv](../../../partitions/16m.csv)
- [config.json](../../../main/boards/puppy/config.json)
