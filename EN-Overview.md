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

The first settings page summarizes the current output and input devices, their volume, mute state, and battery value, plus configured game profiles, manual audio-process associations, Spatial Sound status, and the number of active playback sessions. The Output and Input device cards use the same battery presentation. An em dash means Windows did not report a value, while `0%` is reserved for a real empty-battery reading. Use **Refresh audio** after connecting a device or starting an application to update the snapshot and device lists.

Under **General > Battery**, the battery indicator can also be enabled in the Desktop top bar and battery information can be refreshed manually after connecting a device. While enabled, Desktop always shows its icon, adds the percentage only when a real battery value is available, shows the current output device in a tooltip when hovered, and opens Audio Switcher settings when clicked. The Fullscreen `AudioSwitcher_BatteryWidget` continues to follow the configured icon/percentage mode and hide-when-unavailable option, so theme authors can place it wherever their layout allows.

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

