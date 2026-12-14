# Display and Visual Interface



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
This document describes the display and visual interface system built around LVGL for embedded devices and an animation framework for expressive visuals. It covers:
- LVGL-based display controller architecture with frame buffer management, rendering pipeline, and status bar updates
- EAF (Embedded Animation Format) animation engine integration for facial expressions and dialog animations
- Emoji collection management and theme system
- Dynamic content loading for images and animated GIFs
- Font rendering and iconography
- Power-aware display management and performance optimization strategies
- Practical examples for creating custom animations and integrating visual feedback with system states

## Project Structure
The display subsystem is organized into layered abstractions:
- Base display interface and locking mechanism
- LVGL-based implementations for LCD and OLED screens
- Emote display for EAF animations and preview images
- Theme, font, and emoji subsystems
- GIF playback support for animated assets

```mermaid
graph TB
Display["Display (base)"]
LvglDisplay["LvglDisplay (LVGL base)"]
LcdDisplay["LcdDisplay (SPI/MIPI/RGB)"]
OledDisplay["OledDisplay (monochrome)"]
EmoteDisplay["EmoteDisplay (EAF)"]
Theme["LvglTheme"]
Font["LvglFont"]
Emoji["EmojiCollection (Twemoji variants)"]
Gif["LvglGif"]
Display --> LvglDisplay
LvglDisplay --> LcdDisplay
LvglDisplay --> OledDisplay
Display --> EmoteDisplay
Theme --> LcdDisplay
Theme --> OledDisplay
Font --> LcdDisplay
Font --> OledDisplay
Emoji --> LcdDisplay
Emoji --> OledDisplay
Gif --> LcdDisplay
```

*Source: [display.h](../../../main/display/display.h), [lvgl_display.h](../../../main/display/lvgl_display/lvgl_display.h), [lcd_display.h](../../../main/display/lcd_display.h), [oled_display.h](../../../main/display/oled_display.h), [emote_display.h](../../../main/display/emote_display.h), [lvgl_theme.h](../../../main/display/lvgl_display/lvgl_theme.h), [lvgl_font.h](../../../main/display/lvgl_display/lvgl_font.h), [emoji_collection.h](../../../main/display/lvgl_display/emoji_collection.h), [lvgl_gif.h](../../../main/display/lvgl_display/gif/lvgl_gif.h)*
## Core Components
- Display base class defines the contract for setting emotions, chat messages, notifications, status, themes, power save mode, and UI setup lifecycle.
- LvglDisplay extends Display with LVGL-specific UI elements (status/notification bars, low-battery popup) and power management locks.
- LcdDisplay adds full-screen UI with top/status/content areas, chat bubbles, and preview image handling for SPI, RGB, and MIPI panels.
- OledDisplay provides compact monochrome UI layouts for 128x64 and 128x32 displays.
- EmoteDisplay integrates the EAF animation engine for facial expressions and dialog animations, plus camera preview overlay.
- Theme, Font, and Emoji subsystems provide styling, typography, and emoji assets for LVGL surfaces.
- GIF playback support enables animated assets with loop controls and frame callbacks.

## Architecture Overview
The system composes multiple display backends behind a unified Display interface. LVGL handles rendering, input, and UI composition. The EAF engine renders facial expressions and dialog animations. Themes and fonts unify visual styles. GIFs augment static assets.

