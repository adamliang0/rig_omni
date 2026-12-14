# MQTT Protocol Implementation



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
This document explains the MQTT-based protocol implementation for reliable message delivery and cloud connectivity in the project. It covers MQTT client initialization and connection management, automatic reconnection with configurable intervals, the hello/goodbye handshake for secure audio channels, session management, and timeout detection. It also documents encrypted audio streaming over UDP via the MQTT broker, including AES-CTR encryption, nonce handling, and sequence number validation. Configuration parameters for broker endpoints, credentials, and keepalive intervals are described, along with the event-driven architecture, JSON message parsing with cJSON, and practical examples of message formats and error handling.

## Project Structure
The MQTT protocol implementation resides under the protocols module and integrates with the network abstraction layer and settings storage. The application orchestrates protocol lifecycle and scheduling of tasks.

```mermaid
graph TB
subgraph "Protocols"
MP["MqttProtocol<br/>(mqtt_protocol.cc/.h)"]
P["Protocol base<br/>(protocol.cc/.h)"]
end
subgraph "Network Abstraction"
NI["NetworkInterface<br/>(network_interface.h)"]
UDP["Udp interface<br/>(udp.h)"]
end
subgraph "System"
APP["Application<br/>(application.cc/.h)"]
SET["Settings<br/>(settings.cc/.h)"]
LANG["Lang Strings<br/>(lang_config.h)"]
end
APP --> MP
MP --> P
MP --> NI
NI --> UDP
MP --> SET
MP --> LANG
```

