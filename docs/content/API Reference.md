# API Reference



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
This document provides comprehensive API documentation for:
- Embedded firmware interfaces implementing the Model Context Protocol (MCP) for tool invocation and capability negotiation
- Mobile app APIs for device management and diary services
- MCP protocol specification and message formats
- Hardware interface definitions and configuration parameters
- Transport protocols used by the device (WebSocket and MQTT) for audio streaming and control messages
- Security headers, rate limiting considerations, and performance optimization recommendations

It targets firmware engineers, mobile app developers, and integrators who need to implement clients, servers, or middleware that communicate with the embedded device.

## Project Structure
The repository organizes APIs and protocols across three primary areas:
- Embedded firmware APIs: MCP server, transport protocols, settings, and system info
- Mobile app APIs: HTTP endpoints and request utilities
- Hardware configuration: board-specific constants and JSON metadata

```mermaid
graph TB
subgraph "Embedded Firmware"
MCP["MCP Server<br/>mcp_server.h/.cc"]
WS["WebSocket Protocol<br/>websocket_protocol.h/.cc"]
MQTT["MQTT Protocol<br/>mqtt_protocol.h/.cc"]
SET["Settings<br/>settings.h/.cc"]
SYS["System Info<br/>system_info.h/.cc"]
CFG["Board Config<br/>config.h/.json"]
end
subgraph "Mobile App"
DEV["Device Services<br/>device.js"]
DIARY["Diary Services<br/>diary.js"]
REQ["HTTP Request Utility<br/>request.js"]
BLUFI["BluFi Utilities<br/>blufi.js"]
end
DEV --> REQ
DIARY --> REQ
MCP --> WS
MCP --> MQTT
WS --> REQ
MQTT --> REQ
SET --> MCP
SYS --> WS
SYS --> MQTT
CFG --> MCP
```

*Source: [mcp_server.h](../../main/mcp_server.h), [websocket_protocol.h](../../main/protocols/websocket_protocol.h), [mqtt_protocol.h](../../main/protocols/mqtt_protocol.h), [settings.h](../../main/settings.h), [system_info.h](../../main/system_info.h), [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review], [config.json](../../main/boards/puppy/config.json), [UNRESOLVED: docs/xiaolu-mini/services/device.js — review], [UNRESOLVED: docs/xiaolu-mini/services/diary.js — review], [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review], [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review]*
## Core Components
This section documents the primary APIs and protocols used by the embedded firmware and mobile app.

- MCP Server
  - Purpose: Implements the Model Context Protocol for tool discovery and invocation
  - Capabilities: Tool listing, tool execution, capability negotiation, JSON-RPC 2.0 transport
  - Key methods: initialize, tools/list, tools/call
  - Payload size limits and pagination via nextCursor for tool lists
  - Audience annotations for user-only tools

- Transport Protocols
  - WebSocket Protocol
    - Audio transport: binary frames with optional versioning
    - Text frames: JSON hello handshake, feature flags, audio parameters
    - Headers: Authorization (Bearer), Protocol-Version, Device-Id, Client-Id
  - MQTT Protocol
    - Audio transport: UDP with AES-CTR encryption negotiated via MQTT hello
    - Text frames: JSON hello/goodbye, feature flags, audio parameters
    - Reconnection and keepalive intervals

- Mobile App HTTP APIs
  - Device services: bind, unbind, list, status
  - Diary services: list by date or date range
  - Request utility: unified HTTP client with token propagation and error handling

- Configuration and Hardware Interfaces
  - Settings: key-value storage backed by NVS
  - System Info: device identifiers, memory, OTA app info
  - Board Config: audio sampling rates, I2S pins, camera pins, display pins, XGO UART, IMU I2C, task intervals

## Architecture Overview
The embedded firmware exposes an MCP server that discovers and executes device tools. Clients can connect via WebSocket or MQTT for audio streaming and control messages. The mobile app communicates with backend HTTP endpoints and uses a shared request utility for authentication and error handling.

