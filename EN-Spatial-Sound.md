# Spatial Sound

Spatial Sound switching is an experimental integration for advanced users. Audio Switcher does not bundle or silently download third-party executables.

## Supported tools

- [SoundVolumeView](https://www.nirsoft.net/utils/sound_volume_view.html): NirSoft's portable Windows audio utility with a graphical interface and command-line support.
- [svcl](https://www.nirsoft.net/utils/sound_volume_command_line.html): the console-only command-line version.

Download the tool directly from NirSoft and keep it in a permanent folder.

## Configure it

1. Open Audio Switcher settings and select **General > Spatial Sound**.
2. Enable the experimental integration.
3. Use **Browse** to select `SoundVolumeView.exe` or `svcl.exe`.
4. Use the test/status action to verify that the selected executable exists and has a recognized name.
5. Open a game's `Audio Switcher > Spatial sound` submenu and select a mode.

Available profile choices include no change, off, Windows Sonic for Headphones, Dolby Atmos for Headphones, and Dolby Atmos for home theater.

## How profiles apply it

At game launch, Audio Switcher first changes the configured output device and then asks the external tool to apply Spatial Sound to the current default render device.

## Status limitation

Windows does not provide this extension with a stable public API that reports the active Spatial Sound format. The check mark represents the mode last applied by Audio Switcher during the current Playnite session. A change made in Windows settings or another program may not be reflected.

If a command does not work, verify the exact device and mode using the selected NirSoft tool outside Playnite, then export diagnostics and include the Playnite logs when reporting the problem.

