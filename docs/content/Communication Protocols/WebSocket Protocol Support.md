# WebSocket Protocol Support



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
This document explains the WebSocket protocol implementation for real-time bidirectional communication in the embedded firmware. It covers connection establishment and handshake, message framing for binary audio and text JSON, event-driven architecture with connection and message callbacks, configuration options for endpoints and authentication, and practical guidance for integrating with mobile and web clients for remote device control and monitoring.

## Project Structure
The WebSocket support is implemented as a protocol plugin layered over a generic Protocol interface. The implementation relies on:
- A Protocol base class defining the contract for audio streaming and JSON messaging
- A WebsocketProtocol subclass implementing WebSocket-specific behavior
- A Settings abstraction for persistent configuration storage
- OTA logic that updates WebSocket endpoint configuration from remote commands
- Board/network interfaces exposing WebSocket creation and lifecycle hooks

```mermaid
graph TB
subgraph "Protocols Layer"
P["Protocol (interface)"]
W["WebsocketProtocol"]
end
subgraph "Networking"
B["Board (network factory)"]
WS["WebSocket (external)"]
end
subgraph "Config"
S["Settings (NVS)"]
O["OTA (remote config)"]
end
subgraph "App"
A["Application"]
end
P --> W
W --> WS
W --> S
O --> S
B --> WS
A --> W
```

*Source: [protocol.h](../../../main/protocols/protocol.h), [websocket_protocol.h](../../../main/protocols/websocket_protocol.h), [board.h](../../../main/boards/common/board.h), [settings.h](../../../main/settings.h), [ota.cc](../../../main/ota.cc), [application.h](../../../main/application.h)*
## Core Components
- Protocol: Defines the audio and JSON messaging contract, including callbacks for incoming audio packets and JSON messages, and methods to open/close the audio channel.
- WebsocketProtocol: Implements the Protocol contract over WebSocket, handling connection, authentication, handshake, binary audio framing, and JSON message parsing.
- Settings: Provides a namespace-based key-value store for persistent configuration (e.g., WebSocket URL, token, version).
- OTA: Receives remote configuration updates and writes them to Settings under the “websocket” namespace.
- Board: Supplies the WebSocket instance via a network factory method and exposes network events.

Key responsibilities:
- Connection lifecycle: create WebSocket, set headers, connect, send hello, await server hello, notify open
- Audio streaming: serialize frames according to negotiated version, send as binary frames
- Text messaging: send/receive JSON messages, parse server hello and update runtime parameters
- Error handling: track errors, timeouts, and disconnections; trigger callbacks

## Architecture Overview
The WebSocket protocol integrates with the application’s event-driven architecture. The Application manages device state and schedules protocol operations. The Protocol interface decouples transport from application logic, enabling pluggable transports like WebSocket and MQTT.

```mermaid
sequenceDiagram
participant App as "Application"
participant Proto as "Protocol (WebsocketProtocol)"
participant Net as "WebSocket"
participant Srv as "Server"
App->>Proto : OpenAudioChannel()
Proto->>Net : CreateWebSocket()
Proto->>Net : SetHeader("Authorization", token)
Proto->>Net : SetHeader("Protocol-Version", version)
Proto->>Net : SetHeader("Device-Id", mac)
Proto->>Net : SetHeader("Client-Id", uuid)
Proto->>Net : Connect(url)
Proto->>Net : Send(hello JSON)
Net-->>Proto : OnData(JSON "hello")
Proto->>Proto : ParseServerHello()
Proto-->>App : OnAudioChannelOpened()
App->>Proto : SendAudio(packet)
Proto->>Net : Send(binary frame)
Net-->>Proto : OnData(binary or JSON)
Proto-->>App : OnIncomingAudio()/OnIncomingJson()
Net-->>Proto : OnDisconnected()
Proto-->>App : OnAudioChannelClosed()
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [protocol.h](../../../main/protocols/protocol.h), [application.h](../../../main/application.h)*
## Detailed Component Analysis

### WebsocketProtocol Class
Implements the Protocol interface for WebSocket transport. Manages:
- Event group signaling for handshake synchronization
- WebSocket lifecycle: creation, headers, connection, data/disconnect callbacks
- Hello exchange: constructs and sends client hello, parses server hello
- Binary audio framing: serializes frames per negotiated version
- Text messaging: sends/receives JSON, triggers callbacks

```mermaid
classDiagram
class Protocol {
+OnIncomingAudio(cb)
+OnIncomingJson(cb)
+OnAudioChannelOpened(cb)
+OnAudioChannelClosed(cb)
+Start() bool
+OpenAudioChannel() bool
+CloseAudioChannel(send_goodbye)
+IsAudioChannelOpened() bool
+SendAudio(packet) bool
}
class WebsocketProtocol {
-event_group_handle_
-websocket_
-version_
+Start() bool
+OpenAudioChannel() bool
+CloseAudioChannel(send_goodbye)
+IsAudioChannelOpened() bool
+SendAudio(packet) bool
-SendText(text) bool
-GetHelloMessage() string
-ParseServerHello(root)
}
Protocol <|-- WebsocketProtocol
```

*Source: [protocol.h](../../../main/protocols/protocol.h), [websocket_protocol.h](../../../main/protocols/websocket_protocol.h)*
### Connection Establishment and Handshake
- Endpoint and credentials are loaded from Settings under the “websocket” namespace.
- Headers include Authorization (with Bearer prefix if missing), Protocol-Version, Device-Id, and Client-Id.
- Connect to the configured URL; upon success, send a JSON hello describing client capabilities and audio parameters.
- Await server hello; the handshake completes when the server hello is received and parsed.

```mermaid
flowchart TD
Start(["OpenAudioChannel"]) --> LoadCfg["Load url/token/version from Settings"]
LoadCfg --> CreateWS["CreateWebSocket()"]
CreateWS --> SetHdr["SetHeaders(token, version, device-id, client-id)"]
SetHdr --> Connect["Connect(url)"]
Connect --> |Success| SendHello["Send hello JSON"]
SendHello --> AwaitHello["Wait for server hello (event)"]
AwaitHello --> Done(["OnAudioChannelOpened"])
Connect --> |Failure| Error["Set error and return false"]
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [settings.h](../../../main/settings.h)*
### Message Framing and Binary Data Handling
The implementation supports multiple binary protocol versions:
- Version 2: Fixed-width header with version, type, reserved, timestamp, payload_size followed by payload.
- Version 3: Compact header with type, reserved, payload_size followed by payload.
- Legacy: Raw audio payload sent as-is.