```mermaid
sequenceDiagram
participant Client as "Client App"
participant WS as "WebSocket Protocol"
participant MQTT as "MQTT Protocol"
participant MCP as "MCP Server"
Client->>MCP : "initialize" (JSON-RPC)
MCP-->>Client : "initialize" response with capabilities
Client->>MCP : "tools/list" (optional withUserTools, cursor)
MCP-->>Client : "tools/list" result (nextCursor if truncated)
Client->>MCP : "tools/call" (name, arguments)
MCP-->>Client : "tools/call" result (content array)
Client->>WS : "hello" (text JSON)
WS-->>Client : "hello" (server ack)
Client->>WS : "binary audio frames"
Client->>MQTT : "hello" (text JSON)
MQTT-->>Client : "hello" (server ack with UDP params)
Client->>MQTT : "encrypted UDP audio packets"
```

*Source: [mcp_server.cc](../../main/mcp_server.cc), [websocket_protocol.cc](../../main/protocols/websocket_protocol.cc), [mqtt_protocol.cc](../../main/protocols/mqtt_protocol.cc)*
## Detailed Component Analysis

### MCP Server API
The MCP server implements JSON-RPC 2.0 over text frames and supports:
- initialize: returns protocol version, server info, and capabilities
- tools/list: paginated tool listing with nextCursor
- tools/call: invokes a named tool with validated arguments

```mermaid
classDiagram
class Property {
+string name
+PropertyType type
+bool has_default_value
+bool has_range
+int min_value
+int max_value
+to_json() string
}
class PropertyList {
+AddProperty(property)
+operator[](name) Property
+GetRequired() vector<string>
+to_json() string
}
class McpTool {
+string name
+string description
+PropertyList properties
+bool user_only
+to_json() string
+Call(properties) string
}
class McpServer {
+AddCommonTools()
+AddUserOnlyTools()
+AddTool(...)
+ParseMessage(json)
+ParseMessage(message)
+ReplyResult(id, result)
+ReplyError(id, message)
+GetToolsList(id, cursor, withUserTools)
+DoToolCall(id, tool_name, tool_arguments)
}
McpServer --> McpTool : "manages"
McpTool --> PropertyList : "uses"
PropertyList --> Property : "contains"
```

*Source: [mcp_server.h](../../main/mcp_server.h), [mcp_server.h](../../main/mcp_server.h), [mcp_server.h](../../main/mcp_server.h)*
Key behaviors:
- Tools are validated against Property definitions, including type checks and integer range enforcement
- Tool results are returned as JSON with a content array containing either text or image blocks
- User-only tools are annotated to restrict visibility to human users

Example usage patterns:
- Discovery: call tools/list to enumerate tools and paginate with nextCursor
- Invocation: call tools/call with required arguments; handle errors and content responses

### Transport Protocols

#### WebSocket Protocol
- Audio channel opening:
  - Connects to configured URL with headers including Authorization, Protocol-Version, Device-Id, Client-Id
  - Sends a hello message describing features, transport, and audio parameters
  - Waits for server hello acknowledgment
- Audio streaming:
  - Supports binary protocol versions with fixed headers and encrypted payloads
  - Emits incoming audio packets to registered handlers
- Channel lifecycle:
  - OpenAudioChannel, SendAudio, CloseAudioChannel, IsAudioChannelOpened

```mermaid
sequenceDiagram
participant Dev as "Device"
participant WS as "WebSocket"
participant App as "Application"
Dev->>WS : "Connect(url)"
Dev->>WS : "SetHeader(Authorization, Protocol-Version, Device-Id, Client-Id)"
Dev->>WS : "Send(hello)"
WS-->>Dev : "OnData(hello)"
Dev->>App : "on_audio_channel_opened()"
Dev->>WS : "Send(binary audio frames)"
WS-->>Dev : "OnData(incoming audio)"
Dev->>App : "on_incoming_audio_(packet)"
```

*Source: [websocket_protocol.cc](../../main/protocols/websocket_protocol.cc), [websocket_protocol.cc](../../main/protocols/websocket_protocol.cc)*
Headers and features:
- Authorization: Bearer token support
- Protocol-Version: numeric version selection
- Device-Id: MAC address
- Client-Id: device UUID
- Features: aec, mcp
- Audio params: opus, sample_rate, channels, frame_duration

#### MQTT Protocol
- Audio channel opening:
  - Establishes MQTT connection with credentials and keepalive
  - Sends hello message requesting UDP audio channel
  - Parses server hello for UDP server/port, AES key/nonce, session_id
