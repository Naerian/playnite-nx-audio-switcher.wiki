# Fullscreen & Controller

## Native Fullscreen menu

Open `Main menu > Extensions > Audio Switcher`.

- **Choose output device** lists visible active playback devices.
- **Choose input device** lists visible active recording devices.
- The current device is marked with a check.
- Friendly names replace the original Windows name when configured.

The native Playnite menu is text-only. Custom device icons are available to themes but are not rendered in this menu.

## Preferred devices

Preferred devices are global rather than Fullscreen-only. Choose an optional output in **Devices > Output** and input in **Devices > Input**. Audio Switcher applies them when Playnite starts in either mode; per-game profiles can still override them temporarily.

## Optional controller shortcut

The `Back + RB` shortcut is disabled by default. Enable it under **General > Fullscreen**. When enabled, it cycles through visible output devices.

- With **Quick switch all devices** enabled, every visible output device participates.
- With it disabled, only visible devices with a custom name participate.
- At least two matching devices are required.

The shortcut acts only while Playnite receives the controller input. Themes can provide a more visible selector by embedding the bundled controls described in [Theme Integration](EN-Theme-Integration).

## Volume controls

Repeated volume actions are intentionally not placed in the native Fullscreen extension menu because Playnite closes that menu after an action. Fullscreen themes can embed controller-friendly output, input, game, and media sliders instead.

