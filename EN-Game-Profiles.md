# Game Profiles

Game profiles let Audio Switcher prepare Windows audio automatically when a specific game starts.

## Configure a profile

Open a game's context menu in Desktop or Fullscreen mode and select **Audio Switcher**. A profile can contain:

- An output device.
- An input/recording device.
- A game session volume.
- A Spatial Sound mode when the experimental integration is enabled.

The current or assigned option is marked in each submenu. Use **Reset game profile** to remove every Audio Switcher setting saved for that game.

## Central profile manager

Open `Add-ons > Extension settings > Generic > Audio Switcher > Game profiles` to review every saved profile in one place. Each row can change the output, input, Spatial Sound mode, and game volume, or remove the complete profile. Changes are committed only when the settings dialog is saved. Profiles whose game has been removed from the Playnite library remain visible as unknown games so they can be cleaned up safely.

## Launch behavior

When Playnite starts the game, Audio Switcher applies the saved output and input devices first. It then looks for the game's Windows mixer session and applies the configured game volume.

Game audio sessions are not always created immediately. Audio Switcher retries after launch and follows the process started by Playnite, child processes, processes in the game's installation directory, and newly created mixer sessions. This covers common launcher and Steam flows without changing unrelated applications.

## Restore behavior

If **Restore previous devices after the game closes** is enabled, Audio Switcher restores the output and input devices that were active before the profile was applied.

Windows may remember an application's mixer volume after the process closes. A saved game volume is applied again on the next launch, but Audio Switcher does not restore an earlier per-application mixer value when the game stops.

## If no device is assigned

An unassigned output or input is left unchanged. The game therefore uses the Windows default device active at launch, including a preferred Fullscreen output if one was applied.

If an assigned device is disabled, disconnected, or no longer present, Audio Switcher leaves the current Windows default unchanged and logs the fallback instead of failing the complete profile.

## Games that ignore a device change

Some games open their audio device only during startup. Configure the profile before launching the game. If a running game does not move after a manual switch, restart it.