```mermaid
classDiagram
class Display {
+SetStatus(status)
+ShowNotification(notification, duration_ms)
+SetEmotion(emotion)
+SetChatMessage(role, content)
+SetTheme(theme)
+UpdateStatusBar(update_all)
+SetPowerSaveMode(on)
+SetupUI()
+SetPreviewRgb565(data, w, h, stride)
}
class LvglDisplay {
-display_ : lv_display_t*
-network_label_ : lv_obj_t*
-status_label_ : lv_obj_t*
-notification_label_ : lv_obj_t*
-mute_label_ : lv_obj_t*
-battery_label_ : lv_obj_t*
-low_battery_popup_ : lv_obj_t*
-low_battery_label_ : lv_obj_t*
-pm_lock_ : esp_pm_lock_handle_t
+SetStatus()
+ShowNotification()
+UpdateStatusBar()
+SetPowerSaveMode()
+SnapshotToJpeg()
}
class LcdDisplay {
-panel_io_ : esp_lcd_panel_io_handle_t
-panel_ : esp_lcd_panel_handle_t
-top_bar_ : lv_obj_t*
-status_bar_ : lv_obj_t*
-content_ : lv_obj_t*
-container_ : lv_obj_t*
-side_bar_ : lv_obj_t*
-bottom_bar_ : lv_obj_t*
-preview_image_ : lv_obj_t*
-emoji_label_ : lv_obj_t*
-emoji_image_ : lv_obj_t*
-gif_controller_ : LvglGif*
-preview_timer_ : esp_timer_handle_t
+SetupUI()
+SetChatMessage()
+SetPreviewImage()
+SetEmotion()
+SetTheme()
+SetHideSubtitle(hide)
}
class OledDisplay {
-panel_io_ : esp_lcd_panel_io_handle_t
-panel_ : esp_lcd_panel_handle_t
+SetupUI()
+SetChatMessage()
+SetEmotion()
+SetTheme()
}
class EmoteDisplay {
-emote_handle_ : emote_handle_t
-preview_obj_ : gfx_obj_t*
-preview_img_dsc_ : gfx_image_dsc_t
-preview_data_ : uint8_t*
-preview_data_size_ : size_t
-preview_timer_ : esp_timer_handle_t
+SetEmotion()
+SetChatMessage()
+SetTheme()
+ShowNotification()
+UpdateStatusBar()
+SetPowerSaveMode()
+SetPreviewRgb565()
+InsertAnimDialog()
+StopAnimDialog()
+RefreshAll()
}
class LvglTheme {
+ParseColor(color)
+background_color()
+text_color()
+chat_background_color()
+user_bubble_color()
+assistant_bubble_color()
+system_bubble_color()
+system_text_color()
+border_color()
+low_battery_color()
+background_image()
+emoji_collection()
+text_font()
+icon_font()
+large_icon_font()
+spacing(scale)
}
class LvglFont {
<<interface>>
+font() const
}
class LvglBuiltInFont
class LvglCBinFont
class EmojiCollection {
<<interface>>
+AddEmoji(name, image)
+GetEmojiImage(name)
}
class Twemoji32
class Twemoji64
class LvglGif {
+Start()
+Pause()
+Resume()
+Stop()
+IsPlaying() bool
+IsLoaded() bool
+GetLoopCount() int32_t
+SetLoopCount(count)
+GetLoopDelay() uint32_t
+SetLoopDelay(ms)
+width() uint16_t
+height() uint16_t
+SetFrameCallback(cb)
}
Display <|-- LvglDisplay
LvglDisplay <|-- LcdDisplay
LvglDisplay <|-- OledDisplay
Display <|-- EmoteDisplay
LvglTheme --> LcdDisplay
LvglTheme --> OledDisplay
LvglFont <|-- LvglBuiltInFont
LvglFont <|-- LvglCBinFont
EmojiCollection <|-- Twemoji32
EmojiCollection <|-- Twemoji64
LcdDisplay --> LvglGif
```

*Source: [display.h](../../../main/display/display.h), [lvgl_display.h](../../../main/display/lvgl_display/lvgl_display.h), [lcd_display.h](../../../main/display/lcd_display.h), [oled_display.h](../../../main/display/oled_display.h), [emote_display.h](../../../main/display/emote_display.h), [lvgl_theme.h](../../../main/display/lvgl_display/lvgl_theme.h), [lvgl_font.h](../../../main/display/lvgl_display/lvgl_font.h), [emoji_collection.h](../../../main/display/lvgl_display/emoji_collection.h), [lvgl_gif.h](../../../main/display/lvgl_display/gif/lvgl_gif.h)*
## Detailed Component Analysis

### LVGL Display Controller (LvglDisplay)
- Responsibilities:
  - Manage LVGL UI elements for status, notifications, and system indicators (network, mute, battery).
  - Provide power management lock to coordinate rendering with CPU frequency scaling.
  - Support snapshot-to-JPEG capture for diagnostics or UI export.
