# Integración con temas Fullscreen

Audio Switcher admite dos formas de integración complementarias:

- Controles incluidos para una navegación fiable con mando y una integración rapida.
- Enlaces `PluginSettings` y comandos para disenos completamente personalizados.

El origen de configuración de Playnite es `AudioSwitcher` y la raiz expuesta es `Theme`.

## Controles incluidos

Anade un `ContentControl` cuyo `x:Name` siga el formato `AudioSwitcher_<NombreDelElemento>`:

```xml
<ContentControl x:Name="AudioSwitcher_OutputWidget" />
<ContentControl x:Name="AudioSwitcher_BatteryWidget" />
<ContentControl x:Name="AudioSwitcher_InputWidget" />
<ContentControl x:Name="AudioSwitcher_GameVolumeWidget" />
<ContentControl x:Name="AudioSwitcher_MediaMixer" />
```

Controles principales:

| Control | Funcion |
| --- | --- |
| `AudioSwitcher_OpenSelectorButton` | Botón de icono que abre o cierra el selector de salida. |
| `AudioSwitcher_DeviceList` | Botones enfocables para las salidas visibles. |
| `AudioSwitcher_InputDeviceList` | Botones enfocables para las entradas visibles. |
| `AudioSwitcher_VolumeSlider` | Slider del volumen de salida predeterminado. |
| `AudioSwitcher_InputVolumeSlider` | Slider del volumen de grabación predeterminado. |
| `AudioSwitcher_GameVolumeSlider` | Slider de la sesión del juego actual. |
| `AudioSwitcher_MediaMixer` | Una fila y un slider por aplicación multimedia. |
| `AudioSwitcher_MediaSessionList` | Selección de una aplicación o sesión multimedia. |
| `AudioSwitcher_MediaVolumeSlider` | Slider de la sesión multimedia seleccionada. |
| `AudioSwitcher_OutputWidget` | Estado y controles compactos de salida. |
| `AudioSwitcher_BatteryWidget` | Indicador de batería listo para usar con el icono y modo configurados. |
| `AudioSwitcher_InputWidget` | Estado y controles compactos de entrada. |
| `AudioSwitcher_GameVolumeWidget` | Estado y controles compactos del juego actual. |
| `AudioSwitcher_MediaWidget` | Estado y controles compactos de la sesión multimedia seleccionada. |

La lista completa está en [Referencia de la API para temas](ES-Referencia-de-la-API-para-Temas).

## Selector de salida recomendado

```xml
<ContentControl x:Name="AudioSwitcher_OpenSelectorButton" />

<Border FocusManager.IsFocusScope="True"
        KeyboardNavigation.DirectionalNavigation="Contained"
        KeyboardNavigation.TabNavigation="Cycle">
    <Border.Style>
        <Style TargetType="Border">
            <Setter Property="Visibility" Value="Collapsed" />
            <Style.Triggers>
                <DataTrigger Binding="{PluginSettings Plugin=AudioSwitcher, Path=IsSelectorOpen}"
                             Value="True">
                    <Setter Property="Visibility" Value="Visible" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </Border.Style>

    <ContentControl x:Name="AudioSwitcher_DeviceList" />
</Border>
```

`AudioSwitcher_DeviceList` crea botones reales, se registra como destino del selector, recibe el foco al abrirse, selecciona con `A` y se cierra con `B`.

## Lista personalizada

```xml
<ItemsControl ItemsSource="{PluginSettings Plugin=AudioSwitcher, Path=Devices}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <Button Command="{PluginSettings Plugin=AudioSwitcher, Path=SetDeviceCommand}"
                    CommandParameter="{Binding Id}">
                <StackPanel Orientation="Horizontal">
                    <Path Data="{Binding IconGeometry}" />
                    <TextBlock Text="{Binding Name}" />
                    <TextBlock Margin="8,0,0,0" Text="{Binding BatteryLabel}" />
                </StackPanel>
            </Button>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

`BatteryLabel` queda vacío cuando Windows no expone una batería, por lo que el enlace sencillo anterior es seguro. Para controlar exactamente el diseño, usa un `DataTrigger` del elemento enlazado a `HasBattery`; `BatteryPercent` contiene el valor numérico e `IsBatteryCharging` indica si está cargando. Para los dispositivos activos existen las propiedades raíz equivalentes `CurrentDeviceBatteryLabel`, `HasCurrentDeviceBattery`, `CurrentInputDeviceBatteryLabel` y `HasCurrentInputDeviceBattery`. Los widgets de salida/entrada y las listas incluidas ya muestran la batería automáticamente.

## Widget de batería y diseños personalizados

El widget incluido para Fullscreen representa siempre el dispositivo de salida predeterminado actual:

```xml
<ContentControl x:Name="AudioSwitcher_BatteryWidget" />
```

Se configura en `Audio Switcher > General > Batería > Widget de batería de la vista de pantalla completa`:

- **Icono y porcentaje** muestra ambas partes.
- **Solo icono** omite el porcentaje.
- **Solo porcentaje** omite el icono.
- Al seleccionar **Icono del dispositivo** se utiliza el icono asignado o sugerido para el dispositivo de salida actual. Si no hay ninguno disponible, se muestra el icono de altavoz predeterminado. Al seleccionar otro icono, este permanece fijo.
- **Ocultar el widget de Fullscreen cuando no se informa de la batería** contrae el widget incluido mientras la batería de la salida actual no esté disponible.

Los ajustes de la vista de pantalla completa anteriores solo afectan a `AudioSwitcher_BatteryWidget`. La **Integración en la barra superior de la vista de escritorio** se configura por separado: se activa en **General > Escritorio**, allí se elige su icono base y el color semántico opcional según la batería, y después se define la presentación en **General > Batería > Batería en la vista de escritorio**. La vista de escritorio puede mostrar solo el icono, el icono más el porcentaje o el porcentaje en lugar del icono. Con el color activado, todos los elementos visibles usan el mismo color de estado; sin lectura se recupera el color del tema. Los contenedores fijos de menos de 58 px usan siempre la presentación compacta de solo icono, conservando el color de batería y evitando un porcentaje aislado ambiguo. El tooltip muestra `Nombre del dispositivo: 68%` cuando existe lectura y solo el nombre en caso contrario. Al pulsar el elemento se abre la configuración del plugin.

Para crear un diseño de batería completamente personalizado, enlaza directamente las propiedades raíz. Este ejemplo se oculta salvo que el dispositivo de salida actual tenga una lectura:

```xml
<StackPanel Orientation="Horizontal">
    <StackPanel.Style>
        <Style TargetType="StackPanel">
            <Setter Property="Visibility" Value="Collapsed" />
            <Style.Triggers>
                <DataTrigger Binding="{PluginSettings Plugin=AudioSwitcher, Path=HasCurrentDeviceBattery}"
                             Value="True">
                    <Setter Property="Visibility" Value="Visible" />
                </DataTrigger>
            </Style.Triggers>
        </Style>
    </StackPanel.Style>

    <Path Width="24"
          Height="24"
          Stretch="Uniform"
          Data="{PluginSettings Plugin=AudioSwitcher, Path=BatteryIndicatorIconGeometry}" />
    <TextBlock Margin="8,0,0,0"
               Text="{PluginSettings Plugin=AudioSwitcher, Path=CurrentDeviceBatteryLabel}" />
