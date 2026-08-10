# Descripción general

Audio Switcher es una extensión de Playnite para controlar el audio de Windows desde la vista de escritorio, la pantalla completa, el menú contextual de los juegos y los temas Fullscreen personalizados.

## Qué puede controlar

- El dispositivo de salida predeterminado de Windows.
- El dispositivo de grabación predeterminado de Windows.
- El volumen y el silencio de la salida y del micrófono.
- Dispositivos preferidos de salida y entrada al iniciar Playnite.
- La salida, la entrada, el audio espacial y el volumen de inicio de cada juego.
- La sesión del mezclador de Windows del juego que se está ejecutando.
- Sesiones multimedia en segundo plano como Spotify, navegadores, YouTube o UniPlaySong.
- El nivel y estado de carga de los dispositivos de audio que comunican esa información a Windows.

## Resumen de configuración

La primera página de configuración resume los dispositivos actuales de salida y entrada, su volumen, estado de silencio y batería, además de los perfiles configurados, las asociaciones manuales de procesos de audio, el estado del Sonido espacial y el número de sesiones de reproducción activas. Las tarjetas de las pestañas Salida y Entrada usan la misma presentación de batería. Un guion largo indica que Windows no comunicó ningún valor y `0%` queda reservado para una batería realmente agotada. Usa **Actualizar audio** después de conectar un dispositivo o iniciar una aplicación para actualizar el resumen y las listas de dispositivos.

En **General > Batería** también puedes activar el indicador de batería en la barra superior de Desktop y actualizar manualmente la información después de conectar un dispositivo. Mientras esté activado, Desktop siempre muestra el icono, solo añade el porcentaje cuando existe un valor real, muestra la salida actual en un tooltip al pasar el ratón y abre la configuración de Audio Switcher al pulsarlo. El `AudioSwitcher_BatteryWidget` de Fullscreen sigue respetando el modo de icono/porcentaje y la opción de ocultar cuando no hay datos, para que los autores de temas puedan colocarlo donde permita su diseño.

## Pensado para Fullscreen

El menú nativo de extensiones de Fullscreen ofrece un listado rápido de dispositivos basado en texto. Para interfaces más completas, Audio Switcher expone listas, sliders, widgets y un mezclador multimedia controlables con mando para que los temas los coloquen en sus propios overlays.

La API para temas también ofrece propiedades editables y comandos para los desarrolladores que quieran controlar por completo el diseño y el estilo.

## Limitaciones importantes

- Algunos juegos solo abren el dispositivo de audio al iniciarse. Cambia el dispositivo antes de lanzar el juego o reinícialo si no sigue un cambio posterior.
- Windows expone el audio del navegador por aplicación, no de forma fiable por pestaña. Una fila de Chrome puede representar varias sesiones de Chrome.
- El cambio de audio espacial es experimental y requiere un ejecutable de NirSoft aportado por el usuario.
- Las sesiones de audio de una aplicación solo existen mientras Windows considera que mantiene una sesión activa.
- La batería depende del firmware y el controlador del dispositivo. Audio Switcher oculta el valor cuando Windows no lo proporciona.

Continúa con [Instalación e inicio rápido](ES-Instalacion-e-Inicio-Rapido).




