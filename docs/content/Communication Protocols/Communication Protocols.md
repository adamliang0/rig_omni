# Communication Protocols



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
This document explains the communication protocol implementations for network connectivity and cloud integration in the project. It covers:
- MQTT protocol for reliable message delivery, topic management, and quality-of-service handling
- WebSocket protocol for real-time bidirectional communication, event streaming, and interactive control
- BluFi WiFi provisioning system enabling Bluetooth-assisted network configuration via mobile apps
- Network management with automatic reconnection, connection recovery, and power-aware optimization
- Security implementations including hardware HMAC activation, encrypted communications, and authentication mechanisms
- Protocol selection strategies, fallback mechanisms, and performance optimization for low-bandwidth environments
- Configuration examples, troubleshooting guides, and integration patterns with external services

## Project Structure
The communication stack is organized around a shared Protocol interface and two concrete protocol implementations (MQTT and WebSocket). Network provisioning is handled by the BluFi subsystem. Power-aware optimizations and network board abstractions are provided by board-specific components.

```mermaid
graph TB
subgraph "Application Layer"
APP["Application<br/>Handles protocol selection and lifecycle"]
end
subgraph "Protocol Layer"
PROT["Protocol (base)"]
MQTT["MqttProtocol"]
WS["WebsocketProtocol"]
PROT --> MQTT
PROT --> WS
end
subgraph "Security"
HMAC["OTA HMAC Activation<br/>Hardware Signature"]
BLUFI["Blufi WiFi Provisioning<br/>Bluetooth-assisted"]
end
subgraph "Networking"
NETIF["NetworkInterface<br/>Board abstraction"]
DNB["DualNetworkBoard"]
NT26["Nt26Board (Cellular)"]
PST["PowerSaveTimer"]
end
APP --> PROT
MQTT --> NETIF
WS --> NETIF
BLUFI --> NETIF
DNB --> NETIF
NT26 --> NETIF
PST --> APP
HMAC --> APP
```

*Source: [application.cc](../../../main/application.cc), [protocol.h](../../../main/protocols/protocol.h), [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h), [websocket_protocol.h](../../../main/protocols/websocket_protocol.h), [blufi.h](../../../main/boards/common/blufi.h), [dual_network_board.cc](../../../main/boards/common/dual_network_board.cc), [nt26_board.cc](../../../main/boards/common/nt26_board.cc), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [ota.cc](../../../main/ota.cc)*
## Core Components
- Protocol base class defines the contract for audio streaming, JSON messaging, and lifecycle hooks. It also provides helpers for sending structured messages and detecting timeouts.
- MqttProtocol implements MQTT-based transport with embedded UDP audio channels, AES-CTR encryption, and hello exchange for session setup.
- WebsocketProtocol implements WebSocket-based transport with optional binary framing variants and JSON-based control messages.
- BluFi provides Bluetooth-assisted WiFi provisioning with Diffie-Hellman key exchange, AES-CFB encryption, and secure parameter negotiation.
- Network boards abstract transport specifics (WiFi, cellular) and expose a unified NetworkInterface for protocol clients.
- PowerSaveTimer and board power controls optimize runtime under constrained conditions.

## Architecture Overview
The system selects a protocol at runtime, negotiates a session via a “hello” message, and establishes either an MQTT-based UDP audio channel or a WebSocket audio channel. BluFi provisions WiFi credentials securely over Bluetooth. Power-aware optimizations adjust CPU locks and sleep behavior.

