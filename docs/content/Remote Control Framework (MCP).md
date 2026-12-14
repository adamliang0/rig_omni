# Remote Control Framework (MCP)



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
This document describes the Machine Control Protocol (MCP) framework used to enable secure, extensible remote control of embedded devices. The framework supports:
- Secure command execution via JSON-RPC 2.0 over WebSocket/MQTT transport
- Dynamic tool registration for device capabilities
- Property validation and type safety for parameters
- Status reporting and image content encoding
- Concurrency handling with a main-thread scheduler
- Extensibility for custom tools and integration with external systems

The MCP server exposes a standardized interface for clients to discover tools, invoke commands, and receive structured responses, while the application orchestrates protocol transport and device state.

## Project Structure
The MCP implementation centers around a small set of core files:
- MCP server and tool model: mcp_server.h/.cc
- Application lifecycle and transport: application.h/.cc and main.cc
- Transport abstraction: protocol.h and websocket_protocol.h
- Board abstraction and device capabilities: board.h
- Example custom tools: press_to_talk_mcp_tool.* and lulu-esp32s3.cc

```mermaid
graph TB
subgraph "Application Layer"
APP["Application<br/>Lifecycle & Scheduling"]
PROTO["Protocol Abstraction<br/>JSON over WS/MQTT"]
end
subgraph "MCP Core"
MCP["McpServer<br/>Message Parsing"]
TOOL["McpTool<br/>Tool Registry"]
PROP["Property / PropertyList<br/>Validation"]
IMG["ImageContent<br/>Base64 Encoding"]
end
subgraph "Device Integration"
BOARD["Board<br/>Device Capabilities"]
PT["Press-to-Talk Tool<br/>Custom Extension"]
DOG["Dog Tools<br/>Custom Extension"]
end
APP --> MCP
MCP --> TOOL
TOOL --> PROP
TOOL --> IMG
MCP --> PROTO
APP --> PROTO
MCP --> BOARD
PT --> MCP
DOG --> MCP
```

*Source: [mcp_server.h](../../main/mcp_server.h), [mcp_server.cc](../../main/mcp_server.cc), [application.h](../../main/application.h), [application.cc](../../main/application.cc), [protocol.h](../../main/protocols/protocol.h), [websocket_protocol.h](../../main/protocols/websocket_protocol.h), [board.h](../../main/boards/common/board.h), [press_to_talk_mcp_tool.h](../../main/boards/common/press_to_talk_mcp_tool.h), [press_to_talk_mcp_tool.cc](../../main/boards/common/press_to_talk_mcp_tool.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]*
## Core Components
- McpServer: Central message router implementing JSON-RPC 2.0 methods initialize, tools/list, and tools/call. It validates messages, manages tool discovery, and dispatches calls to registered tools.
- McpTool: Encapsulates a callable capability with a name, description, input schema (PropertyList), and callback. Supports an “audience” annotation to hide tools from AI agents.
- Property and PropertyList: Define typed parameters with optional defaults and integer ranges. Validation occurs during argument binding.
- ImageContent: Encodes binary image data to Base64 for transport in MCP responses.
- Application: Initializes MCP tools, schedules work on the main task, and routes incoming JSON messages to McpServer.
- Protocol and WebsocketProtocol: Provide transport abstraction for JSON over WebSocket/MQTT channels.

Key behaviors:
- Tools are added during application initialization and can be extended per board.
- Argument validation rejects missing required parameters and invalid types.
- Responses are formatted as JSON-RPC 2.0 with either result or error payloads.
- Long-running operations lower task priority temporarily to reduce latency spikes.

## Architecture Overview
The MCP server integrates with the application’s event-driven architecture. Incoming JSON messages are parsed and dispatched to tool callbacks, which operate on device hardware via the Board abstraction. Responses are sent back over the configured transport.

```mermaid
sequenceDiagram
participant Client as "Client"
participant App as "Application"
participant MCP as "McpServer"
participant Tool as "McpTool"
participant Board as "Board"
Client->>App : "JSON-RPC 2.0 message"
App->>MCP : "ParseMessage(payload)"
MCP->>MCP : "Validate JSONRPC version/method"
alt "initialize"
MCP-->>App : "ReplyResult(serverInfo,capabilities)"
App-->>Client : "JSON-RPC 2.0 result"
else "tools/list"
MCP-->>App : "ReplyResult(tools[], nextCursor?)"
App-->>Client : "JSON-RPC 2.0 result"
else "tools/call"
MCP->>MCP : "Resolve tool and bind properties"
MCP->>App : "Schedule(tool.Call)"
App->>Tool : "Call(callback)"
Tool->>Board : "Access device capabilities"
Tool-->>App : "ReturnValue"
App-->>MCP : "Result"
MCP-->>App : "ReplyResult(formatted)"
App-->>Client : "JSON-RPC 2.0 result"
end
```

