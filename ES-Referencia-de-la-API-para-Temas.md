# Referencia de la API para temas

## Versión y capacidades de la API

`ApiVersion` identifica el contrato formal para temas. Audio Switcher 1.9.0 expone la versión de API `1.1.0`. Un tema puede comprobar `SupportsOutputDevices`, `SupportsInputDevices`, `SupportsMasterVolume`, `SupportsInputVolume`, `SupportsGameVolume`, `SupportsMediaSessions`, `SupportsSpatialSound`, `SupportsDeviceStates`, `SupportsKnownDevices` y `SupportsAvailabilityStates` antes de mostrar una integración opcional.

Los enlaces usan este formato:

```xml
{PluginSettings Plugin=AudioSwitcher, Path=NombreDePropiedad}
```

## Controles personalizados registrados

Úsalos como `<ContentControl x:Name="AudioSwitcher_<Nombre>" />`.

| Nombre | Descripción |
| --- | --- |
| `AudioSwitcherButton` | Botón compacto de alternancia rápida. |
| `AudioDeviceSelector` | Selector desplegable de salida. |
| `CurrentDevice` | Vista de solo lectura de la salida actual. |
| `OpenSelectorButton` | Botón de icono para abrir o cerrar el selector. |
| `DeviceList` | Lista de salidas preparada para mando. |
| `VolumeSlider` | Slider de volumen de salida. |
| `InputDeviceList` | Lista de entradas preparada para mando. |
| `InputVolumeSlider` | Slider de volumen de entrada. |
| `GameVolumeSlider` | Slider de volumen del juego actual. |
| `OutputWidget` | Widget compacto de salida. |
| `InputWidget` | Widget compacto de entrada. |
| `GameVolumeWidget` | Widget compacto de la sesión del juego. |
| `MediaSessionList` | Lista seleccionable de sesiones multimedia. |
| `MediaVolumeSlider` | Slider de la sesión multimedia seleccionada. |
| `MediaWidget` | Widget compacto de la sesión multimedia. |
| `MediaMixer` | Aplicaciones multimedia detectadas con sliders individuales. |

## Propiedades de salida

`CurrentDeviceId`, `CurrentDeviceName`, `CurrentDeviceLabel`, `CurrentDeviceIconGeometry`, `CurrentVolume`, `CurrentVolumePercent`, `CurrentVolumeLabel`, `IsMuted`, `IsOutputMuted`, `CurrentOutputVolumeIconGeometry`, `Devices`, `AllDevices`, `KnownDevices`, `HasDevices`, `HasDefaultOutputDevice`, `IsOutputVolumeAvailable` y `HasUnavailableOutputDevices`.

## Propiedades de entrada

`CurrentInputDeviceId`, `CurrentInputDeviceName`, `CurrentInputDeviceLabel`, `CurrentInputDeviceIconGeometry`, `CurrentInputVolume`, `CurrentInputVolumePercent`, `CurrentInputVolumeLabel`, `IsInputMuted`, `CurrentInputVolumeIconGeometry`, `InputDevices`, `AllInputDevices`, `KnownInputDevices`, `HasInputDevices`, `HasDefaultInputDevice`, `IsInputVolumeAvailable` y `HasUnavailableInputDevices`.

## Propiedades del juego actual

`CurrentGameName`, `CurrentGameProcessName`, `CurrentGameProcessPath`, `CurrentGameSessionName`, `CurrentGameSessionIconPath`, `GameSessionStatusLabel`, `CurrentGameVolume`, `CurrentGameVolumePercent`, `CurrentGameVolumeLabel`, `IsGameMuted`, `CurrentGameVolumeIconGeometry`, `HasRunningGame` y `HasActiveGameAudioSession`.

Usa los datos del propio Playnite para la portada y los metadatos. Audio Switcher expone la sesión y el proceso de Windows asociados, no un modelo de juego alternativo.

## Propiedades multimedia

`MediaSessions`, `CurrentMediaSessionId`, `CurrentMediaSessionName`, `CurrentMediaSessionProcessName`, `CurrentMediaSessionProcessPath`, `CurrentMediaSessionIconPath`, `CurrentMediaSessionVolume`, `CurrentMediaSessionVolumePercent`, `CurrentMediaSessionVolumeLabel`, `IsCurrentMediaSessionMuted`, `CurrentMediaSessionVolumeIconGeometry`, `HasMediaSessions` y `HasSelectedMediaSession`.

## Selector, estado y configuración

`IsSelectorOpen`, `HighlightedDeviceIndex`, `LastChangeType`, `LastChangeMessage`, `LastChangeAt`, `LastChangeIconGeometry`, `VolumeStepPercent`, `HasAudioError` y `LastAudioError`.

