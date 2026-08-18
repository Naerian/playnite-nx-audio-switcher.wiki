# Game Profiles

Game profiles let Audio Switcher prepare Windows audio automatically when a specific game starts.

## Configure a profile

Open a game's context menu in Desktop or Fullscreen mode and select **Audio Switcher**. A profile can contain:

- An output device.
- An input/recording device.
- A game session volume.
- An optional audio process used to identify the correct Windows mixer session.
- A Spatial Sound mode when the experimental integration is enabled.

The current or assigned option is marked in each submenu. Use **Reset game profile** to remove every Audio Switcher setting saved for that game. Audio Switcher asks for confirmation and explains that this context-menu action is applied immediately.

## Central profile manager

Open `Add-ons > Extension settings > Generic > Audio Switcher > General > Game profiles` to review every saved profile in one place. Each row can change the output, input, Spatial Sound mode, and game volume, or mark the complete profile for removal after confirmation. Changes are committed only when the settings dialog is saved; canceling the dialog restores any profile removed only from the on-screen list. Profiles whose game has been removed from the Playnite library remain visible as unknown games so they can be cleaned up safely.

The same row contains an optional **Audio process** selector. Use **Browse** to select a known `.exe` while the game is closed, or start the game, make it produce sound, press **Detect**, and select the executable that owns its active session. Keep **Automatic detection** for games that already work normally.

## Associate an audio process from the game menu

This is the recommended method for launchers, emulators, and games whose volume profile cannot find the correct session:

1. Open the game's context menu and choose `Audio Switcher > Audio process`, directly below **Game volume**.
2. Select **Choose executable...** to browse from a known game installation directory without starting the game.
3. Alternatively, start the game, wait until it produces sound, reopen the same menu, and select one of the active sessions. Audio Switcher marks a process as **Recommended** when it belongs to the running game's process tree or installation directory.

Detected entries contain only active Windows playback sessions, and Playnite's own process is excluded. Direct selection accepts any `.exe`, even when it is not running. Either method creates a game profile automatically when none exists. Choose **Automatic detection** in the same menu to remove only the manual association without deleting the rest of the profile.

Direct selection is useful when you already know the real executable. Active detection is safer when a launcher starts another program, such as `Game-Win64-Shipping.exe`, because selecting the launcher itself would not match the session that produces the sound.

The association affects only the saved game-session volume. Output, input, and Spatial Sound assignments continue to work independently. If the configured process is not active at launch, Audio Switcher safely falls back to its normal automatic detection.

## Launch behavior

When Playnite starts the game, Audio Switcher applies the saved output and input devices first. It then looks for the game's Windows mixer session and applies the configured game volume.

Game audio sessions are not always created immediately. Audio Switcher retries after launch and follows the process started by Playnite, child processes, processes in the game's installation directory, and newly created mixer sessions. This covers common launcher and Steam flows without changing unrelated applications.

When a manual audio process is configured, Audio Switcher looks for that executable first. All matching active sessions receive the saved game volume; automatic detection remains the fallback when no match exists.

## Restore behavior

If **Restore previous devices after the game closes** is enabled, Audio Switcher restores the output and input devices that were active before the profile was applied.

Windows may remember an application's mixer volume after the process closes. A saved game volume is applied again on the next launch, but Audio Switcher does not restore an earlier per-application mixer value when the game stops.

## If no device is assigned

An unassigned output or input is left unchanged. The game therefore uses the Windows default device active at launch, including any preferred global output or input applied when Playnite started.

If an assigned device is disabled, disconnected, or no longer present, Audio Switcher leaves the current Windows default unchanged and logs the fallback instead of failing the complete profile.

## Games that ignore a device change

Some games open their audio device only during startup. Configure the profile before launching the game. If a running game does not move after a manual switch, restart it.
