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

La ventana de configuración de escritorio usa estas pestañas principales: **Resumen**, **Dispositivos**, **General**, **Notificaciones**, **Mantenimiento** y **Acerca de**.

**Resumen** muestra los dispositivos actuales de salida y entrada, su volumen, estado de silencio y batería, además de los perfiles configurados, las asociaciones manuales de procesos de audio, el estado del Sonido espacial y el número de sesiones de reproducción activas. Los badges de estado aparecen junto a los títulos de perfiles, sesiones y Sonido espacial; el volumen y la batería se muestran como badges compactos de capacidad. El resumen y las tarjetas de Salida/Entrada comparten la paleta semántica de Session Controller Manager: rojo al 0 %, naranja del 1 % al 20 %, amarillo del 21 % al 50 % y verde del 51 % al 100 % o mientras carga. Solo se colorea el valor para que las etiquetas conserven el texto legible del tema; cuando no hay lectura se usa un guion largo. Resumen, Fullscreen y el indicador de Escritorio también se actualizan cuando Windows informa de un endpoint añadido, quitado, habilitado o deshabilitado, o de un nuevo dispositivo predeterminado. Usa **Actualizar audio** después de iniciar una aplicación si necesitas una instantánea inmediata de sesiones o batería.

En **General > Escritorio** puedes mantener Audio Switcher accesible desde la barra superior de la vista de escritorio de Playnite. El usuario puede elegir un icono fijo o **Icono del dispositivo**, que sigue la salida activa y utiliza el altavoz predeterminado como alternativa. Una opción de color por batería aplica el mismo color semántico al icono, al porcentaje o a ambos según la presentación elegida; sin lectura o con la opción desactivada se conserva el color normal del tema. Los botones circulares de ancho fijo, como los de Mythos, usan siempre la presentación compacta de solo icono para evitar que un porcentaje aislado resulte ambiguo, conservando el color de estado de la batería. Al pasar el ratón se muestra `Nombre del dispositivo: 68%` si hay batería, o solo el nombre en caso contrario; al pulsarlo se abre la configuración de Audio Switcher.

En **General > Batería > Batería en la vista de escritorio**, la integración puede conservar el icono sin información de batería, mostrar icono y porcentaje o sustituir el icono por el porcentaje. Este último modo recupera automáticamente el icono configurado cuando Windows no informa de batería, por lo que el acceso a la configuración no desaparece de forma inesperada. Estas opciones aparecen desactivadas con un aviso si la integración de Escritorio no está activa. El **Widget de batería de la vista de pantalla completa** mantiene su propio modo, icono y opción para ocultarse cuando no hay datos.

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




