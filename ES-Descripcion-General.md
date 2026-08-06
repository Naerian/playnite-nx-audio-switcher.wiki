# Descripción general

Audio Switcher es una extensión de Playnite para controlar el audio de Windows desde la vista de escritorio, la pantalla completa, el menú contextual de los juegos y los temas Fullscreen personalizados.

## Qué puede controlar

- El dispositivo de salida predeterminado de Windows.
- El dispositivo de grabación predeterminado de Windows.
- El volumen y el silencio de la salida y del micrófono.
- Un dispositivo de salida preferido al iniciar Fullscreen.
- La salida, la entrada, el audio espacial y el volumen de inicio de cada juego.
- La sesión del mezclador de Windows del juego que se está ejecutando.
- Sesiones multimedia en segundo plano como Spotify, navegadores, YouTube o UniPlaySong.

## Resumen de configuración

La primera página de configuración resume los dispositivos actuales de salida y entrada, su volumen y estado de silencio, los perfiles configurados, las asociaciones manuales de procesos de audio, el estado del Sonido espacial y el número de sesiones de reproducción activas. Usa **Actualizar audio** después de conectar un dispositivo o iniciar una aplicación para actualizar el resumen y las listas de dispositivos.

## Pensado para Fullscreen

El menú nativo de extensiones de Fullscreen ofrece un listado rápido de dispositivos basado en texto. Para interfaces más completas, Audio Switcher expone listas, sliders, widgets y un mezclador multimedia controlables con mando para que los temas los coloquen en sus propios overlays.

La API para temas también ofrece propiedades editables y comandos para los desarrolladores que quieran controlar por completo el diseño y el estilo.

## Limitaciones importantes

- Algunos juegos solo abren el dispositivo de audio al iniciarse. Cambia el dispositivo antes de lanzar el juego o reinícialo si no sigue un cambio posterior.
- Windows expone el audio del navegador por aplicación, no de forma fiable por pestaña. Una fila de Chrome puede representar varias sesiones de Chrome.
- El cambio de audio espacial es experimental y requiere un ejecutable de NirSoft aportado por el usuario.
- Las sesiones de audio de una aplicación solo existen mientras Windows considera que mantiene una sesión activa.

Continúa con [Instalación e inicio rápido](ES-Instalacion-e-Inicio-Rapido).




