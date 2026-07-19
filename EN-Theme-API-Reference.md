# Theme API Reference

## API version and capabilities

`ApiVersion` identifies the formal theme contract. Audio Switcher 1.9.0 exposes API version `1.1.0`. Themes can check `SupportsOutputDevices`, `SupportsInputDevices`, `SupportsMasterVolume`, `SupportsInputVolume`, `SupportsGameVolume`, `SupportsMediaSessions`, `SupportsSpatialSound`, `SupportsDeviceStates`, `SupportsKnownDevices`, and `SupportsAvailabilityStates` before showing an optional integration.

Bindings use this form:

```xml
{PluginSettings Plugin=AudioSwitcher, Path=PropertyName}
```

## Registered custom controls

Use them as `<ContentControl x:Name="AudioSwitcher_<Name>" />`.

| Name | Description |
| --- | --- |
| `AudioSwitcherButton` | Compact quick-switch button. |
| `AudioDeviceSelector` | Dropdown output selector. |
| `CurrentDevice` | Read-only current output display. |
| `OpenSelectorButton` | Icon-only selector toggle. |
| `DeviceList` | Controller-friendly output list. |
| `VolumeSlider` | Output volume slider. |
| `InputDeviceList` | Controller-friendly input list. |
| `InputVolumeSlider` | Input volume slider. |
| `GameVolumeSlider` | Current game volume slider. |
| `OutputWidget` | Compact output widget. |
| `InputWidget` | Compact input widget. |
| `GameVolumeWidget` | Compact game session widget. |
| `MediaSessionList` | Selectable media session list. |
| `MediaVolumeSlider` | Selected media session slider. |
| `MediaWidget` | Compact selected media widget. |
| `MediaMixer` | All detected media apps with individual sliders. |

## Output properties

`CurrentDeviceId`, `CurrentDeviceName`, `CurrentDeviceLabel`, `CurrentDeviceIconGeometry`, `CurrentVolume`, `CurrentVolumePercent`, `CurrentVolumeLabel`, `IsMuted`, `IsOutputMuted`, `CurrentOutputVolumeIconGeometry`, `Devices`, `AllDevices`, `KnownDevices`, `HasDevices`, `HasDefaultOutputDevice`, `IsOutputVolumeAvailable`, and `HasUnavailableOutputDevices`.

## Input properties

`CurrentInputDeviceId`, `CurrentInputDeviceName`, `CurrentInputDeviceLabel`, `CurrentInputDeviceIconGeometry`, `CurrentInputVolume`, `CurrentInputVolumePercent`, `CurrentInputVolumeLabel`, `IsInputMuted`, `CurrentInputVolumeIconGeometry`, `InputDevices`, `AllInputDevices`, `KnownInputDevices`, `HasInputDevices`, `HasDefaultInputDevice`, `IsInputVolumeAvailable`, and `HasUnavailableInputDevices`.

## Current game properties

`CurrentGameName`, `CurrentGameProcessName`, `CurrentGameProcessPath`, `CurrentGameSessionName`, `CurrentGameSessionIconPath`, `GameSessionStatusLabel`, `CurrentGameVolume`, `CurrentGameVolumePercent`, `CurrentGameVolumeLabel`, `IsGameMuted`, `CurrentGameVolumeIconGeometry`, `HasRunningGame`, and `HasActiveGameAudioSession`.

Use Playnite's own game data for cover art and library metadata. Audio Switcher exposes the matched Windows session and process, not a replacement game model.

## Media properties

`MediaSessions`, `CurrentMediaSessionId`, `CurrentMediaSessionName`, `CurrentMediaSessionProcessName`, `CurrentMediaSessionProcessPath`, `CurrentMediaSessionIconPath`, `CurrentMediaSessionVolume`, `CurrentMediaSessionVolumePercent`, `CurrentMediaSessionVolumeLabel`, `IsCurrentMediaSessionMuted`, `CurrentMediaSessionVolumeIconGeometry`, `HasMediaSessions`, and `HasSelectedMediaSession`.

## Selector, status, and settings properties

