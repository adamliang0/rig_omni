# Mobile Web Interface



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
This document describes the Vue.js-based mobile web interface built with the uni-app framework for cross-platform deployment on iOS and Android. It focuses on device configuration and control, authentication flows, theme system, state management, routing, and real-time communication with embedded devices via BLE (BluFi) and HTTP APIs. The interface includes device discovery and configuration wizard for WiFi provisioning, device pairing, and initial calibration procedures. It also documents the page structure covering device list, agent management, profile settings, and diagnostic interfaces.

## Project Structure
The project follows a uni-app structure with a clear separation of concerns:
- Application bootstrap and global initialization
- Pages organized per feature (authentication, device management, agents, diagnostics)
- Services for backend API interactions
- Utilities for BLE communication (BluFi)
- Theme system with SCSS-based color schemes
- State management via Vuex

```mermaid
graph TB
subgraph "App Bootstrap"
A["main.js"]
B["App.vue"]
C["manifest.json"]
D["pages.json"]
end
subgraph "State Management"
E["store/index.js"]
F["store/modules/theme.js"]
end
subgraph "UI Pages"
G["pages/index/index.vue"]
H["pages/login/login.vue"]
I["pages/device-add/device-add.vue"]
end
subgraph "Services"
J["services/device.js"]
K["services/agent.js"]
end
subgraph "Utilities"
L["utils/request.js"]
M["utils/blufi.js"]
end
subgraph "Theme"
N["themes/index.scss"]
end
A --> B
A --> E
B --> F
G --> J
G --> K
H --> L
I --> M
I --> J
F --> N
```

*Source: [UNRESOLVED: docs/xiaolu-mini/main.js — review], [UNRESOLVED: docs/xiaolu-mini/App.vue — review], [UNRESOLVED: docs/xiaolu-mini/manifest.json — review], [UNRESOLVED: docs/xiaolu-mini/pages.json — review], [UNRESOLVED: docs/xiaolu-mini/store/index.js — review], [UNRESOLVED: docs/xiaolu-mini/store/modules/theme.js — review], [UNRESOLVED: docs/xiaolu-mini/pages/index/index.vue — review], [UNRESOLVED: docs/xiaolu-mini/pages/login/login.vue — review], [UNRESOLVED: docs/xiaolu-mini/pages/device-add/device-add.vue — review], [UNRESOLVED: docs/xiaolu-mini/services/device.js — review], [UNRESOLVED: docs/xiaolu-mini/services/agent.js — review], [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review], [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review], [UNRESOLVED: docs/xiaolu-mini/themes/index.scss — review]*
## Core Components
- Authentication and session management: Login page with mini-program phone authorization, token storage, and guarded actions.
- Device management: Device list page with online status detection, device switching, and personality visualization.
- Device configuration wizard: BLE-based BluFi provisioning for WiFi setup, with step-by-step UI and robust retry logic.
- Theme system: Multi-theme support with persistent selection and dynamic UI updates.
- State management: Vuex store with namespaced theme module.
- Routing and permissions: uni-app pages configuration and platform-specific permissions.

## Architecture Overview
The system architecture centers around uni-app’s cross-platform runtime, with Vue components driving UI and Vuex managing theme state. Backend communication is handled via a unified request wrapper, while BLE provisioning is implemented with a dedicated BluFi utility.

```mermaid
graph TB
subgraph "Frontend Runtime"
U["uni-app Runtime"]
V["Vue Components"]
W["Vuex Store"]
end
subgraph "Network Layer"
R["utils/request.js"]
S["HTTP API Gateway"]
end
subgraph "Device Provisioning"
B["utils/blufi.js"]
D["Embedded Device (ESP32)"]
end
subgraph "State & UI"
T["store/modules/theme.js"]
P["pages/*.vue"]
end
U --> V
V --> W
V --> R
V --> B
R --> S
B --> D
W --> T
V --> P
```

*Source: [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review], [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review], [UNRESOLVED: docs/xiaolu-mini/store/modules/theme.js — review], [UNRESOLVED: docs/xiaolu-mini/pages/index/index.vue — review], [UNRESOLVED: docs/xiaolu-mini/pages/device-add/device-add.vue — review]*
## Detailed Component Analysis

### Authentication and Session Management
- Login flow:
  - Requires user agreement and mini-program phone authorization.
  - On success, stores token and optional phone number in local storage.
  - Navigates back or to home depending on navigation stack.
- Token propagation:
  - Global request wrapper attaches token to headers for protected endpoints.
  - Handles 401 by clearing stored credentials and prompting re-login.
- Guarded actions:
  - Device list checks for token presence and prompts login when missing.

```mermaid
sequenceDiagram
participant U as "User"
participant L as "Login Page"
participant Req as "request.js"
participant API as "Backend API"
U->>L : "Tap Login"
L->>L : "Check agreement and get phone code"
L->>Req : "POST /user/wxMiniLogin"
Req->>API : "Send code"
API-->>Req : "Response {token, phone}"
Req-->>L : "Resolve"
L->>L : "Store token and phone"
L-->>U : "Navigate back or to home"
```

