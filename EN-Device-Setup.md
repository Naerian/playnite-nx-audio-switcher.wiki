# Device Setup

Open `Add-ons > Extension settings > Generic > Audio Switcher`.

## Output devices

The **Output** tab lists Windows playback devices. For each device you can configure:

- A friendly name used by Audio Switcher instead of the Windows name.
- An optional bundled icon.
- Whether the device is visible in normal Audio Switcher lists.
- An optional volume that is applied when the device becomes the default output.

The original Windows name remains visible in settings so you can identify the hardware.

## Input devices

The **Input** tab uses the same model for microphones, headset microphones, webcams, capture cards, and virtual recording devices. It supports friendly names, icons, visibility, and a default input level.

## Hidden devices

Hidden devices are removed from the native extension menus, controller quick switch, and normal theme collections. They are not disabled in Windows.

Theme developers can still access active hidden devices through `AllDevices` and `AllInputDevices` when they intentionally build an advanced management screen.

## Device changes made in Windows

Audio Switcher refreshes its lists when its menus and controls are opened or refreshed. Devices can disappear when disconnected or disabled. The extension treats a missing default endpoint as an unavailable device instead of a fatal error.

If a device was renamed or recreated by its driver and no longer matches a saved customization, configure the new entry and remove the obsolete one from your settings if necessary.

