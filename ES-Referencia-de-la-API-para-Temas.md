# Referencia de la API para temas

## Versión y capacidades de la API

`ApiVersion` identifica el contrato formal para temas. Audio Switcher expone la versión de API `1.4.0`. Un tema puede comprobar `SupportsOutputDevices`, `SupportsInputDevices`, `SupportsMasterVolume`, `SupportsInputVolume`, `SupportsGameVolume`, `SupportsMediaSessions`, `SupportsSpatialSound`, `SupportsDeviceStates`, `SupportsKnownDevices`, `SupportsAvailabilityStates`, `SupportsDeviceBattery`, `SupportsDesktopIndicatorConfiguration` y `SupportsDesktopBatteryColor` antes de mostrar una integración opcional.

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
| `BatteryWidget` | Indicador configurable de batería de la salida actual. |
| `InputWidget` | Widget compacto de entrada. |
| `GameVolumeWidget` | Widget compacto de la sesión del juego. |
| `MediaSessionList` | Lista seleccionable de sesiones multimedia. |
| `MediaVolumeSlider` | Slider de la sesión multimedia seleccionada. |
| `MediaWidget` | Widget compacto de la sesión multimedia. |
| `MediaMixer` | Aplicaciones multimedia detectadas con sliders individuales. |

## Propiedades de salida

`CurrentDeviceId`, `CurrentDeviceName`, `CurrentDeviceLabel`, `CurrentDeviceIconGeometry`, `CurrentDeviceBatteryPercent`, `CurrentDeviceBatteryLabel`, `HasCurrentDeviceBattery`, `IsCurrentDeviceBatteryCharging`, `CurrentVolume`, `CurrentVolumePercent`, `CurrentVolumeLabel`, `CurrentOutputStatusLabel`, `IsMuted`, `IsOutputMuted`, `CurrentOutputVolumeIconGeometry`, `Devices`, `AllDevices`, `KnownDevices`, `HasDevices`, `HasDefaultOutputDevice`, `IsOutputVolumeAvailable` y `HasUnavailableOutputDevices`.

## Propiedades de entrada

`CurrentInputDeviceId`, `CurrentInputDeviceName`, `CurrentInputDeviceLabel`, `CurrentInputDeviceIconGeometry`, `CurrentInputDeviceBatteryPercent`, `CurrentInputDeviceBatteryLabel`, `HasCurrentInputDeviceBattery`, `IsCurrentInputDeviceBatteryCharging`, `CurrentInputVolume`, `CurrentInputVolumePercent`, `CurrentInputVolumeLabel`, `CurrentInputStatusLabel`, `IsInputMuted`, `CurrentInputVolumeIconGeometry`, `InputDevices`, `AllInputDevices`, `KnownInputDevices`, `HasInputDevices`, `HasDefaultInputDevice`, `IsInputVolumeAvailable` y `HasUnavailableInputDevices`.

## Propiedades del juego actual

`CurrentGameName`, `CurrentGameProcessName`, `CurrentGameProcessPath`, `CurrentGameSessionName`, `CurrentGameSessionIconPath`, `GameSessionStatusLabel`, `CurrentGameVolume`, `CurrentGameVolumePercent`, `CurrentGameVolumeLabel`, `IsGameMuted`, `CurrentGameVolumeIconGeometry`, `HasRunningGame` y `HasActiveGameAudioSession`.

Usa los datos del propio Playnite para la portada y los metadatos. Audio Switcher expone la sesión y el proceso de Windows asociados, no un modelo de juego alternativo.

## Propiedades multimedia

`MediaSessions`, `CurrentMediaSessionId`, `CurrentMediaSessionName`, `CurrentMediaSessionProcessName`, `CurrentMediaSessionProcessPath`, `CurrentMediaSessionIconPath`, `CurrentMediaSessionVolume`, `CurrentMediaSessionVolumePercent`, `CurrentMediaSessionVolumeLabel`, `IsCurrentMediaSessionMuted`, `CurrentMediaSessionVolumeIconGeometry`, `HasMediaSessions` y `HasSelectedMediaSession`.

## Selector, estado y configuración

`IsSelectorOpen`, `HighlightedDeviceIndex`, `LastChangeType`, `LastChangeMessage`, `LastChangeAt`, `LastChangeIconGeometry`, `VolumeStepPercent`, `BatteryIndicatorIconGeometry`, `BatteryIndicatorLabel`, `ShowBatteryIndicatorIcon`, `ShowBatteryIndicatorPercentage`, `ShouldShowBatteryIndicator`, `DesktopIndicatorIconGeometry`, `ShowDesktopIndicatorIcon`, `ShowDesktopIndicatorPercentage`, `ShouldShowDesktopIndicator`, `DesktopIndicatorBatteryBrush`, `UseDesktopBatteryColor`, `HasAudioError` y `LastAudioError`.