*Source: [UNRESOLVED: docs/xiaolu-mini/pages/login/login.vue — review], [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review]*
### Device Discovery and Configuration Wizard (WiFi Setup via BluFi)
- BLE lifecycle:
  - Initializes Bluetooth adapter, handles permission prompts (especially Android location), and manages scanning.
  - Stops and restarts discovery to avoid stale caches.
- Connection and provisioning:
  - Connects to device, discovers BluFi service and characteristics, enables notifications.
  - Requests WiFi list, parses multi-packet payloads, and presents selectable networks.
  - Sends SSID/password to device; monitors connection state; persists device STA MAC; binds device post-success.
- Robustness:
  - Automatic retry loop for WiFi scanning with capped attempts.
  - Graceful error handling and user feedback.

```mermaid
sequenceDiagram
participant U as "User"
participant W as "Device Add Page"
participant BLE as "blufi.js"
participant Dev as "Device (ESP32)"
U->>W : "Start Scan"
W->>BLE : "Start BLE scan"
BLE-->>W : "Discovered devices"
U->>W : "Select device"
W->>BLE : "Connect + discover services/chars"
BLE-->>W : "Service/char found"
W->>BLE : "Enable notifications"
W->>BLE : "Send GET_WIFI_LIST"
BLE-->>W : "WiFi list (multi-packet)"
U->>W : "Select network + enter password"
W->>BLE : "Send SSID/PASSWD"
BLE-->>W : "Connection state (success/fail)"
alt Success
W->>W : "Bind device via API"
else Fail
W->>U : "Show error and retry option"
end
```

*Source: [UNRESOLVED: docs/xiaolu-mini/pages/device-add/device-add.vue — review], [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review], [UNRESOLVED: docs/xiaolu-mini/services/device.js — review]*
### Device List, Agent Management, and Diagnostics
- Device list:
  - Loads user devices, restores last selected device, queries online status via status API, and renders device cards with MAC-derived display names.
  - Supports switching devices and unbinding with confirmation.
- Personality visualization:
  - Renders a radar chart for five-dimensional personality metrics from agent service.
- Agent management:
  - Fetches agents, activates a selected agent, updates agent configuration, and retrieves model/voice options and templates.
- Diagnostics:
  - Dedicated page for logs and diagnostics.

```mermaid
flowchart TD
Start(["Open Home"]) --> LoadDevices["Load Devices"]
LoadDevices --> StatusQuery["Query Online Status"]
StatusQuery --> Render["Render Device Cards"]
Render --> Switch{"Switch Device?"}
Switch --> |Yes| SaveSel["Save Selection"]
Switch --> |No| Agents{"Open Agent List?"}
SaveSel --> Agents
Agents --> FetchAgents["Fetch Agents"]
FetchAgents --> Activate["Activate Selected Agent"]
Activate --> Update["Update Agent Config"]
Update --> Done(["Done"])
```

*Source: [UNRESOLVED: docs/xiaolu-mini/pages/index/index.vue — review], [UNRESOLVED: docs/xiaolu-mini/services/agent.js — review]*
### Theme System and Customization
- Themes:
  - Namespaced Vuex module manages current theme and theme list.
  - Applies theme to navigation bar and tab bar styles dynamically.
  - Persists theme preference in storage.
- SCSS variables:
  - Centralized theme variable definitions with per-theme overrides.
  - Root-level defaults overridden by theme imports.

```mermaid
classDiagram
class ThemeModule {
+state.currentTheme
+state.themeList
+getters.currentTheme
+getters.currentThemeConfig
+mutations.SET_THEME(themeName)
+actions.initTheme()
+actions.applyTheme()
+actions.setTheme(themeName)
}
class ThemeSCSS {
+variables
+imports("cyberpunk", "green", "blue")
}
ThemeModule --> ThemeSCSS : "consumes"
```

*Source: [UNRESOLVED: docs/xiaolu-mini/store/modules/theme.js — review], [UNRESOLVED: docs/xiaolu-mini/themes/index.scss — review]*
### Real-time Communication and Polling
- HTTP polling:
  - Device list page polls device status via a dedicated endpoint and maps MQTT client IDs to device entries.
- BLE notifications:
  - BluFi notification handler parses multi-packet WiFi lists and connection state reports; supports fragmentation and custom data frames.

```mermaid
sequenceDiagram
participant UI as "index.vue"
participant API as "getDevicesStatus()"
participant GW as "MQTT Gateway"
UI->>API : "POST /device/status"
API->>GW : "Query alive status"
GW-->>API : "JSON string map"
API-->>UI : "Status map"
UI->>UI : "Map to devices and update currentDevice"
```

*Source: [UNRESOLVED: docs/xiaolu-mini/pages/index/index.vue — review], [UNRESOLVED: docs/xiaolu-mini/services/device.js — review]*
### Routing Patterns and Page Structure
- Pages configuration defines navigation bar titles, tab bar, and permissions.
- Platform-specific manifest settings enable component usage and permission scopes.

