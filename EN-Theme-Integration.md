# Fullscreen Theme Integration

Audio Switcher supports two complementary integration styles:

- Bundled custom controls for reliable controller navigation and fast integration.
- `PluginSettings` bindings and commands for completely custom layouts.

The Playnite settings source is `AudioSwitcher`, and the exposed settings root is `Theme`.

## Bundled controls

Add a `ContentControl` whose `x:Name` follows `AudioSwitcher_<ElementName>`:

```xml
<ContentControl x:Name="AudioSwitcher_OutputWidget" />
<ContentControl x:Name="AudioSwitcher_InputWidget" />
<ContentControl x:Name="AudioSwitcher_GameVolumeWidget" />
<ContentControl x:Name="AudioSwitcher_MediaMixer" />
```

Useful drop-in controls:

| Control | Purpose |
| --- | --- |
| `AudioSwitcher_OpenSelectorButton` | Icon button that opens or closes the output selector state. |
| `AudioSwitcher_DeviceList` | Focusable visible output device buttons. |
| `AudioSwitcher_InputDeviceList` | Focusable visible input device buttons. |
| `AudioSwitcher_VolumeSlider` | Default output volume slider. |
| `AudioSwitcher_InputVolumeSlider` | Default recording volume slider. |
| `AudioSwitcher_GameVolumeSlider` | Current running game session slider. |
| `AudioSwitcher_MediaMixer` | One row and slider per media application. |
| `AudioSwitcher_MediaSessionList` | Select one media application/session. |
| `AudioSwitcher_MediaVolumeSlider` | Selected media session slider. |
| `AudioSwitcher_OutputWidget` | Compact output status and controls. |
| `AudioSwitcher_InputWidget` | Compact input status and controls. |
| `AudioSwitcher_GameVolumeWidget` | Compact current game status and controls. |
| `AudioSwitcher_MediaWidget` | Compact selected media status and controls. |

The complete registered control list is in [Theme API Reference](EN-Theme-API-Reference).

## Recommended output selector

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

`AudioSwitcher_DeviceList` creates real buttons, registers itself as the selector target, receives focus when opened, selects with `A`, and closes with `B`.

## Custom device list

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

## Custom two-way slider

```xml
<Slider Minimum="0"
        Maximum="100"
        Value="{PluginSettings Plugin=AudioSwitcher, Path=CurrentVolumePercent, Mode=TwoWay}" />
```

The same pattern works with `CurrentInputVolumePercent`, `CurrentGameVolumePercent`, and `CurrentMediaSessionVolumePercent`.

## Fully custom media mixer

Each item in `MediaSessions` controls its own Windows audio session or grouped application. No selected-session step is required.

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

Items also expose `Volume`, `SetVolumeCommand`, `VolumeUpCommand`, and `VolumeDownCommand`. Audio Switcher coalesces rapid slider writes and updates the collection in place to preserve focus.

The collection is live: media applications opened or closed after Playnite and the overlay are already running appear or disappear automatically. A custom window does not need its own polling timer.

## Controller focus rules

A custom overlay should be a focus scope and contain directional and tab navigation. Prefer the bundled lists and sliders when possible because they already handle the expected Fullscreen focus behavior.

For a fully custom selector, style `IsHighlighted`, use `IsSelectorOpen` to control visibility, and call `OpenSelectorCommand`, `CloseSelectorCommand`, or `ToggleSelectorCommand`. Audio Switcher handles D-pad or left-stick up/down, `A` confirmation, and `B` close while its selector state is open.

## Complete example

See [`Examples/FullscreenThemeIntegration.xaml`](https://github.com/Naerian/playnite-nx-audio-switcher/blob/main/Examples/FullscreenThemeIntegration.xaml) for a commented integration containing output, input, game, media, and last-change UI.