*Source: [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [protocol.h](../../../main/protocols/protocol.h), [UNRESOLVED: managed_components/78__esp-ml307/include/network_interface.h — review], [UNRESOLVED: managed_components/78__esp-ml307/include/udp.h — review], [application.h](../../../main/application.h), [settings.h](../../../main/settings.h)*
## Core Components
- MqttProtocol: Implements MQTT-based audio channel establishment and encrypted UDP streaming. Manages MQTT connection, JSON message parsing, hello/goodbye handshake, AES-CTR encryption, and sequence validation.
- Protocol: Base class defining event callbacks, session management, and timeout detection.
- NetworkInterface/Udp: Abstractions for MQTT and UDP creation and operations.
- Settings: Persistent storage for MQTT endpoint, credentials, and keepalive interval.
- Application: Schedules protocol tasks, manages state transitions, and coordinates protocol lifecycle.

Key responsibilities:
- Initialization and configuration via Settings namespace "mqtt".
- Connection lifecycle with automatic reconnection on disconnect.
- Hello handshake to negotiate UDP transport, session ID, and crypto material.
- Encrypted audio streaming with AES-CTR and sequence validation.
- Timeout detection and error propagation via Protocol base.

## Architecture Overview
The system uses an event-driven architecture:
- Application initializes and schedules protocol operations.
- MqttProtocol creates MQTT and UDP instances via NetworkInterface.
- MQTT receives JSON messages; on hello, it configures AES keys and opens UDP.
- Audio packets are encrypted with AES-CTR and transmitted over UDP.
- Goodbye closes the channel gracefully; timeouts trigger error reporting.

```mermaid
sequenceDiagram
participant App as "Application"
participant MP as "MqttProtocol"
participant NI as "NetworkInterface"
participant MQ as "MQTT"
participant UD as "UDP"
App->>MP : Start()
MP->>NI : CreateMqtt(connect_id=0)
MP->>MQ : SetKeepAlive(keepalive)
MP->>MQ : OnConnected(cb)
MP->>MQ : OnDisconnected(cb)
MP->>MQ : OnMessage(cb)
MP->>MQ : Connect(endpoint, client_id, username, password)
MQ-->>MP : Connected
MP->>App : on_connected()
App->>MP : OpenAudioChannel()
MP->>MP : GetHelloMessage()
MP->>MQ : Publish(publish_topic, hello)
MQ-->>MP : OnMessage(hello)
MP->>MP : ParseServerHello()
MP->>NI : CreateUdp(2)
MP->>UD : OnMessage(cb)
MP->>UD : Connect(server, port)
MP->>App : on_audio_channel_opened()
App->>MP : SendAudio(packet)
MP->>MP : Encrypt AES-CTR with nonce
MP->>UD : Send(encrypted)
UD-->>MP : OnMessage(decrypted)
MP->>App : on_incoming_audio(packet)
App->>MP : CloseAudioChannel(send_goodbye=true)
MP->>MQ : Publish(goodbye)
MP->>App : on_audio_channel_closed()
```

*Source: [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [UNRESOLVED: managed_components/78__esp-ml307/include/network_interface.h — review], [UNRESOLVED: managed_components/78__esp-ml307/include/udp.h — review], [application.h](../../../main/application.h)*
## Detailed Component Analysis

### MqttProtocol Class
Responsibilities:
- Manage MQTT lifecycle: connect, disconnect, reconnect.
- Parse incoming JSON messages and route to handlers.
- Build and send hello requests for audio channel negotiation.
- Establish UDP channel and handle encrypted audio streaming.
- Track session ID, sequence numbers, and AES context.
- Integrate with Application scheduler for safe task execution.

Key methods and behaviors:
- Constructor initializes event group and reconnect timer.
- Destructor stops timers, resets resources, and clears event group.
- StartMqttClient reads Settings, creates MQTT, registers callbacks, and connects.
- OnConnected clears reconnect timer; OnDisconnected schedules reconnect.
- OnMessage parses JSON, dispatches hello/goodbye, or forwards to Protocol.
- ParseServerHello extracts session_id, audio_params, and UDP crypto material.
- OpenAudioChannel sends hello, waits for server response, configures AES, and opens UDP.
- SendAudio encrypts with AES-CTR, increments local sequence, and sends over UDP.
- CloseAudioChannel optionally sends goodbye and invokes callbacks.

```mermaid
classDiagram
class Protocol {
+OnIncomingAudio(cb)
+OnIncomingJson(cb)
+OnAudioChannelOpened(cb)
+OnAudioChannelClosed(cb)
+OnNetworkError(cb)
+OnConnected(cb)
+OnDisconnected(cb)
+SendText(text)
+SetError(msg)
+IsTimeout() bool
-on_incoming_audio_
-on_incoming_json_
-on_audio_channel_opened_
-on_audio_channel_closed_
-on_network_error_
-on_connected_
-on_disconnected_
-server_sample_rate_
-server_frame_duration_
-error_occurred_
-session_id_
-last_incoming_time_
}
class MqttProtocol {
+Start() bool
+OpenAudioChannel() bool
+SendAudio(packet) bool
+CloseAudioChannel(send_goodbye)
+IsAudioChannelOpened() bool
-StartMqttClient(report_error) bool
-ParseServerHello(root)
-SendText(text) bool
-GetHelloMessage() string
-alive_
-event_group_handle_
-publish_topic_
-channel_mutex_
-mqtt_
-udp_
-aes_ctx_
-aes_nonce_
-udp_server_
-udp_port_
-local_sequence_
-remote_sequence_
-reconnect_timer_
}
MqttProtocol --|> Protocol : "inherits"
```

*Source: [protocol.h](../../../main/protocols/protocol.h), [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h)*
### Hello/Goodbye Handshake and Session Management
- Client sends a JSON hello containing transport type, features, and audio parameters.
- Server responds with hello including session_id, audio_params, and UDP configuration (server, port, key, nonce).
- MqttProtocol parses the server hello, initializes AES context with provided key and nonce, resets sequence counters, and signals channel opened.
- Goodbye message can be initiated by either client or server; the protocol avoids ping-pong by not echoing goodbye when initiated by the server.

```mermaid
sequenceDiagram
participant Client as "MqttProtocol"
participant Broker as "MQTT Broker"
participant Server as "Server"
Client->>Broker : Publish(hello)
Broker-->>Client : OnMessage(hello)
Client->>Client : ParseServerHello()
Client->>Client : Init AES context (key, nonce)
Client->>Client : Reset sequences
Client->>Client : Create UDP, Connect(server, port)
Client->>Client : OnAudioChannelOpened()
Note over Client,Broker : During teardown
Client->>Broker : Publish(goodbye) (optional)
Broker-->>Client : OnMessage(goodbye) (optional)
Client->>Client : CloseAudioChannel(false) to avoid echo
```

*Source: [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc)*
### Encrypted Audio Streaming Over UDP
- Nonce composition: fixed header + payload length (16-bit) + timestamp (32-bit) + sequence (32-bit).
- AES-CTR encryption: uses mbedtls_aes_crypt_ctr with the per-session nonce.
- UDP packet format: type, flags, payload_len, ssrc, timestamp, sequence, encrypted payload.
- Sequence validation: rejects out-of-order or duplicate packets; logs warnings for gaps.

```mermaid
flowchart TD
Start(["SendAudio(packet)"]) --> BuildNonce["Build AES Nonce<br/>length+timestamp+sequence"]
BuildNonce --> Encrypt["AES-CTR Encrypt<br/>mbedtls_aes_crypt_ctr"]
Encrypt --> SendUDP["UDP.Send(encrypted)"]
SendUDP --> Done(["Return"])
subgraph "Receive Path"
RStart(["UDP.OnMessage(data)"]) --> Validate["Validate size and type"]
Validate --> ExtractSeq["Extract timestamp, sequence"]
ExtractSeq --> SeqCheck{"Sequence valid?"}
SeqCheck --> |No| Warn["Log warning and drop"]
SeqCheck --> |Yes| Decrypt["AES-CTR Decrypt"]
Decrypt --> Notify["on_incoming_audio(packet)"]
end
```

*Source: [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc)*
### Configuration Parameters
Parameters are stored under the "mqtt" namespace in Settings:
- endpoint: Broker address and optional port (e.g., host:port). Defaults to TLS port 8883 if not specified.
- client_id: MQTT client identifier.
- username/password: Authentication credentials.
- keepalive: Keepalive interval in seconds (default applied if missing).
- publish_topic: Topic used for publishing JSON control messages.

These are read during StartMqttClient to configure the MQTT client and connection.

### Event-Driven Architecture and Callbacks
- Connection callbacks: OnConnected and OnDisconnected notify the application and manage reconnect scheduling.
- JSON message routing: OnMessage parses JSON and routes to ParseServerHello, goodbye handling, or generic JSON handler.
- Audio callbacks: on_audio_channel_opened/on_audio_channel_closed and on_incoming_audio integrate with higher-level audio pipeline.
- Error propagation: SetError marks error state and triggers on_network_error callback.

```mermaid
sequenceDiagram
participant MQ as "MQTT"
participant MP as "MqttProtocol"
participant APP as "Application"
MQ-->>MP : OnConnected()
MP->>APP : on_connected()
MQ-->>MP : OnDisconnected()
MP->>MP : Schedule reconnect after delay
MQ-->>MP : OnMessage(topic, payload)
MP->>MP : Parse JSON
alt hello
MP->>MP : ParseServerHello()
else goodbye
MP->>MP : CloseAudioChannel(false)
else other
MP->>APP : on_incoming_json(root)
end
```

*Source: [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc), [protocol.cc](../../../main/protocols/protocol.cc)*
### Timeout Detection
- Last incoming time is updated on each JSON message arrival.
- IsTimeout checks elapsed time against a 120-second threshold and logs an error if exceeded.

## Dependency Analysis
- MqttProtocol depends on Protocol for callbacks and shared state.
- NetworkInterface abstracts MQTT and UDP creation; MqttProtocol uses it to instantiate network primitives.
- Settings provides configuration values for MQTT connection parameters.
- Application provides scheduling and state coordination for safe task execution.

```mermaid
graph LR
MP["MqttProtocol"] --> P["Protocol"]
MP --> NI["NetworkInterface"]
MP --> SET["Settings"]
MP --> APP["Application"]
NI --> UDP["Udp"]
```

*Source: [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h), [protocol.h](../../../main/protocols/protocol.h), [UNRESOLVED: managed_components/78__esp-ml307/include/network_interface.h — review], [UNRESOLVED: managed_components/78__esp-ml307/include/udp.h — review], [settings.h](../../../main/settings.h), [application.h](../../../main/application.h)*
## Performance Considerations
- Reconnect scheduling uses a one-shot timer to avoid overlapping attempts and reduce CPU load.
- AES-CTR encryption is efficient for streaming; ensure nonce uniqueness per packet to maintain security.
- Sequence validation prevents unnecessary decryption work on out-of-order packets.
- Keepalive interval should balance responsiveness with network overhead; defaults are applied if not configured.

## Troubleshooting Guide
Common issues and resolutions:
- MQTT endpoint not specified: Verify "mqtt:endpoint" is set; otherwise, connection fails early.
- Connection failures: Check broker address/port, credentials, and TLS settings; inspect last error code from MQTT client.
- No hello response: Confirm publish topic and broker connectivity; verify hello message format.
- Audio channel not opening: Ensure hello was parsed successfully and UDP connect succeeds.
- Timeout errors: Inspect network stability and server responsiveness; check IsTimeout logs.
- Encryption failures: Validate AES key and nonce formats; ensure consistent nonce construction.

Error propagation:
- Errors are reported via SetError and on_network_error callback, with localized messages from Lang strings.

## Conclusion
The MQTT protocol implementation provides a robust, event-driven foundation for reliable cloud connectivity and secure audio streaming. It manages connection lifecycles, automatic reconnection, JSON-based handshakes, and encrypted UDP transport with strict sequence validation. Configuration is centralized via Settings, and integration with Application ensures safe scheduling and state coordination.

## Appendices

### Practical Examples

- Hello message (client to server):
  - Fields: type, version, transport, features, audio_params.
  - Example outline: type="hello", transport="udp", features include "mcp" and optional "aec", audio_params specify format, sample_rate, channels, frame_duration.

- Goodbye message (client to server):
  - Fields: session_id, type="goodbye".

- UDP encrypted packet format:
  - Header: type, flags, payload_len, ssrc, timestamp, sequence.
  - Body: encrypted audio payload derived from AES-CTR.

- Configuration keys (Settings "mqtt"):
  - endpoint, client_id, username, password, keepalive, publish_topic.

- Error codes and messages:
  - SERVER_NOT_FOUND, SERVER_NOT_CONNECTED, SERVER_ERROR, SERVER_TIMEOUT.
  - These are surfaced via SetError and on_network_error callback.

## References
- [mqtt_protocol.h](../../../main/protocols/mqtt_protocol.h)
- [mqtt_protocol.cc](../../../main/protocols/mqtt_protocol.cc)
- [protocol.h](../../../main/protocols/protocol.h)
- [protocol.cc](../../../main/protocols/protocol.cc)
- [UNRESOLVED: managed_components/78__esp-ml307/include/network_interface.h — review]
- [UNRESOLVED: managed_components/78__esp-ml307/include/udp.h — review]
- [settings.h](../../../main/settings.h)
- [settings.cc](../../../main/settings.cc)
- [application.h](../../../main/application.h)
- [application.cc](../../../main/application.cc)
- [UNRESOLVED: main/assets/lang_config.h — review]