`IsSelectorOpen`, `HighlightedDeviceIndex`, `LastChangeType`, `LastChangeMessage`, `LastChangeAt`, `LastChangeIconGeometry`, `VolumeStepPercent`, `HasAudioError`, and `LastAudioError`.

## Writable properties

The following properties can be used with `Mode=TwoWay`:

- `CurrentVolume` from 0.0 to 1.0.
- `CurrentVolumePercent` from 0 to 100.
- `CurrentInputVolume` from 0.0 to 1.0.
- `CurrentInputVolumePercent` from 0 to 100.
- `CurrentGameVolume` from 0.0 to 1.0.
- `CurrentGameVolumePercent` from 0 to 100.
- `CurrentMediaSessionVolume` from 0.0 to 1.0.
- `CurrentMediaSessionVolumePercent` from 0 to 100.
- `VolumeStepPercent` from 1 to 50.

## Device item fields

Items in `Devices`, `AllDevices`, `KnownDevices`, `InputDevices`, `AllInputDevices`, and `KnownInputDevices` expose:

`Id`, `Name`, `WindowsName`, `DisplayName`, `Icon`, `IconGeometry`, `IsVisible`, `IsCurrent`, `IsHighlighted`, `CurrentMarker`, `State`, `StateName`, `Status`, and `IsAvailable`.

`Devices` and `InputDevices` contain only visible active devices. `AllDevices` and `AllInputDevices` also include active devices hidden by the user. `KnownDevices` and `KnownInputDevices` additionally include endpoints that Windows reports as disabled, unplugged, not present, or otherwise unavailable.

## Media item fields

Items in `MediaSessions` expose:

`Id`, `Name`, `ProcessName`, `ProcessPath`, `IconPath`, `AppIconPath`, `ShowIcon`, `DisplayName`, `VolumePercent`, `Volume`, `VolumeLabel`, `IsMuted`, `IconGeometry`, `IsCurrent`, `CurrentMarker`, `SetVolumeCommand`, `VolumeUpCommand`, `VolumeDownCommand`, and `ToggleMuteCommand`.

A visible item can represent a group of sessions from the same application. Commands using its `Id` act on every underlying session in that group.

`VolumePercent` and `Volume` are writable. A two-way binding changes the corresponding Windows sessions through Audio Switcher's deferred writer. The per-item commands always target that item and do not require changing `CurrentMediaSessionId`. Existing items are updated in place so a theme can retain controller focus while values change.

`MediaSessions` is monitored automatically while Playnite is running. Applications opened or closed after a custom overlay has loaded are added or removed without recreating the collection. `RefreshMediaSessionsCommand` remains available when a theme needs an immediate manual refresh.

## Commands

Output and selector:

`ToggleSelectorCommand`, `OpenSelectorCommand`, `CloseSelectorCommand`, `NextDeviceCommand`, `RefreshDevicesCommand`, `SetDeviceCommand`, `VolumeUpCommand`, `VolumeDownCommand`, `SetVolumeCommand`, `ToggleMuteCommand`, and `RefreshVolumeCommand`.

Input:

`RefreshInputDevicesCommand`, `SetInputDeviceCommand`, `InputVolumeUpCommand`, `InputVolumeDownCommand`, `SetInputVolumeCommand`, `ToggleInputMuteCommand`, and `RefreshInputVolumeCommand`.

Current game:

`GameVolumeUpCommand`, `GameVolumeDownCommand`, `SetGameVolumeCommand`, `ToggleGameMuteCommand`, and `RefreshGameVolumeCommand`.

Media:

`RefreshMediaSessionsCommand`, `SetMediaSessionCommand`, `MediaSessionVolumeUpCommand`, `MediaSessionVolumeDownCommand`, `SetMediaSessionVolumeCommand`, and `ToggleMediaSessionMuteCommand`.

`SetDeviceCommand` and `SetInputDeviceCommand` expect a device `Id`. `SetMediaSessionCommand` expects a media item `Id`. Volume commands accept a 0.0-1.0 scalar or a 0-100 value.

`MediaSessionVolumeUpCommand`, `MediaSessionVolumeDownCommand`, and `ToggleMediaSessionMuteCommand` optionally accept a media item `Id` as `CommandParameter`. Without a parameter, they continue to control the selected media session.
