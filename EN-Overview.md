# Overview

Audio Switcher is a Playnite extension for Windows audio control from Desktop mode, Fullscreen mode, game context menus, and custom Fullscreen themes.

## What it can control

- The default Windows playback device.
- The default Windows recording device.
- Output and microphone volume and mute state.
- Preferred output and input devices when Playnite starts.
- Output, input, Spatial Sound, and launch volume for individual games.
- The Windows mixer session of the currently running game.
- Background media sessions such as Spotify, browsers, YouTube, or UniPlaySong.
- Battery level and charging state for audio devices that expose this information to Windows.

## Settings overview

The Desktop settings window uses these top-level tabs: **Overview**, **Devices**, **General**, **Notifications**, **Maintenance**, and **About**.

**Overview** summarizes the current output and input devices, their volume, mute state, and battery value, plus configured game profiles, manual audio-process associations, Spatial Sound status, and the number of active playback sessions. Status badges sit beside the profile, session, and Spatial Sound titles; volume and battery appear as compact capability badges. The summary and the Output/Input device cards share the Session Controller Manager semantic battery palette: red at 0%, orange at 1–20%, yellow at 21–50%, and green at 51–100% or while charging. Only the value is color-coded so labels retain readable theme text; an unavailable reading uses an em dash. Overview, Fullscreen, and the Desktop indicator also update when Windows reports an endpoint added, removed, enabled or disabled, or a new default device. Use **Refresh audio** after starting an application if you need an immediate session or battery snapshot.

Under **General > Desktop**, Audio Switcher can remain available in Playnite's Desktop top bar. The user can choose a fixed icon or **Device icon**, which follows the active output device and falls back to the default speaker icon. An optional battery-color setting applies the same semantic state color to the icon, percentage, or both according to the selected presentation; without a reading or when disabled, the normal theme color is retained. Fixed-width circular buttons such as Mythos always use the icon-only compact presentation, avoiding an ambiguous standalone percentage while retaining the battery-state color. Hovering shows `Device name: 68%` when battery data exists, or only the device name otherwise; clicking opens Audio Switcher settings.

Under **General > Battery**, Desktop can keep the icon without battery information, show icon and percentage, or replace the icon with the percentage. The last mode restores the configured icon automatically whenever Windows does not report a battery, so the settings shortcut never disappears unexpectedly. These Desktop choices are disabled with an explanatory notice when the Desktop integration is off. The Fullscreen `AudioSwitcher_BatteryWidget` keeps its own independent display mode, icon, and hide-when-unavailable option.

## Designed for Fullscreen

The native Fullscreen extension menu provides a fast text-based device list. For richer interfaces, Audio Switcher exposes controller-friendly device lists, sliders, widgets, and a media mixer that Fullscreen themes can place in their own overlays.

The theme API also exposes writable properties and commands for developers who need complete control over layout and styling.

## Important limitations

- Some games open an audio device only at startup. Switch before launching or restart the game if it does not follow a later device change.
- Windows exposes browser audio by application, not reliably by tab. A Chrome row can represent several Chrome audio sessions.
- Spatial Sound switching is experimental and requires a user-provided NirSoft executable.
- Application audio sessions exist only while Windows considers the application to have an active audio session.
- Battery reporting depends on the device firmware and driver. Audio Switcher hides the value when Windows does not provide it.

Continue with [Installation & Quick Start](EN-Installation-and-Quick-Start).

