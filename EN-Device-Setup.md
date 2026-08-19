# Device Setup

Open `Add-ons > Extension settings > Generic > Audio Switcher`.

## Output devices

The **Devices > Output** page lists Windows playback devices. For each device you can configure:

- A friendly name used by Audio Switcher instead of the Windows name.
- An optional bundled icon.
- Whether the device is visible in normal Audio Switcher lists.
- An optional custom volume that is applied when the device becomes the default output.

The original Windows name remains visible in settings so you can identify the hardware.

At the top of the page, **Preferred output device** can select the output Audio Switcher applies whenever Playnite starts. Choose **Keep the Windows default** if Audio Switcher should leave the current Windows selection untouched. This also preserves a Bluetooth, streaming, or other device selected by Windows when switching between Playnite Desktop and Fullscreen.

The **System devices** block keeps all endpoints in one themed card and separates them with the theme border color. Each row shows **Device**, **Status**, and **Battery** as emphasized labels. Battery values use the same semantic palette as Session Controller Manager: red at 0%, orange from 1% to 20%, yellow from 21% to 50%, and green from 51% to 100% or while charging. An unavailable reading uses neutral gray. Labels keep the active theme text color while only the battery value is color-coded, improving readability across themes.

Each row also shows the endpoint state reported by Windows. **System devices** follows the live Windows list used by Fullscreen: **Available**, **Disabled**, and unknown endpoints appear here. **Disconnected** and **Not present** devices stay hidden until Windows reports them again. Custom names, icons, and visibility are remembered for when they return. Battery is shown only for available devices, so a disconnected headset does not keep a stale percentage.

## Input devices

The **Devices > Input** page uses the same model for microphones, headset microphones, webcams, capture cards, and virtual recording devices. It supports friendly names, icons, visibility, and a custom input level.

Its **Preferred input device** selector works the same way at Playnite startup. Per-game output and input assignments can temporarily override these global preferences. With restore enabled, closing the game returns to the devices that were active before the profile was applied.

## Hidden devices

Hidden devices are removed from the native extension menus, controller quick switch, and normal theme collections. They are not disabled in Windows.

Theme developers can still access active hidden devices through `AllDevices` and `AllInputDevices` when they intentionally build an advanced management screen.

`KnownDevices` and `KnownInputDevices` additionally include inactive endpoints. Their items expose `State`, `StateName`, localized `Status`, and `IsAvailable`. Themes should only pass an item to a selection command when `IsAvailable` is true.

## Device changes made in Windows

Audio Switcher refreshes its lists when its menus and controls are opened or refreshed. Devices can disappear when disconnected or disabled. The extension treats a missing default endpoint as an unavailable device instead of a fatal error.

If a device was renamed or recreated by its driver and no longer matches a saved customization, configure the new entry and remove the obsolete one from your settings if necessary.
