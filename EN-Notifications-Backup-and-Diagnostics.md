# Notifications, Backup & Diagnostics

## Notifications

The **Notifications** settings tab contains a master switch. Open **Notifications by change type** for separate categories:

- Output device changes.
- Input device changes.
- Volume changes.
- Mute changes.
- Game profile changes.
- Spatial Sound changes.
- Diagnostic exports.

Disabling normal informational notifications does not suppress important error messages. When a game profile changes several settings at launch, Audio Switcher groups the result into one profile notification.

## Export audio session diagnostics

Open Audio Switcher in Desktop mode and use **Maintenance > Audio session diagnostics**.

The exported text report describes the playback sessions visible to Audio Switcher, including process ID, process name, executable path, session display name, icon path, volume, and mute state. Use it when:

- A per-game volume profile stays at the wrong value.
- A current-game theme slider cannot find the game.
- A media application does not appear in the media mixer.
- A launcher creates a different process than expected.

Review the report before sharing it because executable paths can include your Windows user name or folder structure.

## Export a backup

Use **Maintenance > Backup and restore > Export settings backup** to create a JSON file containing Audio Switcher settings, device customizations, and per-game profiles.

## Restore a backup

Use **Import settings backup** and select a backup created by Audio Switcher. The imported configuration replaces the corresponding saved settings and profiles. Review device assignments afterward if Windows or a driver has recreated a device with a different identifier.

Keep a backup before major device, driver, or Windows changes.