```mermaid
sequenceDiagram
participant APP as "Application"
participant PROT as "Protocol (selected)"
participant NET as "NetworkInterface"
participant SRV as "Cloud Server"
APP->>PROT : "OpenAudioChannel()"
PROT->>NET : "Create transport (MQTT/WebSocket)"
PROT->>SRV : "Send hello (JSON)"
SRV-->>PROT : "Server hello (JSON)<br/>+ UDP/WS params"
PROT->>NET : "Connect UDP/WS"
PROT-->>APP : "OnAudioChannelOpened()"
loop Audio frames
APP->>PROT : "SendAudio(packet)"
PROT->>NET : "Publish/WS send encrypted/unencrypted"
NET-->>SRV : "Frame"
SRV-->>NET : "Ack/Event"
NET-->>PROT : "OnData/OnMessage"
PROT-->>APP : "OnIncomingAudio()/OnIncomingJson()"
end
APP->>PROT : "CloseAudioChannel()"
PROT->>SRV : "Optional goodbye (JSON)"
PROT-->>APP : "OnAudioChannelClosed()"
```

*Source: [application.cc](../../../main/application.cc), [protocol.h](../../../main/protocols/protocol.h), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)*
## Detailed Component Analysis

### MQTT Protocol Implementation
- Reliable message delivery and QoS handling:
  - Uses an MQTT client with keepalive and explicit reconnect scheduling via a FreeRTOS timer.
  - On disconnect, schedules a reconnect after a fixed interval; on connect clears the reconnect timer.
- Topic management:
  - Publishes control messages to a configured topic; listens on MQTT for server commands.
- Quality-of-service handling:
  - Relies on MQTT broker semantics; audio is transported out-of-band via UDP after server hello.
- Audio channel establishment:
  - Sends a JSON hello with transport=udp and feature flags; parses server hello to configure UDP parameters, AES key/nonce, and session ID.
- Audio encryption and sequencing:
  - AES-CTR encryption with per-packet nonce derived from shared key and monotonic sequence number.
  - UDP packets carry sequence numbers and timestamps; receiver validates ordering and decrypts frames.
- Error handling and timeouts:
  - Tracks last incoming activity; marks channel error on timeout; exposes SetError to notify upper layers.

```mermaid
sequenceDiagram
participant CLI as "MqttProtocol"
participant MQTT as "MQTT Client"
participant UDP as "UDP Channel"
participant SRV as "Server"
CLI->>MQTT : "Connect(endpoint, credentials)"
MQTT-->>CLI : "OnConnected()"
CLI->>SRV : "Send hello (JSON)"
SRV-->>CLI : "Server hello (JSON)<br/>+ udp : {server,port,key,nonce}"
CLI->>CLI : "Configure AES-CTR<br/>Init sequences"
CLI->>UDP : "Create UDP, Connect(server,port)"
loop Audio
CLI->>CLI : "Encrypt AES-CTR"
CLI->>UDP : "Send encrypted frame"
UDP-->>SRV : "Frame"
SRV-->>UDP : "Frame"
UDP-->>CLI : "OnMessage(decrypt, validate seq)"
CLI-->>CLI : "OnIncomingAudio(packet)"
end
CLI->>SRV : "Optional goodbye (JSON)"
```

*Source: [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc)*
### WebSocket Protocol Implementation
- Real-time bidirectional communication:
  - Creates a WebSocket client on demand; sets headers including Authorization, Protocol-Version, Device-Id, and Client-Id.
- Event streaming and interactive control:
  - Parses JSON control messages; supports binary protocol variants with typed payloads and sizes.
- Audio channel establishment:
  - Sends a JSON hello with transport=websocket and feature flags; waits for server hello to configure audio parameters.
- Audio framing and encryption:
  - Sends raw audio or binary frames depending on negotiated version; decrypts inbound frames if applicable.