*Source: [application.cc](../../main/application.cc), [mcp_server.cc](../../main/mcp_server.cc), [mcp_server.cc](../../main/mcp_server.cc), [board.h](../../main/boards/common/board.h)*
## Detailed Component Analysis

### McpServer: Message Parsing and Dispatch
Responsibilities:
- Validate JSON-RPC 2.0 envelope and method presence
- Support initialize, tools/list, and tools/call
- Build tool listings with pagination and optional user-only filtering
- Bind arguments to PropertyList with strict type checks
- Enforce required parameters and integer ranges
- Serialize results to MCP-compliant response format

Concurrency:
- Uses Application::Schedule to run tool callbacks on the main task, ensuring thread safety for device operations.

Security and auditing:
- Logs errors and invalid inputs for diagnostics.
- User-only tools are annotated and can be filtered from AI-visible lists.

```mermaid
flowchart TD
Start(["ParseMessage"]) --> CheckVersion["Check jsonrpc version"]
CheckVersion --> Method["Read method"]
Method --> Branch{"Method"}
Branch --> |initialize| Init["Build serverInfo/capabilities"]
Branch --> |tools/list| List["Iterate tools with cursor<br/>Respect user-only filter<br/>Enforce payload size"]
Branch --> |tools/call| Call["Find tool by name<br/>Bind arguments<br/>Validate types/ranges"]
Call --> Schedule["Schedule tool callback on main task"]
Schedule --> Exec["Execute callback<br/>Format result/error"]
Init --> Reply["ReplyResult"]
List --> Reply
Exec --> Reply
Reply --> End(["Done"])
```

*Source: [mcp_server.cc](../../main/mcp_server.cc), [mcp_server.cc](../../main/mcp_server.cc), [mcp_server.cc](../../main/mcp_server.cc)*
### McpTool and Property Validation
- McpTool stores metadata and a callback. It serializes its input schema for discovery.
- PropertyList aggregates Property entries with:
  - Type enforcement (boolean, integer, string)
  - Optional default values
  - Integer range constraints with runtime validation
- Argument binding during tools/call ensures:
  - Required parameters are present
  - Types match declared schema
  - Integer values fall within allowed ranges

```mermaid
classDiagram
class Property {
+string name
+PropertyType type
+variant value
+bool has_default_value
+optional~int~ min_value
+optional~int~ max_value
+to_json() string
+set_value(T)
+value() T
}
class PropertyList {
+vector~Property~ properties
+AddProperty(Property)
+operator[](string) Property
+GetRequired() vector~string~
+to_json() string
}
class McpTool {
+string name
+string description
+PropertyList properties
+bool user_only
+to_json() string
+Call(PropertyList) string
}
PropertyList --> Property : "contains"
McpTool --> PropertyList : "uses"
```

*Source: [mcp_server.h](../../main/mcp_server.h), [mcp_server.h](../../main/mcp_server.h)*
### Image Content Encoding
- ImageContent wraps binary image data and encodes it to Base64 for transport.
- Responses can include either text content or image content blocks.

```mermaid
classDiagram
class ImageContent {
-string encoded_data
-string mime_type
+ImageContent(mime_type, data)
+to_json() string
-Base64Encode(data) string
}
```

*Source: [mcp_server.h](../../main/mcp_server.h)*
### Application and Transport Integration
- Application initializes MCP tools during startup and routes incoming JSON to McpServer.
- Protocol abstraction allows switching between WebSocket and MQTT transports.
- WebsocketProtocol implements JSON framing and hello negotiation.

```mermaid
sequenceDiagram
participant App as "Application"
participant Proto as "Protocol"
participant WS as "WebsocketProtocol"
participant MCP as "McpServer"
App->>Proto : "Start()"
Proto->>WS : "Start()"
WS-->>Proto : "Connected"
Proto-->>App : "OnConnected callback"
App->>MCP : "AddCommonTools/AddUserOnlyTools"
Proto->>App : "OnIncomingJson(parsed)"
App->>MCP : "ParseMessage(payload)"
MCP-->>App : "ReplyResult/ReplyError"
App->>Proto : "SendMcpMessage"
```

*Source: [application.cc](../../main/application.cc), [protocol.h](../../main/protocols/protocol.h), [websocket_protocol.h](../../main/protocols/websocket_protocol.h)*
### Tool Registration Patterns
- Common tools: Added once during application initialization.
- User-only tools: Intended for human operators, hidden from AI audiences.
- Custom tools: Registered per board in board-specific initialization.

