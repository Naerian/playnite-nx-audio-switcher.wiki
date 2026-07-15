# Integración con temas Fullscreen

Audio Switcher admite dos formas de integración complementarias:

- Controles incluidos para una navegación fiable con mando y una integración rapida.
- Enlaces `PluginSettings` y comandos para disenos completamente personalizados.

El origen de configuración de Playnite es `AudioSwitcher` y la raiz expuesta es `Theme`.

## Controles incluidos

Anade un `ContentControl` cuyo `x:Name` siga el formato `AudioSwitcher_<NombreDelElemento>`:

```xml
<ContentControl x:Name="AudioSwitcher_OutputWidget" />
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
                </StackPanel>
            </Button>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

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