```mermaid
sequenceDiagram
participant CLI as "WebsocketProtocol"
participant WS as "WebSocket"
participant SRV as "Server"
CLI->>WS : "Connect(url)"
WS-->>CLI : "OnConnected()"
CLI->>SRV : "Send hello (JSON)"
SRV-->>CLI : "Server hello (JSON)"
loop Audio
CLI->>WS : "Send audio frame (binary)"
WS-->>SRV : "Frame"
SRV-->>WS : "Frame"
WS-->>CLI : "OnData(binary/json)"
CLI-->>CLI : "OnIncomingAudio()/OnIncomingJson()"
end
CLI->>WS : "Close()"
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)*
### BluFi WiFi Provisioning System
- Bluetooth-assisted network configuration:
  - Initializes BLE controller/host and registers callbacks; advertises device name derived from MAC address.
  - Supports both legacy Bluedroid and modern NimBLE stacks.
- Secure parameter negotiation:
  - Performs Diffie-Hellman key exchange to derive a shared key; computes MD5-based PSK and initializes AES context.
  - Provides AES-CFB encrypt/decrypt and CRC checksum functions for secure data exchange.
- WiFi provisioning workflow:
  - Scans for nearby APs and sends a curated list to the mobile app; accepts SSID/password and connects directly to the target network.
  - Persists credentials and manages connection state transitions.

```mermaid
flowchart TD
Start(["Init BluFi"]) --> Scan["Start WiFi Scan"]
Scan --> Adv["Start BLE Advertising"]
Adv --> Conn{"BLE Connected?"}
Conn --> |No| Idle["Wait/Advertise"]
Conn --> |Yes| Sec["Init Security (DH/AES)"]
Sec --> List["Send WiFi List to App"]
List --> Apply["Receive Credentials"]
Apply --> Connect["Connect to Target AP"]
Connect --> Done(["Provisioned"])
Idle --> Conn
```

*Source: [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
### Network Management and Power-Aware Optimization
- Automatic reconnection and recovery:
  - MQTT protocol schedules periodic reconnects on disconnect; clears timer on successful connect.
  - Application reacts to network events (scanning/connecting/connected/disconnected) to update UI and state.
- Power-aware optimization:
  - PowerSaveTimer periodically evaluates idle conditions and toggles CPU max lock to reduce power consumption.
  - Board-level power controls adjust CPU locks based on power save level.
- Multi-network support:
  - DualNetworkBoard delegates to the active board’s NetworkInterface, enabling seamless switching between WiFi and cellular.

```mermaid
flowchart TD
A["Network Event"] --> B{"Connected?"}
B --> |No| C["Schedule Reconnect Timer"]
B --> |Yes| D["Clear Reconnect Timer"]
D --> E["Update UI and State"]
C --> F["Periodic Reconnect Attempt"]
F --> G{"Success?"}
G --> |Yes| D
G --> |No| F
```

*Source: [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [application.cc](../../../main/application.cc), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc), [nt26_board.cc](../../../main/boards/common/nt26_board.cc), [dual_network_board.cc](../../../main/boards/common/dual_network_board.cc)*
### Security Implementations
- Hardware HMAC activation:
  - Computes SHA-256 HMAC using a hardware key and challenge; returns hex-encoded signature for activation payloads.
- Encrypted communications:
  - MQTT audio channel uses AES-CTR with per-packet nonce and shared key.
  - BluFi uses AES-CFB and MD5-derived PSK for secure negotiation and data exchange.
- Authentication mechanisms:
  - MQTT supports username/password; WebSocket supports Authorization header (Bearer token).
  - BluFi authenticates via BLE pairing and secure handshake.

```mermaid
classDiagram
class Ota {
+GetActivationPayload() string
}
class MqttProtocol {
-aes_ctx_
-aes_nonce_
+SendAudio(packet) bool
}
class Blufi {
-m_sec
+_aes_encrypt()
+_aes_decrypt()
}
Ota --> MqttProtocol : "HMAC for activation"
MqttProtocol --> AES : "AES-CTR"
Blufi --> AES : "AES-CFB"
```

*Source: [ota.cc](../../../main/ota.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
## Dependency Analysis
- Protocol interface decouples application logic from transport specifics.
- MqttProtocol and WebsocketProtocol depend on NetworkInterface abstraction exposed by board implementations.
- BluFi depends on ESP-IDF BLE APIs and mbedtls for cryptographic operations.
- PowerSaveTimer integrates with Application scheduling and board power controls.

```mermaid
graph LR
APP["Application"] --> PROT["Protocol"]
PROT --> MQ["MqttProtocol"]
PROT --> WS["WebsocketProtocol"]
MQ --> NET["NetworkInterface"]
WS --> NET
BLU["Blufi"] --> NET
PST["PowerSaveTimer"] --> APP
```

*Source: [application.cc](../../../main/application.cc), [protocol.h](../../../main/protocols/protocol.h), [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h), [websocket_protocol.h](../../../main/protocols/websocket_protocol.h), [blufi.h](../../../main/boards/common/blufi.h), [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)*
## Performance Considerations
- Low-bandwidth optimization:
  - Opus encoder uses adaptive bitrate and DTX; frame durations are configurable to balance latency and bandwidth.
  - MQTT audio uses AES-CTR with minimal overhead; UDP transport reduces MQTT broker load.
- Power-aware operation:
  - CPU max lock is acquired during active sessions and released during idle periods to conserve energy.
  - PowerSaveTimer periodically checks idle conditions and adjusts power mode.
- Protocol selection:
  - Prefer WebSocket for real-time interactivity and JSON control; prefer MQTT for robustness and offload of audio via UDP.


## Troubleshooting Guide
- MQTT connection failures:
  - Verify endpoint, client_id, username, password, and publish_topic in settings namespace “mqtt”.
  - Check logs for server-not-found or server-not-connected errors; confirm network availability and DNS resolution.
- Audio channel not opening:
  - Ensure hello exchange completes within timeout; inspect server hello parsing and UDP/WS connection establishment.
  - For MQTT, confirm UDP server/port/key/nonce are present in server hello.
- WebSocket handshake issues:
  - Confirm Authorization header and Protocol-Version headers; ensure URL and token are configured in settings namespace “websocket”.
- BluFi provisioning problems:
  - Ensure BLE is initialized and advertising; check DH negotiation and AES setup logs.
  - Validate WiFi scan results and AP credentials received from the mobile app.
- Timeouts and disconnections:
  - Monitor last incoming activity; channel is considered timed out after extended silence.
  - For MQTT, confirm keepalive and reconnect timer behavior.

## Conclusion
The communication stack combines robust MQTT transport with optional WebSocket alternatives, secure BluFi provisioning, and power-aware optimizations. The modular Protocol interface enables flexible integration with external services and smooth fallback between transports. Security is layered through hardware HMAC activation, AES-based encryption, and authenticated connections.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Examples
- MQTT settings (namespace “mqtt”):
  - endpoint: Broker address and optional port
  - client_id: Unique client identifier
  - username/password: Authentication credentials
  - keepalive: Keepalive interval in seconds
  - publish_topic: Topic for control messages
- WebSocket settings (namespace “websocket”):
  - url: WebSocket server URL
  - token: Optional bearer token
  - version: Binary protocol version (2 or 3)

### Integration Patterns with External Services
- Cloud server roles:
  - MQTT broker: Accepts control JSON and serves UDP parameters upon hello.
  - WebSocket server: Handles real-time control and binary audio frames.
  - OTA activation: Uses hardware HMAC to sign activation challenges.
- Mobile app integration:
  - BluFi app provides SSID list and credential submission; device responds with provisioning status.

## References
- [protocol.h](../../../main/protocols/protocol.h)
- [protocol.cc](../../../main/protocols/protocol.cc)
- [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h)
- [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc)
- [websocket_protocol.h](../../../main/protocols/websocket_protocol.h)
- [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)
- [blufi.h](../../../main/boards/common/blufi.h)
- [blufi.cpp](../../../main/boards/common/blufi.cpp)
- [ota.cc](../../../main/ota.cc)
- [application.cc](../../../main/application.cc)
- [settings.h](../../../main/settings.h)
- [dual_network_board.cc](../../../main/boards/common/dual_network_board.cc)
- [nt26_board.cc](../../../main/boards/common/nt26_board.cc)
- [power_save_timer.cc](../../../main/boards/common/power_save_timer.cc)
