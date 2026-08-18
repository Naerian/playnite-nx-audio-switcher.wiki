# Volumen y sesiones multimedia

Audio Switcher controla cuatro destinos distintos de Windows: la salida predeterminada, la entrada de grabación predeterminada, la sesión del juego actual y las sesiones multimedia en segundo plano.

## Volumen de salida y entrada

Cada dispositivo de salida o entrada puede tener un volumen preferido opcional en la configuración de la extensión. Ese valor se aplica cuando Audio Switcher activa el dispositivo.

Los temas también pueden controlar en tiempo real los dispositivos predeterminados mediante propiedades editables, comandos o los sliders incluidos.

## Paso de volumen

**Paso de volumen** está en **General > Pantalla completa**. Define cuantos puntos porcentuales cambian los botones de volumen de un tema y la navegación izquierda/derecha de los sliders Fullscreen incluidos. El rango admitido es del 1 al 50 por ciento. Los desarrolladores pueden exponer la propiedad editable `VolumeStepPercent` en la configuración de su tema.

## Volumen del juego actual

La integración de volumen del juego controla la sesión del mezclador de Windows asociada al juego ejecutado mediante Playnite. No modifica el volumen general de Windows.

`AudioSwitcher_GameVolumeSlider` permanece desactivado o no disponible hasta que Windows crea una sesión compatible. Los temas pueden usar `HasActiveGameAudioSession` y `GameSessionStatusLabel` para comunicar ese estado.

## Mezclador multimedia en segundo plano

Audio Switcher puede exponer sesiones activas ajenas al juego, como Spotify, navegadores, YouTube o UniPlaySong.

- `AudioSwitcher_MediaMixer` muestra cada aplicación detectada con su propio slider.
- `AudioSwitcher_MediaSessionList` permite que el tema seleccione una sesión.
- `AudioSwitcher_MediaVolumeSlider` controla la sesión seleccionada.
- `AudioSwitcher_MediaWidget` ofrece una vista compacta de la sesión seleccionada.

## Agrupación de navegadores

Windows suele identificar el audio del navegador por proceso o aplicación, no por pestaña o página web. Al activar la agrupación, varias sesiones de Chrome, Edge o Firefox aparecen como una sola fila y sus controles actúan sobre todas las sesiones incluidas.

Audio Switcher no intenta mostrar la canción, el artista, la página web o la pestaña del navegador. Esa información corresponde a la aplicación reproductora o a una extensión multimedia especializada.

## Iconos de aplicaciones

La opción de **Multimedia en Fullscreen**, en **General > Pantalla completa**, decide si los controles incluidos intentan extraer y mostrar el icono real de la aplicación. Al desactivarla, el mezclador muestra nombres y controles sin iconos. Algunas aplicaciones empaquetadas o protegidas pueden no exponer una ruta de icono.

Consulta [Integración con temas](ES-Integracion-con-Temas) para ver ejemplos XAML.





