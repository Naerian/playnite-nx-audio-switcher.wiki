# Overview

Audio Switcher is a Playnite extension for Windows audio control from Desktop mode, Fullscreen mode, game context menus, and custom Fullscreen themes.

## What it can control

- The default Windows playback device.
- The default Windows recording device.
- Output and microphone volume and mute state.
- A preferred output device when Fullscreen starts.
- Output, input, Spatial Sound, and launch volume for individual games.
- The Windows mixer session of the currently running game.
- Background media sessions such as Spotify, browsers, YouTube, or UniPlaySong.

## Designed for Fullscreen

The native Fullscreen extension menu provides a fast text-based device list. For richer interfaces, Audio Switcher exposes controller-friendly device lists, sliders, widgets, and a media mixer that Fullscreen themes can place in their own overlays.

The theme API also exposes writable properties and commands for developers who need complete control over layout and styling.

## Important limitations

- Some games open an audio device only at startup. Switch before launching or restart the game if it does not follow a later device change.
- Windows exposes browser audio by application, not reliably by tab. A Chrome row can represent several Chrome audio sessions.
- Spatial Sound switching is experimental and requires a user-provided NirSoft executable.
- Application audio sessions exist only while Windows considers the application to have an active audio session.

Continue with [Installation & Quick Start](EN-Installation-and-Quick-Start).