- Key behaviors:
  - Notification timer hides notifications after a configured duration.
  - Status bar updates include time display, mute state, battery level, and network icon.
  - Low battery popup triggers sound alerts and visibility changes based on battery state.
- Thread safety:
  - Uses a display lock guard to synchronize LVGL operations.

```mermaid
sequenceDiagram
participant App as "Application"
participant Disp as "LvglDisplay"
participant LV as "LVGL"
participant PM as "Power Manager"
App->>Disp : ShowNotification(text, duration_ms)
Disp->>LV : Create/Show notification label
Disp->>PM : Acquire power lock
Note over Disp,PM : Rendering under lock
PM-->>Disp : Release lock
App->>Disp : Timer fires after duration
Disp->>LV : Hide notification, show status
```

*Source: [lvgl_display.cc](../../../main/display/lvgl_display/lvgl_display.cc), [lvgl_display.cc](../../../main/display/lvgl_display/lvgl_display.cc)*
### LCD Display (LcdDisplay) and Panels
- Supports SPI, RGB, and MIPI panels via ESP-LVGL Port.
- UI layers:
  - Top bar: network and status icons
  - Status bar: centered notification/status text
  - Content area: chat bubbles with role-based styling and auto-scroll
  - Low battery popup
- Features:
  - Chat bubble creation with wrapping and alignment per role (user, assistant, system)
  - Preview image insertion with scaling and cleanup
  - GIF playback integration for animated assets
  - Theme switching and PSRAM-backed image cache on platforms with sufficient memory

```mermaid
flowchart TD
Start(["SetChatMessage(role, content)"]) --> CheckSetup["UI initialized?"]
CheckSetup --> |No| Warn["Log warning and return"]
CheckSetup --> |Yes| Limit["Enforce message limit"]
Limit --> CollapseSys["Collapse consecutive system messages"]
CollapseSys --> EmptyCheck{"Empty content?"}
EmptyCheck --> |Yes| End(["Return"])
EmptyCheck --> |No| Style["Select role and style"]
Style --> Bubble["Create bubble with text and constraints"]
Bubble --> Layout["Align and insert into layout"]
Layout --> Scroll["Auto-scroll to visible"]
Scroll --> End
```

*Source: [lcd_display.cc](../../../main/display/lcd_display.cc)*
### OLED Display (OledDisplay)
- Monochrome UI optimized for small screens (128x64 and 128x32).
- Layouts:
  - 128x64: top bar with icons, status bar with centered text, emotion label on left, chat on right with horizontal scroll.
  - 128x32: vertical split with emotion on left and status/icons/chat on right.
- Emotion display uses FontAwesome icons mapped to UTF-8.

### Emote Display (EAF Animation Engine)
- Integrates the EAF animation engine for facial expressions and dialog animations.
- Capabilities:
  - Set emotion by name
  - Show notifications via event messages
  - Camera preview overlay with RGB565 data, byte-swapped for LCD endianness
  - Dialog insertion and stopping, refresh signaling
- Panel integration:
  - Registers flush completion callbacks to panel IO
  - Uses double-buffering and DMA-friendly configurations

```mermaid
sequenceDiagram
participant App as "Application"
participant ED as "EmoteDisplay"
participant EH as "emote_handle_t"
participant Panel as "ESP LCD Panel"
App->>ED : SetEmotion("happy")
ED->>EH : emote_set_anim_emoji("happy")
EH-->>ED : frames rendered
ED->>Panel : draw_bitmap(x_start,y_start,x_end,y_end,data)
App->>ED : SetPreviewRgb565(rgb565_data,w,h,stride)
ED->>ED : swap bytes (LE->BE), set gfx_img_dsc
ED->>EH : gfx_obj_set_visible(true)
ED->>Panel : flush callback triggers draw_bitmap
App->>ED : InsertAnimDialog("emoji", duration_ms)
ED->>EH : emote_insert_anim_dialog(...)
EH-->>ED : animation completes
ED->>EH : emote_stop_anim_dialog()
```