- Audio streaming:
  - Encrypts OPUS frames using AES-CTR with per-packet nonce
  - Receives decrypted audio via UDP with sequence validation
- Channel lifecycle:
  - StartMqttClient, OpenAudioChannel, SendAudio, CloseAudioChannel

```mermaid
sequenceDiagram
participant Dev as "Device"
participant MQTT as "MQTT Broker"
participant UDP as "UDP Server"
Dev->>MQTT : "Connect(endpoint, credentials)"
Dev->>MQTT : "Publish(hello)"
MQTT-->>Dev : "OnMessage(hello with udp, key, nonce)"
Dev->>UDP : "Connect(server, port)"
Dev->>UDP : "Send(encrypted audio)"
UDP-->>Dev : "OnMessage(decrypted audio)"
Dev->>MQTT : "Publish(goodbye) on close"
```

*Source: [mqtt_protocol.cc](../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../main/protocols/mqtt_protocol.cc), [mqtt_protocol.cc](../../main/protocols/mqtt_protocol.cc)*
Security and reliability:
- AES-CTR encryption with per-packet nonce
- Sequence number validation to detect gaps
- Reconnect timer and keepalive intervals

### Mobile App HTTP APIs
The mobile app uses a unified request utility to communicate with backend services. It attaches tokens via both token and Authorization headers and handles standardized response codes.

Endpoints:
- Device services
  - POST /device/bind: binds device using activationCode and deviceType
  - POST /device/unbind: unbinds device by deviceId
  - GET /device/list: lists user devices
  - POST /device/status: queries device online status via MQTT gateway
- Diary services
  - GET /diary/user/list: lists user diaries, optionally filtered by date or date range

Request utility:
- Adds Content-Type: application/json
- Propagates token and Authorization headers
- Handles 401 by clearing stored tokens and prompting re-login
- Toasts user-friendly messages for failures

```mermaid
flowchart TD
Start(["Call API"]) --> BuildReq["Build request with headers"]
BuildReq --> Send["Send HTTP request"]
Send --> Resp{"Response status"}
Resp --> |200 & code==0| Success["Resolve with data"]
Resp --> |200 & code==401| ClearToken["Remove token & userInfo<br/>Show 'login expired'"]
Resp --> |Other 200| ToastErr["Show error message"]
Resp --> |Non-200| NetErr["Show 'network error'"]
ClearToken --> End(["End"])
Success --> End
ToastErr --> End
NetErr --> End
```

*Source: [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review]*
### Configuration Parameters and Hardware Interfaces
- Settings
  - Namespace-based NVS storage with typed getters/setters
  - Keys include websocket/mqtt configurations, asset download URLs
- System Info
  - Flash size, heap statistics, MAC address, chip model, user agent, task CPU usage
- Board Config (LuLu ESP32S3)
  - Audio sampling rates, I2S pin assignments, camera pin assignments, display pin assignments
  - XGO UART pins, laser control pin, IMU I2C pins, task intervals

## Dependency Analysis
The MCP server depends on board hardware abstractions and application scheduling for tool execution. Transport protocols depend on network interfaces and settings. The mobile app depends on the request utility and service modules.

```mermaid
graph LR
MCP["MCP Server"] --> APP["Application"]
MCP --> BRD["Board"]
MCP --> DISP["Display/LVGL"]
MCP --> AUD["Audio Codec"]
MCP --> CAM["Camera"]
WS["WebSocket Protocol"] --> NET["Network"]
MQTT["MQTT Protocol"] --> NET
WS --> SYS["System Info"]
MQTT --> SYS
DEV["Device Services"] --> REQ["Request Utility"]
DIARY["Diary Services"] --> REQ
```

*Source: [mcp_server.cc](../../main/mcp_server.cc), [websocket_protocol.cc](../../main/protocols/websocket_protocol.cc), [mqtt_protocol.cc](../../main/protocols/mqtt_protocol.cc), [UNRESOLVED: docs/xiaolu-mini/services/device.js — review], [UNRESOLVED: docs/xiaolu-mini/services/diary.js — review], [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review]*
## Performance Considerations
- MCP tool listing is paginated with nextCursor to respect payload size limits; clients should iterate using cursors
- WebSocket binary protocol versions optimize framing; choose appropriate version based on server support
- MQTT audio encryption adds overhead; ensure adequate bandwidth and consider frame duration tuning
- Settings writes are committed lazily; batch updates to minimize NVS writes
- Heap and task profiling utilities help identify bottlenecks during development