## Propiedades editables

Las siguientes propiedades admiten `Mode=TwoWay`:

- `CurrentVolume`, de 0.0 a 1.0.
- `CurrentVolumePercent`, de 0 a 100.
- `CurrentInputVolume`, de 0.0 a 1.0.
- `CurrentInputVolumePercent`, de 0 a 100.
- `CurrentGameVolume`, de 0.0 a 1.0.
- `CurrentGameVolumePercent`, de 0 a 100.
- `CurrentMediaSessionVolume`, de 0.0 a 1.0.
- `CurrentMediaSessionVolumePercent`, de 0 a 100.
- `VolumeStepPercent`, de 1 a 50.

## Campos de los dispositivos

Los elementos de `Devices`, `AllDevices`, `KnownDevices`, `InputDevices`, `AllInputDevices` y `KnownInputDevices` exponen:

`Id`, `Name`, `WindowsName`, `DisplayName`, `Icon`, `IconGeometry`, `IsVisible`, `IsCurrent`, `IsHighlighted`, `CurrentMarker`, `State`, `StateName`, `Status` e `IsAvailable`.

`Devices` e `InputDevices` solo contienen dispositivos activos visibles. `AllDevices` y `AllInputDevices` también incluyen los activos que el usuario ha ocultado. `KnownDevices` y `KnownInputDevices` añaden los endpoints que Windows comunica como deshabilitados, desconectados, no presentes o no disponibles.

## Campos de las sesiones multimedia

Los elementos de `MediaSessions` exponen:

`Id`, `Name`, `ProcessName`, `ProcessPath`, `IconPath`, `AppIconPath`, `ShowIcon`, `DisplayName`, `VolumePercent`, `Volume`, `VolumeLabel`, `IsMuted`, `IconGeometry`, `IsCurrent`, `CurrentMarker`, `SetVolumeCommand`, `VolumeUpCommand`, `VolumeDownCommand` y `ToggleMuteCommand`.

Un elemento visible puede representar un grupo de sesiones de la misma aplicación. Los comandos que reciben su `Id` actúan sobre todas las sesiones incluidas.

`VolumePercent` y `Volume` son editables. Un enlace bidireccional modifica las sesiones correspondientes de Windows mediante la escritura diferida de Audio Switcher. Los comandos de cada elemento siempre actúan sobre ese elemento y no requieren cambiar `CurrentMediaSessionId`. Los elementos existentes se actualizan en el sitio para que el tema conserve el foco del mando mientras cambian los valores.

`MediaSessions` se supervisa automáticamente mientras Playnite está abierto. Las aplicaciones abiertas o cerradas después de cargar un overlay personalizado se añaden o eliminan sin reconstruir la colección. `RefreshMediaSessionsCommand` sigue disponible cuando un tema necesita un refresco manual inmediato.

## Comandos

Salida y selector:

`ToggleSelectorCommand`, `OpenSelectorCommand`, `CloseSelectorCommand`, `NextDeviceCommand`, `RefreshDevicesCommand`, `SetDeviceCommand`, `VolumeUpCommand`, `VolumeDownCommand`, `SetVolumeCommand`, `ToggleMuteCommand` y `RefreshVolumeCommand`.

Entrada:

`RefreshInputDevicesCommand`, `SetInputDeviceCommand`, `InputVolumeUpCommand`, `InputVolumeDownCommand`, `SetInputVolumeCommand`, `ToggleInputMuteCommand` y `RefreshInputVolumeCommand`.

Juego actual:

`GameVolumeUpCommand`, `GameVolumeDownCommand`, `SetGameVolumeCommand`, `ToggleGameMuteCommand` y `RefreshGameVolumeCommand`.

Multimedia:

`RefreshMediaSessionsCommand`, `SetMediaSessionCommand`, `MediaSessionVolumeUpCommand`, `MediaSessionVolumeDownCommand`, `SetMediaSessionVolumeCommand` y `ToggleMediaSessionMuteCommand`.

`SetDeviceCommand` y `SetInputDeviceCommand` esperan un `Id` de dispositivo. `SetMediaSessionCommand` espera el `Id` de un elemento multimedia. Los comandos de volumen aceptan un escalar de 0.0 a 1.0 o un valor de 0 a 100.

`MediaSessionVolumeUpCommand`, `MediaSessionVolumeDownCommand` y `ToggleMediaSessionMuteCommand` aceptan opcionalmente el `Id` de un elemento multimedia como `CommandParameter`. Sin parámetro, siguen controlando la sesión multimedia seleccionada.