*Source: [emote_display.cc](../../../main/display/emote_display.cc), [emote_display.cc](../../../main/display/emote_display.cc), [emote_display.cc](../../../main/display/emote_display.cc), [emote_display.cc](../../../main/display/emote_display.cc)*
### Theme System and Typography
- LvglTheme encapsulates colors, fonts, backgrounds, and emoji collections.
- LvglThemeManager registers and retrieves themes by name.
- Fonts:
  - Built-in LVGL fonts
  - CBIN fonts loaded from binary assets
- Spacing helpers scale consistently across resolutions.

### Emoji Collection Management
- EmojiCollection stores named images for runtime lookup.
- Twemoji32 and Twemoji64 provide predefined sets of facial expressions (neutral, happy, sad, thinking, listen, etc.) sourced from compiled emoji assets.

### GIF Playback Pipeline
- LvglGif wraps gifdec decoding and LVGL image descriptor updates.
- Controls:
  - Start/Stop/Pause/Resume
  - Loop count and inter-loop delay
  - Frame callback hook for synchronization
- Rendering:
  - LVGL timer advances frames based on delays
  - Canvas rendering updates the descriptor’s pixel buffer

```mermaid
flowchart TD
Init(["Construct LvglGif(img_dsc)"]) --> Open["Open GIF from descriptor"]
Open --> FirstFrame["Render first frame to canvas"]
FirstFrame --> Ready["Loaded and ready"]
Ready --> Start["Start()"]
Start --> Timer["Create LVGL timer"]
Timer --> Tick["Timer tick"]
Tick --> CheckDelay{"Elapsed >= frame delay?"}
CheckDelay --> |No| Tick
CheckDelay --> |Yes| Next["gd_get_frame()"]
Next --> Rewind{"Loop detected?"}
Rewind --> |Yes| Wait["Enter loop wait (delay)"] --> Tick
Rewind --> |No| Render["gd_render_frame(canvas)"] --> Callback["Invoke frame callback"] --> Tick
Ready --> Stop["Stop()"] --> RewindToStart["Rewind to first frame"]
```

*Source: [lvgl_gif.cc](../../../main/display/lvgl_display/gif/lvgl_gif.cc), [lvgl_gif.cc](../../../main/display/lvgl_display/gif/lvgl_gif.cc), [lvgl_gif.cc](../../../main/display/lvgl_display/gif/lvgl_gif.cc)*
### Touch Input Handling
- Not implemented in the referenced files. LVGL supports input devices via drivers; integration would typically involve registering input devices and handling events in the LVGL port layer. This section is conceptual and does not analyze specific files.