## Troubleshooting Guide
- Authentication failures
  - Mobile app receives 401: clears token and prompts re-login
  - WebSocket/MQTT: check Authorization header format and token validity
- Connection timeouts
  - WebSocket hello timeout indicates missing server hello; verify URL and headers
  - MQTT disconnect triggers reconnect timer; ensure endpoint and credentials
- Audio channel issues
  - WebSocket: verify binary protocol version and payload sizes
  - MQTT: confirm UDP connectivity, AES key/nonce correctness, and sequence validation
- Tool invocation errors
  - Missing or invalid arguments cause tool call errors; validate Property types and ranges
  - User-only tools are hidden from AI audiences; ensure correct audience flagging

## Conclusion
This API reference consolidates the embedded firmware’s MCP server, transport protocols, and the mobile app’s HTTP services. By adhering to the documented schemas, headers, and operational patterns, integrators can implement robust clients that discover tools, invoke actions, and stream audio reliably over WebSocket or MQTT.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### MCP Protocol Specification
- JSON-RPC 2.0 over text frames
- Methods
  - initialize: returns protocolVersion, capabilities, serverInfo
  - tools/list: returns tools array and optional nextCursor
  - tools/call: returns content array with text or image blocks
- Error handling
  - ReplyError with message for malformed requests or unsupported methods
  - Validation errors for missing or invalid arguments

### Transport Message Formats

#### WebSocket Hello and Audio Frames
- Hello fields: type, version, features, transport, audio_params
- Audio frames: binary with version-dependent headers

#### MQTT Hello and Audio Packets
- Hello fields: type, version, transport, features, audio_params, udp (server, port, key, nonce)
- Audio packets: encrypted with AES-CTR, per-packet nonce, sequence validation

### Mobile App API Definitions
- Device endpoints
  - POST /device/bind: activationCode, deviceType
  - POST /device/unbind: deviceId
  - GET /device/list
  - POST /device/status
- Diary endpoints
  - GET /diary/user/list?date=yyyy-MM-dd
  - GET /diary/user/list?startDate=yyyy-MM-dd&endDate=yyyy-MM-dd
- Request behavior
  - Token propagation via token and Authorization headers
  - Standardized error handling and user feedback

### Configuration and Hardware Constants
- Settings namespace keys
  - websocket: url, token, version
  - mqtt: endpoint, client_id, username, password, keepalive, publish_topic
  - assets: download_url
- System Info
  - Device identifiers, memory stats, OTA app info
- Board Config (LuLu ESP32S3)
  - Audio sampling rates, I2S pins, camera pins, display pins, XGO UART, IMU I2C, task intervals

### BluFi Provisioning Protocol (BLE)
- Service and characteristic UUIDs
- Frame types and subtypes
- Encoding/decoding utilities for UTF-8 and WiFi lists
- Frame construction helpers

## References
- [mcp_server.h](../../main/mcp_server.h)
- [mcp_server.cc](../../main/mcp_server.cc)
- [websocket_protocol.h](../../main/protocols/websocket_protocol.h)
- [websocket_protocol.cc](../../main/protocols/websocket_protocol.cc)
- [mqtt_protocol.h](../../main/protocols/mqtt_protocol.h)
- [mqtt_protocol.cc](../../main/protocols/mqtt_protocol.cc)
- [UNRESOLVED: docs/xiaolu-mini/services/device.js — review]
- [UNRESOLVED: docs/xiaolu-mini/services/diary.js — review]
- [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review]
- [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review]
- [settings.h](../../main/settings.h)
- [settings.cc](../../main/settings.cc)
- [system_info.h](../../main/system_info.h)
- [system_info.cc](../../main/system_info.cc)
- [UNRESOLVED: main/boards/lulu-esp32s3/config.h — review]
- [config.json](../../main/boards/puppy/config.json)
