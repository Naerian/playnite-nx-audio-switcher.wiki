# Volume & Media Sessions

Audio Switcher controls four different Windows audio targets: the default output, the default recording input, the current game session, and background media sessions.

## Output and input volume

Each output or input device can have an optional preferred volume in extension settings. That value is applied when Audio Switcher activates the device.

Themes can also control the current default devices in real time with writable volume properties, commands, or the bundled sliders.

## Volume step

**Volume step** lives under **General > Fullscreen**. It defines how many percentage points are changed by theme volume buttons and by left/right navigation on bundled Fullscreen sliders. The supported range is 1 to 50 percent. Theme developers can expose the writable `VolumeStepPercent` property in their own settings screen.

## Current game volume

The game volume integration targets the Windows mixer session matched to the game currently running through Playnite. It does not change the master Windows volume.

`AudioSwitcher_GameVolumeSlider` is disabled or unavailable until Windows creates a matching session. Themes can use `HasActiveGameAudioSession` and `GameSessionStatusLabel` to communicate that state.

## Background media mixer

Audio Switcher can expose active non-game playback sessions such as Spotify, browsers, YouTube, or UniPlaySong.

- `AudioSwitcher_MediaMixer` shows every detected media application with its own slider.
- `AudioSwitcher_MediaSessionList` lets a theme select one session.
- `AudioSwitcher_MediaVolumeSlider` controls the selected session.
- `AudioSwitcher_MediaWidget` provides a compact selected-session view.

## Browser grouping

Windows normally identifies browser audio by process or application, not by tab or website. When grouping is enabled, multiple Chrome, Edge, or Firefox sessions appear as one application row and its controls affect every underlying session in that group.

Audio Switcher does not attempt to show song, artist, website, or browser-tab metadata. That remains the responsibility of the playback application or a dedicated media extension.

## Application icons

The **Fullscreen media** option under **General > Fullscreen** controls whether bundled media controls try to extract and display the real application icon. If disabled, the mixer shows application names and controls without icons. Some packaged or protected applications may not expose an icon path.

See [Theme Integration](EN-Theme-Integration) for XAML examples.