## Contrato de batería

`SupportsDeviceBattery` indica que están disponibles las propiedades de batería de la API 1.2.0. No significa que el dispositivo actual tenga que informar necesariamente de su batería.

Propiedades de la salida actual:

| Propiedad | Lectura disponible | Lectura no disponible |
|---|---|---|
| `CurrentDeviceBatteryPercent` | Entero de `0` a `100` | `-1` |
| `CurrentDeviceBatteryLabel` | Porcentaje listo para mostrar | Cadena vacía |
| `HasCurrentDeviceBattery` | `true` | `false` |
| `IsCurrentDeviceBatteryCharging` | Estado de carga informado | `false` |

Los equivalentes para la entrada actual son `CurrentInputDeviceBatteryPercent`, `CurrentInputDeviceBatteryLabel`, `HasCurrentInputDeviceBattery` e `IsCurrentInputDeviceBatteryCharging`.

Propiedades del indicador configurado para Fullscreen:

| Propiedad | Significado |
|---|---|
| `BatteryIndicatorIconGeometry` | Icono fijo configurado, o el icono asignado/sugerido para el dispositivo de salida actual si se selecciona **Icono del dispositivo**, con el icono de altavoz predeterminado como alternativa. |
| `BatteryIndicatorLabel` | Porcentaje de la salida actual, o un guion largo cuando no está disponible. |
| `ShowBatteryIndicatorIcon` | `false` en el modo **Solo porcentaje**. |
| `ShowBatteryIndicatorPercentage` | `false` en el modo **Solo icono**. |
| `ShouldShowBatteryIndicator` | Respeta la opción de Fullscreen «ocultar cuando no esté disponible». |

El control incluido `AudioSwitcher_BatteryWidget` consume estas propiedades y la configuración independiente de Fullscreen.

Propiedades configuradas de la barra superior de Desktop añadidas en la API 1.3.0:

| Propiedad | Significado |
|---|---|
| `DesktopIndicatorIconGeometry` | Icono fijo o del dispositivo actual ya resuelto, con el altavoz predeterminado como última alternativa. |
| `ShowDesktopIndicatorIcon` | Indica si el modo configurado para Desktop debe mostrar ahora el icono. |
| `ShowDesktopIndicatorPercentage` | Indica si debe mostrarse ahora un porcentaje real de batería. |
| `ShouldShowDesktopIndicator` | Indica si el elemento de Desktop tiene contenido y debe permanecer visible. |
| `DesktopIndicatorBatteryBrush` | Color semántico de batería: rojo al 0 %, naranja del 1 % al 20 %, amarillo del 21 % al 50 % y verde del 51 % al 100 % o mientras carga. |
| `UseDesktopBatteryColor` | Solo vale `true` cuando el usuario activa el color semántico y existe una lectura real de batería. |

Las cuatro primeras propiedades se añadieron en la API 1.3.0; el color y su estado se incorporan en la API 1.4.0. El modo de Desktop es independiente de Fullscreen. **Mostrar porcentaje en lugar del icono** muestra solo el porcentaje cuando está disponible y recupera el icono cuando no lo está. El tooltip del elemento muestra el dispositivo de salida actual y, al pulsarlo, abre la configuración del plugin.

Los datos de batería se actualizan aproximadamente una vez por minuto. El proveedor no forma parte del contrato para temas: las propiedades genéricas de dispositivos de Windows, los dispositivos Bluetooth PnP emparejados, HID estándar y los proveedores futuros rellenan los mismos campos públicos. El diagnóstico expone la fuente real cuando sea necesario investigar problemas.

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

`Id`, `Name`, `WindowsName`, `DisplayName`, `Icon`, `IconGeometry`, `IsVisible`, `IsCurrent`, `IsHighlighted`, `CurrentMarker`, `State`, `StateName`, `Status`, `IsAvailable`, `BatteryPercent`, `BatteryLabel`, `HasBattery` e `IsBatteryCharging`.

`BatteryPercent` vale `-1` y `BatteryLabel` está vacío cuando Windows no comunica una batería. Usa `HasBattery` para controlar la visibilidad. `BatteryLabel` contiene un porcentaje listo para mostrar y un indicador de carga cuando corresponde. Los valores se actualizan automáticamente aproximadamente una vez por minuto.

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




