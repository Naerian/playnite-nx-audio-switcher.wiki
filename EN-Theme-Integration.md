# Fullscreen Theme Integration

Audio Switcher supports two complementary integration styles:

- Bundled custom controls for reliable controller navigation and fast integration.
- `PluginSettings` bindings and commands for completely custom layouts.

The Playnite settings source is `AudioSwitcher`, and the exposed settings root is `Theme`.

## Bundled controls

Add a `ContentControl` whose `x:Name` follows `AudioSwitcher_<ElementName>`:

```xml
<ContentControl x:Name="AudioSwitcher_OutputWidget" />
<ContentControl x:Name="AudioSwitcher_BatteryWidget" />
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
| `AudioSwitcher_BatteryWidget` | Ready-to-use battery indicator using the configured icon/display mode. |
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
                    <TextBlock Margin="8,0,0,0" Text="{Binding BatteryLabel}" />
                </StackPanel>
            </Button>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

`BatteryLabel` is empty when Windows does not expose a battery, so the simple binding above is safe. For exact layout control, use an item `DataTrigger` bound to `HasBattery`; `BatteryPercent` contains the numeric value and `IsBatteryCharging` exposes the charging state. For the active devices, the equivalent root properties are `CurrentDeviceBatteryLabel`, `HasCurrentDeviceBattery`, `CurrentInputDeviceBatteryLabel`, and `HasCurrentInputDeviceBattery`. The bundled output/input widgets and device lists already include battery information automatically.

## Battery widget and custom battery layouts

The bundled Fullscreen widget always represents the current default output device:

```xml
<ContentControl x:Name="AudioSwitcher_BatteryWidget" />
```

Configure it in `Audio Switcher > General > Battery > Fullscreen battery widget`:

- **Icon and percentage** displays both parts.
- **Icon only** omits the percentage.
- **Percentage only** omits the icon.
- Selecting **Device icon** uses the icon assigned or suggested for the current output device. If neither is available, the default speaker icon is shown. Selecting another icon keeps that fixed icon.
- **Hide the Fullscreen widget when no battery is reported** collapses the bundled widget while the current output battery is unavailable.

The Fullscreen settings above affect only `AudioSwitcher_BatteryWidget`. The Desktop top-bar integration is configured independently: enable it under **General > Desktop**, select its base icon and optional semantic battery color there, then choose its battery presentation under **General > Battery > Battery in Desktop**. Desktop can show only the icon, icon plus percentage, or percentage instead of the icon. When coloring is enabled, every visible part uses the same battery-state brush; without a reading it falls back to the theme color. Fixed-width containers below 58 px always use the icon-only compact presentation, retaining the battery-state color and avoiding an ambiguous standalone percentage. The tooltip displays `Device name: 68%` when a reading exists and only the device name otherwise. Clicking opens the plugin settings.

For a fully custom battery layout, bind directly to the root properties. This example hides itself unless the current output device has a reading:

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

`CurrentDeviceBatteryPercent` is `0`–`100`, or `-1` when unavailable. `CurrentDeviceBatteryLabel` is ready for display and is empty when unavailable; `IsCurrentDeviceBatteryCharging` exposes the charging state. The same properties exist for the current input device with the `CurrentInputDevice` prefix.

Configuration-aware layouts can use `BatteryIndicatorIconGeometry`, `BatteryIndicatorLabel`, `ShowBatteryIndicatorIcon`, `ShowBatteryIndicatorPercentage`, and `ShouldShowBatteryIndicator`. `BatteryIndicatorLabel` uses an em dash when the reading is unavailable but the configured layout remains visible. `SupportsDeviceBattery` only confirms that this theme API contract is available; it does not guarantee that the current hardware exposes a reading.

The resolved Desktop top-bar state is exposed through `DesktopIndicatorIconGeometry`, `ShowDesktopIndicatorIcon`, `ShowDesktopIndicatorPercentage`, and `ShouldShowDesktopIndicator`. API 1.4.0 additionally exposes `DesktopIndicatorBatteryBrush` and `UseDesktopBatteryColor`; themes can check `SupportsDesktopIndicatorConfiguration` and `SupportsDesktopBatteryColor` before depending on these properties.

Themes receive the same public properties whether the reading comes from generic Windows device properties, a matched Bluetooth PnP device, standard HID, or a future provider. Battery information is refreshed approximately once per minute.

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