Serialization uses network byte order for numeric fields. Deserialization mirrors the process on receipt.

```mermaid
flowchart TD
In(["SendAudio(packet)"]) --> CheckConn{"Connected?"}
CheckConn --> |No| RetFalse["Return false"]
CheckConn --> |Yes| Ver{"version == 2?"}
Ver --> |Yes| BuildV2["Serialize BinaryProtocol2<br/>set type=0, hton fields"]
Ver --> |No| Ver3{"version == 3?"}
Ver3 --> |Yes| BuildV3["Serialize BinaryProtocol3<br/>set type=0, hton fields"]
Ver3 --> |No| SendRaw["Send raw payload"]
BuildV2 --> WSOut["websocket_->Send(serialized, true)"]
BuildV3 --> WSOut
SendRaw --> WSOut
WSOut --> End(["Return true/false"])
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [protocol.h](../../../main/protocols/protocol.h)*
### Text Message Processing and Event Types
- Text frames are parsed as JSON. The implementation recognizes a “hello” type to finalize handshake and routes other JSON to the application via OnIncomingJson.
- The hello message includes transport, session_id, and audio_params to configure the runtime.

```mermaid
sequenceDiagram
participant WS as "WebSocket"
participant WP as "WebsocketProtocol"
participant App as "Application"
WS-->>WP : OnData(text, len, false)
WP->>WP : cJSON_Parse(text)
WP->>WP : type == "hello"?
alt hello
WP->>WP : ParseServerHello()
else other
WP-->>App : OnIncomingJson(root)
end
WP->>WP : cJSON_Delete(root)
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)*
### Event-Driven Architecture and Callbacks
- Connection callbacks: OnAudioChannelOpened, OnAudioChannelClosed, OnConnected, OnDisconnected, OnNetworkError.
- Message callbacks: OnIncomingAudio for binary audio packets, OnIncomingJson for text JSON.
- The Protocol base class stores function pointers for these callbacks and provides helpers to set error and detect timeouts.

```mermaid
classDiagram
class Protocol {
-on_incoming_json_
-on_incoming_audio_
-on_audio_channel_opened_
-on_audio_channel_closed_
-on_network_error_
-on_connected_
-on_disconnected_
+OnIncomingJson(cb)
+OnIncomingAudio(cb)
+OnAudioChannelOpened(cb)
+OnAudioChannelClosed(cb)
+OnNetworkError(cb)
+OnConnected(cb)
+OnDisconnected(cb)
}
class WebsocketProtocol {
+OpenAudioChannel()
+SendAudio()
+SendText()
}
Protocol <|-- WebsocketProtocol
```

*Source: [protocol.h](../../../main/protocols/protocol.h), [websocket_protocol.h](../../../main/protocols/websocket_protocol.h)*
### Automatic Reconnection Strategies
- The current implementation does not implement automatic reconnection within WebsocketProtocol. Disconnection triggers OnAudioChannelClosed; higher-level components (e.g., Application) can manage retry policies.
- Recommendations:
  - Track last_incoming_time_ to detect idle disconnects
  - Implement exponential backoff on reconnect attempts
  - Re-send hello after reconnect to re-establish session
  - Use OnNetworkError to surface transient failures

Note: These are implementation recommendations derived from observed callback patterns and timeout helpers.