Examples:
- Press-to-Talk tool registers a mode toggle and persists state to settings.
- Dog movement and calibration tools demonstrate multi-parameter validation and device control.

```mermaid
sequenceDiagram
participant Board as "Board/Lulu"
participant MCP as "McpServer"
participant Tool as "McpTool"
Board->>MCP : "AddTool(name, description, PropertyList, callback)"
MCP->>Tool : "Construct McpTool"
MCP-->>Board : "Registered"
Note over MCP,Tool : "Tools are serialized for discovery"
```

*Source: [press_to_talk_mcp_tool.cc](../../main/boards/common/press_to_talk_mcp_tool.cc), [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review], [mcp_server.cc](../../main/mcp_server.cc)*
## Dependency Analysis
- McpServer depends on:
  - cJSON for JSON parsing and serialization
  - Board for device capability access
  - Application for transport and scheduling
- McpTool depends on PropertyList and variant-returning callbacks.
- Application depends on Protocol implementations and McpServer.
- Transport depends on WebSocket/MQTT stacks.

```mermaid
graph LR
MCP["McpServer"] --> CJSON["cJSON"]
MCP --> BOARD["Board"]
MCP --> APP["Application"]
TOOL["McpTool"] --> PROP["Property/PropertyList"]
APP --> PROTO["Protocol"]
PROTO --> WS["WebsocketProtocol"]
```

*Source: [mcp_server.cc](../../main/mcp_server.cc), [mcp_server.h](../../main/mcp_server.h), [application.cc](../../main/application.cc), [protocol.h](../../main/protocols/protocol.h), [websocket_protocol.h](../../main/protocols/websocket_protocol.h)*
## Performance Considerations
- Payload size limiting in tools/list prevents oversized responses.
- Long-running operations temporarily lower task priority to minimize audio pipeline stalls.
- Tools are ordered to improve prompt caching effectiveness.
- Main-thread scheduling centralizes device access to avoid concurrency hazards.

Recommendations:
- Keep tool argument lists minimal and strongly typed.
- Avoid blocking operations inside tool callbacks; schedule heavy work via Application::Schedule.
- Use integer ranges to constrain unsafe inputs early.

## Troubleshooting Guide
Common issues and resolutions:
- Invalid JSON-RPC version or missing method: Verify client sends proper JSON-RPC 2.0 envelope.
- Unknown tool name: Confirm tool registration and spelling.
- Missing required arguments: Ensure all non-default properties are provided.
- Type mismatch: Align argument types with declared schema (boolean/int/string).
- Range violations: Respect integer min/max constraints.
- Payload size exceeded: Retry tools/list with nextCursor.

Operational tips:
- Use Application logs to inspect MCP traffic and errors.
- For camera operations, ensure adequate task priority adjustments.
- Validate transport connectivity before invoking tools requiring network.

## Conclusion
The MCP framework provides a robust, extensible foundation for secure, validated remote control of embedded devices. Its layered design separates concerns between transport, tooling, and device access, while strong typing and range constraints help prevent misuse. The architecture supports both AI-visible and user-only tools, enabling flexible deployment scenarios.

## Appendices

### Security Mechanisms
- Access control: User-only tools are annotated and can be filtered from AI-visible tool lists.
- Command authorization: Tools are explicitly registered; unknown tools are rejected.
- Audit logging: MCP server logs errors and invalid inputs for diagnostics.

### Extensibility Patterns
- Add common tools during application initialization.
- Register user-only tools for privileged operations.
- Implement custom tools per board to expose device-specific capabilities.
- Use PropertyList to define strict input schemas.

### Debugging Capabilities
- Enable logging in MCP server and Application layers.
- Inspect JSON-RPC payloads and responses via transport logs.
- Use Application’s alert and status APIs to surface operational feedback.

## References
- [mcp_server.h](../../main/mcp_server.h)
- [mcp_server.cc](../../main/mcp_server.cc)
- [application.h](../../main/application.h)
- [application.cc](../../main/application.cc)
- [main.cc](../../main/main.cc)
- [protocol.h](../../main/protocols/protocol.h)
- [websocket_protocol.h](../../main/protocols/websocket_protocol.h)
- [board.h](../../main/boards/common/board.h)
- [press_to_talk_mcp_tool.h](../../main/boards/common/press_to_talk_mcp_tool.h)
- [press_to_talk_mcp_tool.cc](../../main/boards/common/press_to_talk_mcp_tool.cc)
- [UNRESOLVED: main/boards/lulu-esp32s3/lulu-esp32s3.cc — review]