```mermaid
graph LR
A["pages.json"] --> B["Home Tab (/pages/index/index)"]
A --> C["Logs Tab (/pages/diary/diary)"]
A --> D["More Tab (/pages/profile/profile)"]
A --> E["Login (/pages/login/login)"]
A --> F["Device Add (/pages/device-add/device-add)"]
A --> G["Agent List (/pages/agent-list/agent-list)"]
A --> H["Agent Edit (/pages/agent-edit/agent-edit)"]
A --> I["Agent Selection (/pages/agent-selection/agent-selection)"]
```

*Source: [UNRESOLVED: docs/xiaolu-mini/pages.json — review]*
## Dependency Analysis
- Component coupling:
  - Pages depend on services and utilities; services depend on the request wrapper.
  - Theme module is decoupled from UI pages via computed getters.
- External dependencies:
  - uni-app runtime APIs for BLE, storage, navigation, and UI.
  - Backend API for device and agent operations.

```mermaid
graph TB
Login["login.vue"] --> Req["request.js"]
Home["index.vue"] --> Req
Home --> AgentSvc["agent.js"]
Home --> DevSvc["device.js"]
Add["device-add.vue"] --> Blufi["blufi.js"]
Add --> DevSvc
Theme["theme.js"] --> SCSS["themes/index.scss"]
Store["store/index.js"] --> Theme
```

*Source: [UNRESOLVED: docs/xiaolu-mini/pages/login/login.vue — review], [UNRESOLVED: docs/xiaolu-mini/pages/index/index.vue — review], [UNRESOLVED: docs/xiaolu-mini/pages/device-add/device-add.vue — review], [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review], [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review], [UNRESOLVED: docs/xiaolu-mini/services/device.js — review], [UNRESOLVED: docs/xiaolu-mini/services/agent.js — review], [UNRESOLVED: docs/xiaolu-mini/store/modules/theme.js — review], [UNRESOLVED: docs/xiaolu-mini/themes/index.scss — review], [UNRESOLVED: docs/xiaolu-mini/store/index.js — review]*
## Performance Considerations
- BLE scanning and retries:
  - Implement timeouts and capped retry counts to prevent indefinite waits.
  - Reinitialize BLE adapter to clear stale state when restarting scans.
- UI rendering:
  - Defer heavy canvas drawing until after data loads and use minimal re-renders.
- Network requests:
  - Centralize headers and error handling in the request wrapper to reduce duplication and improve consistency.
- Theme application:
  - Apply theme styles once during initialization and avoid frequent re-computation.

## Troubleshooting Guide
- Authentication failures:
  - 401 responses clear stored tokens; ensure token refresh or re-authentication flow is triggered.
- BLE provisioning issues:
  - Verify Bluetooth and location permissions, especially on Android.
  - If WiFi list scanning fails, use automatic retry mechanism; otherwise guide the user to re-initiate provisioning.
- Device status discrepancies:
  - Confirm MQTT gateway connectivity and that status keys match expected board/mac formats.
- Theme not applying:
  - Ensure theme initialization action runs on app launch and that SCSS variables are correctly imported.

## Conclusion
The mobile web interface leverages uni-app to deliver a cohesive, cross-platform experience for device configuration and control. The authentication system integrates with mini-program capabilities and secure token handling. The BluFi-based provisioning wizard provides a robust, stepwise path to WiFi setup with resilient retry logic. The theme system offers flexible customization persisted across sessions. Together with Vuex state management, structured services, and clear routing, the system supports scalable extension and maintenance.

## Appendices
- Extending functionality:
  - Add new pages under the pages directory and register them in pages.json.
  - Introduce new services in the services folder and wrap HTTP calls in the request utility.
  - Extend the theme module with new color schemes and update SCSS accordingly.
- Customizing UI components:
  - Use SCSS variables and theme getters to maintain consistent styling across components.
  - Keep component styles scoped and leverage theme variables for colors and shadows.
- Integrating additional device features:
  - Follow the existing patterns in device-add.vue for BLE interactions and status handling.
  - Use services to encapsulate backend endpoints and keep pages focused on presentation and orchestration.

## References
- [UNRESOLVED: docs/xiaolu-mini/App.vue — review]
- [UNRESOLVED: docs/xiaolu-mini/main.js — review]
- [UNRESOLVED: docs/xiaolu-mini/pages.json — review]
- [UNRESOLVED: docs/xiaolu-mini/manifest.json — review]
- [UNRESOLVED: docs/xiaolu-mini/store/index.js — review]
- [UNRESOLVED: docs/xiaolu-mini/store/modules/theme.js — review]
- [UNRESOLVED: docs/xiaolu-mini/themes/index.scss — review]
- [UNRESOLVED: docs/xiaolu-mini/utils/request.js — review]
- [UNRESOLVED: docs/xiaolu-mini/utils/blufi.js — review]
- [UNRESOLVED: docs/xiaolu-mini/services/device.js — review]
- [UNRESOLVED: docs/xiaolu-mini/services/agent.js — review]
- [UNRESOLVED: docs/xiaolu-mini/pages/login/login.vue — review]
- [UNRESOLVED: docs/xiaolu-mini/pages/index/index.vue — review]
- [UNRESOLVED: docs/xiaolu-mini/pages/device-add/device-add.vue — review]