### Configuration Options
- Namespace: “websocket”
- Keys:
  - url: WebSocket endpoint URI
  - token: Authentication token; if no space present, “Bearer ” is prepended automatically
  - version: Protocol version for binary framing (2 or 3); defaults to 1 if unset
- OTA updates: Remote configuration pushes JSON containing websocket settings; OTA writes them to Settings.

```mermaid
flowchart TD
OTA["OTA receives JSON"] --> HasWS{"Has 'websocket' object?"}
HasWS --> |Yes| Write["Write keys to Settings('websocket')"]
HasWS --> |No| Log["Log 'No websocket section'"]
Write --> Done["Ready for next OpenAudioChannel()"]
```

*Source: [ota.cc](../../../main/ota.cc), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)*
### Heartbeat and Liveness
- No explicit heartbeat mechanism is implemented in the WebSocket protocol layer.
- Recommendation: Implement periodic ping/pong or application-level keepalive messages to maintain liveness and detect stale connections.


### Examples of Message Formats and Event Types
- Client hello (text JSON):
  - Fields: type, version, features, transport, audio_params
  - Example fields: transport=websocket, audio_params.format=opus, audio_params.sample_rate, audio_params.channels, audio_params.frame_duration
- Server hello (text JSON):
  - Fields: transport, session_id, audio_params (sample_rate, frame_duration)
- Binary audio frames:
  - Version 2: header with version, type, reserved, timestamp, payload_size
  - Version 3: header with type, reserved, payload_size
  - Legacy: raw payload

### Real-Time Interaction Patterns
- Interactive control scenarios:
  - Start/stop listening: send JSON control messages via Protocol.SendStartListening/SendStopListening
  - MCP messages: Protocol.SendMcpMessage for device-specific commands
  - Wake word detection: Protocol.SendWakeWordDetected
  - Abort speaking: Protocol.SendAbortSpeaking
- The Protocol interface defines these methods; WebsocketProtocol inherits them and can forward to the WebSocket transport as appropriate.

### Integration Patterns with Mobile/Web Clients
- Mobile apps and web dashboards can connect to the same WebSocket endpoint and exchange JSON control messages.
- Use the “transport” field in hello to indicate WebSocket and negotiate audio parameters.
- Maintain session_id for session continuity across reconnects.


## Dependency Analysis
- WebsocketProtocol depends on:
  - Protocol interface for the contract
  - Settings for configuration
  - Board for WebSocket creation
  - cJSON for JSON parsing
  - FreeRTOS event groups for handshake synchronization
- OTA updates Settings used by WebsocketProtocol
- Application coordinates protocol lifecycle and scheduling

```mermaid
graph LR
WP["WebsocketProtocol"] --> P["Protocol"]
WP --> S["Settings"]
WP --> B["Board"]
WP --> CJ["cJSON"]
WP --> RTOS["EventGroups"]
O["OTA"] --> S
A["Application"] --> WP
```

*Source: [websocket_protocol.h](../../../main/protocols/websocket_protocol.h), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [board.h](../../../main/boards/common/board.h), [ota.cc](../../../main/ota.cc), [application.h](../../../main/application.h)*
## Performance Considerations
- Latency:
  - Prefer minimal JSON overhead in control messages
  - Use binary framing for audio to reduce CPU overhead
- Throughput:
  - Tune audio_params.frame_duration to balance latency and bandwidth
  - Ensure network buffers and MTU alignment for efficient binary transmission
- Power and connectivity:
  - Use Application-level power-save modes compatible with long-lived connections
  - Implement keepalive to prevent NAT/session timeouts


## Troubleshooting Guide
Common issues and diagnostics:
- Connection fails:
  - Verify url and token in Settings
  - Check network availability and firewall rules
  - Inspect GetLastError() and logs
- Handshake timeout:
  - Confirm server responds with hello within the 10-second window
  - Validate Authorization header and Protocol-Version
- Audio not received:
  - Ensure server hello included audio_params with compatible sample_rate/frame_duration
  - Confirm binary protocol version matches server expectations
- Disconnection:
  - Implement Application-level reconnection with backoff
  - Re-send hello after reconnect

## Conclusion
The WebSocket protocol implementation provides a robust foundation for real-time bidirectional communication, with clear separation of concerns via the Protocol interface. It supports configurable endpoints and authentication, structured JSON messaging, and flexible binary audio framing. Extending automatic reconnection and heartbeat mechanisms would further improve resilience for production deployments.

## Appendices

### Configuration Reference
- Namespace: websocket
- Keys:
  - url: string
  - token: string (Bearer prefix added automatically if absent)
  - version: integer (2 or 3)

## References
- [websocket_protocol.h](../../../main/protocols/websocket_protocol.h)
- [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)
- [protocol.h](../../../main/protocols/protocol.h)
- [settings.h](../../../main/settings.h)
- [ota.cc](../../../main/ota.cc)
- [board.h](../../../main/boards/common/board.h)
- [application.h](../../../main/application.h)
