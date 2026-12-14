# Communication Layer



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
This document describes the communication layer responsible for real-time data exchange between the mobile interface and embedded devices. It covers:
- HTTP request utilities and WebSocket connections used for streaming audio and control messages
- Blufi-based Wi-Fi configuration for device provisioning
- Request/response patterns, error handling, and retry strategies
- Integration with embedded device APIs, data serialization formats, and real-time event handling
- Guidance for implementing custom API endpoints, handling connection failures, and optimizing network performance
- Security considerations and debugging techniques for network-related issues

## Project Structure
The communication layer is implemented in two primary areas:
- Embedded protocols: WebSocket audio streaming and generic protocol abstractions
- Device provisioning: Blufi-based Wi-Fi configuration with BLE transport

```mermaid
graph TB
subgraph "Embedded Protocols"
P["Protocol (base)"]
WS["WebsocketProtocol"]
end
subgraph "Device Provisioning"
B["Blufi"]
end
subgraph "External Systems"
S["Server"]
M["Mobile App"]
end
M --> |"HTTP/WebSocket"| S
S --> |"WebSocket"| WS
WS --> |"Audio/JSON"| S
B --> |"BLE + Wi-Fi"| M
```

*Source: [websocket_protocol.h](../../../main/protocols/websocket_protocol.h), [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [protocol.h](../../../main/protocols/protocol.h), [blufi.h](../../../main/boards/common/blufi.h), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
## Core Components
- Protocol base class: Defines the contract for audio streaming and control messages, including callbacks for incoming audio/json, channel open/close events, and network errors.
- WebsocketProtocol: Implements WebSocket-based audio streaming with support for multiple binary protocol versions, JSON control messages, and server hello handshake.
- Blufi: Implements BLE-based Wi-Fi provisioning, including BLE callbacks, DH/AES-based security, Wi-Fi scanning, and connection management.

Key responsibilities:
- Audio streaming: Encodes audio packets according to negotiated protocol version and sends via WebSocket
- Control plane: Sends JSON messages for listening state, MCP commands, abort speaking, and wake word detection
- Provisioning: Manages BLE advertisement, pairing, Wi-Fi credentials exchange, and connection verification

## Architecture Overview
The communication layer integrates three major flows:
- Real-time audio streaming over WebSocket with server hello negotiation and binary protocol framing
- Control plane messaging via JSON over WebSocket
- BLE-based Wi-Fi provisioning for device configuration

```mermaid
sequenceDiagram
participant Mobile as "Mobile App"
participant WS as "WebsocketProtocol"
participant Server as "Server"
Mobile->>WS : "OpenAudioChannel()"
WS->>Server : "CONNECT websocket"
WS->>Server : "Send hello (features, audio_params)"
Server-->>WS : "Server hello (session_id, audio_params)"
WS-->>Mobile : "OnAudioChannelOpened"
loop "Streaming"
Mobile->>WS : "SendAudio(packet)"
WS->>Server : "Send binary audio frame"
Server-->>WS : "Incoming audio frames"
WS-->>Mobile : "OnIncomingAudio(packet)"
end
Mobile->>WS : "SendStopListening()/SendAbortSpeaking()"
WS->>Server : "Send JSON control message"
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [protocol.cc](../../../main/protocols/protocol.cc)*
## Detailed Component Analysis

### Protocol Base Class
The Protocol base class defines the common interface for communication protocols:
- Audio streaming: OnIncomingAudio, OnIncomingJson, SendAudio
- Control messages: SendStartListening, SendStopListening, SendAbortSpeaking, SendMcpMessage, SendWakeWordDetected
- Lifecycle: OpenAudioChannel, CloseAudioChannel, IsAudioChannelOpened
- Error handling: OnNetworkError, SetError, IsTimeout

```mermaid
classDiagram
class Protocol {
+int server_sample_rate()
+int server_frame_duration()
+string session_id()
+OnIncomingAudio(callback)
+OnIncomingJson(callback)
+OnAudioChannelOpened(callback)
+OnAudioChannelClosed(callback)
+OnNetworkError(callback)
+OnConnected(callback)
+OnDisconnected(callback)
+Start() bool
+OpenAudioChannel() bool
+CloseAudioChannel(send_goodbye) void
+IsAudioChannelOpened() bool
+SendAudio(packet) bool
+SendWakeWordDetected(wake_word) void
+SendStartListening(mode) void
+SendStopListening() void
+SendAbortSpeaking(reason) void
+SendMcpMessage(payload) void
#SendText(text) bool
#SetError(message) void
#IsTimeout() bool
}
class WebsocketProtocol {
+Start() bool
+OpenAudioChannel() bool
+CloseAudioChannel(send_goodbye) void
+IsAudioChannelOpened() bool
+SendAudio(packet) bool
+SendText(text) bool
-ParseServerHello(root) void
-GetHelloMessage() string
}
Protocol <|-- WebsocketProtocol
```

*Source: [protocol.h](../../../main/protocols/protocol.h), [websocket_protocol.h](../../../main/protocols/websocket_protocol.h)*
### WebsocketProtocol
WebsocketProtocol implements:
- Channel lifecycle: Connects to server, sets headers (Authorization, Protocol-Version, Device-Id, Client-Id), and waits for server hello
- Binary protocol framing: Supports versions 2 and 3 with appropriate field conversions and payload sizes
- JSON control plane: Parses server hello, forwards JSON messages to registered callbacks
- Event handling: OnData for incoming audio and JSON, OnDisconnected for closure notifications

```mermaid
sequenceDiagram
participant App as "Application"
participant WS as "WebsocketProtocol"
participant Net as "Network"
participant Server as "Server"
App->>WS : "OpenAudioChannel()"
WS->>Net : "CreateWebSocket(1)"
WS->>Net : "SetHeaders(...)"
WS->>Server : "Connect(url)"
WS->>Server : "Send hello"
Server-->>WS : "Server hello"
WS-->>App : "OnAudioChannelOpened"
loop "Audio Stream"
App->>WS : "SendAudio(packet)"
WS->>Server : "Send binary frame"
Server-->>WS : "Incoming audio"
WS-->>App : "OnIncomingAudio"
end
App->>WS : "CloseAudioChannel()"
WS->>Server : "Disconnect"
WS-->>App : "OnAudioChannelClosed"
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [websocket_protocol.h](../../../main/protocols/websocket_protocol.h)*
### Blufi Wi-Fi Provisioning
Blufi manages BLE-based Wi-Fi provisioning:
- Initialization: Initializes BLE controller/host, registers callbacks, starts advertisement
- Security: Performs DH key exchange and AES-CFB encryption for secure data transfer
- Wi-Fi scanning: Dedicated scan to collect AP list; sorts by RSSI and limits number of entries
- Connection: Applies received credentials, connects to AP, verifies IP acquisition, reports status
- Lifecycle: Handles BLE connect/disconnect, deinitialization, and restart after successful provisioning

```mermaid
flowchart TD
Start(["Init Blufi"]) --> Scan["Start WiFi Scan"]
Scan --> Adv["Start BLE Advertisement"]
Adv --> Connect["BLE Client Connects"]
Connect --> DH["DH Negotiation + AES Setup"]
DH --> ListReq{"Client Requests AP List?"}
ListReq --> |Yes| SendList["Sort by RSSI<br/>Limit Entries<br/>Send WiFi List"]
ListReq --> |No| StatusReq{"Client Requests Status?"}
StatusReq --> |Yes| Report["Report Current Status"]
StatusReq --> |No| Credentials{"Received SSID/Password?"}
Credentials --> |Yes| Apply["Apply Credentials<br/>Connect to AP"]
Credentials --> |No| Disconnect["BLE Disconnect"]
Apply --> Verify{"Got IP?"}
Verify --> |Yes| ReportOK["Report Success<br/>Send Custom Data<br/>Restart"]
Verify --> |No| ReportFail["Report Failure"]
Disconnect --> Deinit["Deinitialize if needed"]
ReportOK --> End(["Done"])
ReportFail --> End
Deinit --> End
```

*Source: [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
## Dependency Analysis
- WebsocketProtocol depends on:
  - Protocol base for callbacks and shared error handling
  - Network abstraction for WebSocket creation and connectivity
  - cJSON for JSON parsing and serialization
  - Settings/SystemInfo for configuration and identity
- Blufi depends on:
  - ESP-IDF BLE/BLUFi APIs for BLE transport
  - mbedTLS for DH negotiation and AES encryption
  - ESP Wi-Fi APIs for scanning and connection
  - WifiManager for higher-level Wi-Fi control

```mermaid
graph LR
WS["WebsocketProtocol"] --> P["Protocol"]
WS --> CJSON["cJSON"]
WS --> Settings["Settings/SystemInfo"]
WS --> Net["Network (WebSocket)"]
B["Blufi"] --> BLE["ESP BLE/BLUFi"]
B --> TLS["mbedTLS"]
B --> WiFi["ESP Wi-Fi"]
B --> WM["WifiManager"]
```

*Source: [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc), [blufi.cpp](../../../main/boards/common/blufi.cpp)*
## Performance Considerations
- WebSocket binary framing:
  - Version 2 and 3 introduce fixed-size headers and payload sizing; ensure alignment with server expectations to avoid retransmissions
  - Prefer version 3 for reduced header overhead when supported
- Audio streaming:
  - Tune frame duration and sample rate to balance latency and bandwidth
  - Monitor channel timeout to detect stalled streams proactively
- Blufi provisioning:
  - Limit AP list size during transmission to reduce BLE congestion
  - Use dedicated scan to pre-collect APs and avoid blocking during client requests
- Retry and backoff:
  - Implement exponential backoff for WebSocket reconnect attempts
  - Validate server hello receipt before considering channel ready


## Troubleshooting Guide
Common issues and resolutions:
- WebSocket connection fails:
  - Verify Authorization header and Protocol-Version headers
  - Confirm server URL and network connectivity
  - Check server hello timeout and event signaling
- Audio stream stalls:
  - Inspect channel timeout logic and last incoming time updates
  - Validate binary protocol version and payload sizes
- Blufi provisioning timeouts:
  - Ensure BLE is advertising and client can connect
  - Confirm Wi-Fi scan completion before sending AP list
  - Check DHCP acquisition and IP availability before reporting success
- Security errors:
  - Validate DH parameter handling and AES context initialization
  - Ensure checksum and IV handling are consistent across endpoints

## Conclusion
The communication layer combines a robust WebSocket-based audio streaming protocol with a secure Blufi-based Wi-Fi provisioning mechanism. The Protocol base class provides a consistent interface for control and audio data, while WebsocketProtocol and Blufi implement concrete transports. Proper error handling, timeouts, and security measures ensure reliable operation in embedded environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Implementing Custom API Endpoints
- Extend Protocol callbacks to handle new JSON message types
- Add new Send* methods for custom control messages
- Integrate with WebsocketProtocol’s SendText to emit structured JSON payloads
- Ensure server-side handlers mirror the message schema and maintain backward compatibility

### Security Considerations
- Use TLS-enabled WebSocket connections when possible
- Validate server certificates and enforce strict hostname verification
- Protect sensitive headers (Authorization) and avoid logging raw credentials
- For Blufi, ensure DH parameters and AES contexts are properly initialized and cleaned up

## References
- [websocket_protocol.h](../../../main/protocols/websocket_protocol.h)
- [websocket_protocol.cc](../../../main/protocols/websocket_protocol.cc)
- [protocol.h](../../../main/protocols/protocol.h)
- [protocol.cc](../../../main/protocols/protocol.cc)
- [blufi.h](../../../main/boards/common/blufi.h)
- [blufi.cpp](../../../main/boards/common/blufi.cpp)