</StackPanel>
```

`CurrentDeviceBatteryPercent` vale de `0` a `100`, o `-1` cuando no está disponible. `CurrentDeviceBatteryLabel` está listo para mostrarse y queda vacío cuando no hay lectura; `IsCurrentDeviceBatteryCharging` indica el estado de carga. Las mismas propiedades existen para el dispositivo de entrada actual con el prefijo `CurrentInputDevice`.

Los diseños que respeten la configuración pueden usar `BatteryIndicatorIconGeometry`, `BatteryIndicatorLabel`, `ShowBatteryIndicatorIcon`, `ShowBatteryIndicatorPercentage` y `ShouldShowBatteryIndicator`. `BatteryIndicatorLabel` utiliza un guion largo cuando no hay lectura pero el diseño configurado continúa visible. `SupportsDeviceBattery` solo confirma que este contrato de la API para temas está disponible; no garantiza que el hardware actual exponga una lectura.

El estado ya resuelto de la barra superior de Desktop se expone mediante `DesktopIndicatorIconGeometry`, `ShowDesktopIndicatorIcon`, `ShowDesktopIndicatorPercentage` y `ShouldShowDesktopIndicator`. La API 1.4.0 añade `DesktopIndicatorBatteryBrush` y `UseDesktopBatteryColor`; los temas pueden comprobar `SupportsDesktopIndicatorConfiguration` y `SupportsDesktopBatteryColor` antes de depender de estas propiedades.

Los temas reciben las mismas propiedades públicas tanto si la lectura procede de las propiedades genéricas de dispositivos de Windows como de un dispositivo Bluetooth PnP emparejado, HID estándar o un proveedor futuro. La información de batería se actualiza aproximadamente una vez por minuto.

## Slider personalizado con TwoWay

```xml
<Slider Minimum="0"
        Maximum="100"
        Value="{PluginSettings Plugin=AudioSwitcher, Path=CurrentVolumePercent, Mode=TwoWay}" />
```

El mismo patron funciona con `CurrentInputVolumePercent`, `CurrentGameVolumePercent` y `CurrentMediaSessionVolumePercent`.

## Mezclador multimedia completamente personalizado

Cada elemento de `MediaSessions` controla su propia sesión de audio de Windows o aplicación agrupada. No es necesario seleccionar primero la sesión.

```xml
<ItemsControl ItemsSource="{PluginSettings Plugin=AudioSwitcher, Path=MediaSessions}">
    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <StackPanel>
                <TextBlock Text="{Binding Name}" />
                <Slider Minimum="0"
                        Maximum="100"
                        Value="{Binding VolumePercent, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
                <Button Content="{Binding VolumeLabel}"
                        Command="{Binding ToggleMuteCommand}" />
            </StackPanel>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

Los elementos también exponen `Volume`, `SetVolumeCommand`, `VolumeUpCommand` y `VolumeDownCommand`. Audio Switcher agrupa las escrituras rápidas del slider y actualiza la colección en el sitio para conservar el foco.

La colección es dinámica: las aplicaciones multimedia abiertas o cerradas después de iniciar Playnite y el overlay aparecen o desaparecen automáticamente. Una ventana personalizada no necesita implementar su propio temporizador de sondeo.

## Reglas de foco para mando

Un overlay personalizado debe ser un ámbito de foco y contener la navegación direccional y por tabulación. Siempre que sea posible, utiliza las listas y sliders incluidos porque ya gestionan el comportamiento esperado en Fullscreen.

En un selector completamente personalizado, aplica estilo a `IsHighlighted`, controla la visibilidad mediante `IsSelectorOpen` y usa `OpenSelectorCommand`, `CloseSelectorCommand` o `ToggleSelectorCommand`. Audio Switcher gestiona arriba/abajo con la cruceta o el stick, la confirmación con `A` y el cierre con `B` mientras el selector está abierto.

## Ejemplo completo

Consulta [`Examples/FullscreenThemeIntegration.xaml`](https://github.com/Naerian/playnite-nx-audio-switcher/blob/main/Examples/FullscreenThemeIntegration.xaml), que contiene una integración comentada de salida, entrada, juego, multimedia y último cambio.





