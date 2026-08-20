# Troubleshooting & FAQ

## A device does not appear

Confirm that it is enabled and active in Windows. From 1.15.3, Overview, Fullscreen, and the Desktop indicator also refresh when Windows reports an endpoint added, removed, enabled or disabled, or a new default. You can still reopen the Audio Switcher menu or settings, or use **Refresh audio**. Check whether the device is hidden in **Devices > Output** or **Devices > Input**.

Audio Switcher lists live Windows endpoints. A disconnected or not-present device is hidden from Desktop **Devices** and from normal menus until Windows reports it again. Endpoints disabled in Windows Sound settings are also hidden by default; enable **Show devices disabled by Windows** on that Output or Input page to see them.

If Desktop **System devices** is empty while the Windows tray or Fullscreen still shows speakers, update to 1.15.2 or later. That build also restores device lists when Playnite Sounds (NAudio) is loaded. Avoid running Playnite as Administrator, and check Playnite.log for `Audio Switcher output enumeration`.

## My wireless headset does not show a battery level

Audio Switcher first checks generic battery properties published by Windows. It then examines the Bluetooth PnP service nodes associated with the same physical device container, including the battery byte used by Windows 11 Bluetooth settings. Finally, it checks read-only standard HID battery controls such as Generic Device Controls `Battery Strength` and Battery System state-of-charge/capacity fields. Some Bluetooth headsets and USB receivers support one of these routes, while many receivers use undocumented vendor protocols. If no safe source provides a value, device cards and the summary use an em dash. The Desktop top bar shows its configured icon; even when **Show percentage instead of the icon** is selected, that icon returns as the fallback when no real reading exists. The independently configured Fullscreen widget can hide itself instead of showing an unreliable estimate. Reconnect the device and use **Refresh audio** to request an immediate update; otherwise battery data refreshes automatically about once per minute.

The maintenance audio-session diagnostic includes each audio container, the selected battery provider, matching Bluetooth PnP node, HID VID/PID and the standard battery controls discovered. This information can be used to add safe model-specific providers. Audio Switcher never sends unknown vendor commands as part of automatic battery polling.

## Windows has no default microphone

Audio Switcher supports this state. Input options can be omitted until an active recording endpoint exists; output switching and the rest of the game menu should continue working. Update to the latest release if opening a game menu throws an error related to `GetDefaultRecordingDevice` or `0x80070490`.

## A game volume profile is not applied

Wait a few seconds after launch because Windows may create the mixer session late. If it still fails:

1. Open Desktop Audio Switcher maintenance tools.
2. Export audio session diagnostics while the game is running and producing sound.
3. Check whether the report contains the expected game, launcher, or child process.
4. While the game is producing sound, use `Audio Switcher > Audio process` in its context menu and select the matching executable. Prefer an entry marked **Recommended**.
5. If it still fails, include the report and Playnite logs in a GitHub issue.

The manual association is optional and only targets the game-volume part of the profile. If the saved executable is unavailable during a later launch, Audio Switcher falls back to automatic session detection.

## The current game slider is unavailable

No matching Windows audio session exists yet. The game must be running and usually must have produced sound. A launcher can also delay or replace the final process.

## Spotify, a browser, or UniPlaySong does not appear

The application must expose a normal active Windows playback session. Start playback, refresh media sessions, and export diagnostics if it remains absent.

Audio Switcher intentionally filters Playnite and several common launcher or system sessions. UniPlaySong can be controlled when its playback is exposed through a normal Core Audio session, whether the owner is its own process or a Playnite process that can be distinguished safely.

## I see Chrome but not the website or song

This is expected. Windows Core Audio identifies the browser application/session, not a reliable tab title or Now Playing record. Multiple browser sessions can be grouped under one row.

## A custom Slider displays volume but does not change it

Use a writable property with `Mode=TwoWay`:

```xml
<Slider Value="{PluginSettings Plugin=AudioSwitcher, Path=CurrentVolumePercent, Mode=TwoWay}" />
```

For the best controller behavior, use the bundled volume controls.

## A custom Fullscreen panel cannot be navigated

Make the panel a focus scope and contain directional navigation. Use `AudioSwitcher_DeviceList` or the other bundled controls when possible. See [Theme Integration](EN-Theme-Integration).

## The controller shortcut does nothing

Verify that it is enabled, Playnite is receiving controller input, and at least two eligible visible output devices exist. The default combination is `Back + RB`.

## Spatial Sound does not change

Confirm that the executable path still exists. Test the exact command directly with SoundVolumeView or svcl. The accepted mode text can differ from Windows' display label; for example, SoundVolumeView commonly expects `Windows Sonic`.

## Where are settings stored?

Playnite stores plugin data under its extension data directory using the Audio Switcher add-on ID. Use the built-in backup action instead of manually copying individual files.

## Does Audio Switcher modify or disable Windows devices?

No. It changes default endpoint selection and endpoint/session volume. Hiding a device only removes it from Audio Switcher lists.