[No sources needed since this section doesn't analyze specific source files]

## Dependency Analysis
- Display depends on LVGL for UI primitives and ESP-LVGL Port for hardware integration.
- LcdDisplay depends on ESP LCD panels and LVGL port configuration for SPI, RGB, and MIPI modes.
- EmoteDisplay depends on the EAF engine and panel IO callbacks for drawing.
- Theme and font systems decouple visual styling from rendering logic.
- GIF playback is independent of display backends and can be used with any LVGL image.

```mermaid
graph LR
Display["Display"] --> LVGL["LVGL"]
LvglDisplay --> LVGLPort["ESP-LVGL Port"]
LcdDisplay --> LVGLPort
LcdDisplay --> ESP_LCD["ESP LCD Panels"]
OledDisplay --> LVGLPort
OledDisplay --> ESP_LCD
EmoteDisplay --> EAF["EAF Engine"]
EmoteDisplay --> ESP_LCD
Theme --> LVGL
Font --> LVGL
Emoji --> LVGL
Gif --> LVGL
```

*Source: [display.h](../../../main/display/display.h), [lcd_display.cc](../../../main/display/lcd_display.cc), [oled_display.cc](../../../main/display/oled_display.cc), [emote_display.cc](../../../main/display/emote_display.cc), [lvgl_theme.h](../../../main/display/lvgl_display/lvgl_theme.h), [lvgl_font.h](../../../main/display/lvgl_display/lvgl_font.h), [emoji_collection.h](../../../main/display/lvgl_display/emoji_collection.h), [lvgl_gif.h](../../../main/display/lvgl_display/gif/lvgl_gif.h)*
## Performance Considerations
- Frame buffer management:
  - LVGL port buffer sizes tuned per panel type (SPI vs RGB vs MIPI).
  - Double buffering and DMA flags selected for throughput/performance balance.
- Memory usage:
  - PSRAM-backed image cache enabled on platforms with sufficient memory to reduce decompression overhead.
  - Preview image buffers allocated from external RAM; data swapped in-place for LCD endianness.
- Power-aware display:
  - Power management lock acquired during status bar updates to prevent CPU frequency scaling conflicts.
  - Power save mode switches to sleep-like emotion and clears chat/status to reduce activity.
- Real-time animation:
  - LVGL timers drive GIF playback; loop delay and frame timing ensure smooth playback.
  - EAF engine flush callbacks integrate with panel DMA to minimize latency.

## Troubleshooting Guide
- UI elements missing after initialization:
  - Ensure SetupUI() is called after display initialization and before setting status/notification/chat.
- Notifications not hiding:
  - Verify notification timer creation and that the timer is started with the correct duration.
- Battery or network icons not updating:
  - Confirm UpdateStatusBar is invoked periodically and device state allows network checks.
- Low battery popup not appearing:
  - Check battery level reporting and that the popup is hidden/shown based on discharge state.
- Preview image not displayed:
  - Ensure RGB565 data is provided with correct stride and dimensions; confirm byte-swap and timer visibility logic.
- GIF not animating:
  - Confirm GIF is loaded, timer created, and frame delay conditions are met; check loop detection and wait state.

## Conclusion
The display and visual interface system provides a robust, extensible foundation for embedded visual feedback:
- A unified Display interface with LVGL backends for LCD and OLED
- EAF-based animation engine for expressive UI
- Theme and font subsystems for consistent styling
- GIF playback and preview image handling for dynamic content
- Power-aware rendering and performance-tuned buffer management

This architecture supports real-time animation playback, efficient memory usage, and flexible integration with system states.

## Appendices

### Creating Custom Animations and Visual Feedback
- Emote animations:
  - Use EmoteDisplay::InsertAnimDialog to queue an animation with a duration.
  - Stop animations with EmoteDisplay::StopAnimDialog.
  - Trigger refresh with EmoteDisplay::RefreshAll to re-render the scene.
- GIF assets:
  - Wrap image descriptors with LvglGif and control playback via Start/Stop/Pause/Resume.
  - Use SetFrameCallback to synchronize with audio or system events.
- Chat visuals:
  - LcdDisplay::SetChatMessage creates styled bubbles per role and auto-scrolls to the latest content.
- Power save:
  - Lcd/Oled Emote displays support SetPowerSaveMode to switch to sleep-like visuals.

## References
- [display.h](../../../main/display/display.h)
- [display.cc](../../../main/display/display.cc)
- [lvgl_display.h](../../../main/display/lvgl_display/lvgl_display.h)
- [lvgl_display.cc](../../../main/display/lvgl_display/lvgl_display.cc)
- [lcd_display.h](../../../main/display/lcd_display.h)
- [lcd_display.cc](../../../main/display/lcd_display.cc)
- [oled_display.h](../../../main/display/oled_display.h)
- [oled_display.cc](../../../main/display/oled_display.cc)
- [emote_display.h](../../../main/display/emote_display.h)
- [emote_display.cc](../../../main/display/emote_display.cc)
- [lvgl_theme.h](../../../main/display/lvgl_display/lvgl_theme.h)
- [lvgl_theme.cc](../../../main/display/lvgl_display/lvgl_theme.cc)
- [lvgl_font.h](../../../main/display/lvgl_display/lvgl_font.h)
- [lvgl_font.cc](../../../main/display/lvgl_display/lvgl_font.cc)
- [emoji_collection.h](../../../main/display/lvgl_display/emoji_collection.h)
- [emoji_collection.cc](../../../main/display/lvgl_display/emoji_collection.cc)
- [lvgl_gif.h](../../../main/display/lvgl_display/gif/lvgl_gif.h)
- [lvgl_gif.cc](../../../main/display/lvgl_display/gif/lvgl_gif.cc)
