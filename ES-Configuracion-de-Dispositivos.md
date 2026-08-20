# Configuración de dispositivos

Abre `Complementos > Configuración de extensiones > Genérico > Audio Switcher`.

## Dispositivos de salida

La pestaña **Dispositivos > Salida** muestra los dispositivos de reproducción de Windows. Para cada dispositivo puedes configurar:

- Un nombre personalizado que Audio Switcher usará en lugar del nombre de Windows.
- Un icono opcional incluido con la extensión.
- Si el dispositivo sera visible en los listados normales de Audio Switcher.
- Un volumen personalizado opcional que se aplicará al convertirlo en la salida predeterminada.

El nombre original de Windows sigue visible en la configuración para que puedas identificar el hardware. Deja **Nombre personalizado** vacío para conservar ese nombre de Windows en los menús y en el selector a pantalla completa.

En la parte superior de la página, **Dispositivo de salida preferido** permite seleccionar la salida que Audio Switcher aplicará al iniciar Playnite. Elige **Mantener el predeterminado de Windows** si quieres que Audio Switcher deje intacta la selección actual de Windows. Esto también conserva un dispositivo Bluetooth, de streaming o de otro tipo seleccionado por Windows al cambiar entre Playnite Desktop y Fullscreen.

**Dispositivos del sistema** muestra los endpoints vivos de Windows como tarjetas de resumen en dos columnas. A la izquierda aparecen el nombre y los badges de **Estado** y **Batería**, con el mismo diseño que Resumen. Los valores de batería utilizan la misma paleta semántica que Session Controller Manager: rojo al 0 %, naranja del 1 % al 20 %, amarillo del 21 % al 50 % y verde del 51 % al 100 % o mientras carga. Cuando no hay lectura se usa un guion largo y un gris neutro. A la derecha están la visibilidad, el icono y el volumen personalizado.

Los endpoints deshabilitados en la configuración de sonido de Windows se ocultan de forma predeterminada. Activa **Mostrar dispositivos deshabilitados por el sistema** de forma independiente en Salida y en Entrada si necesitas verlos. Los dispositivos **Desconectado** y **No presente** se ocultan hasta que Windows los vuelva a informar. Se recuerdan el nombre, el icono y la visibilidad para cuando regresen. La batería solo se muestra en dispositivos disponibles, así que unos auriculares desconectados no conservan un porcentaje antiguo.

## Dispositivos de entrada

La pestaña **Dispositivos > Entrada** utiliza el mismo modelo para micrófonos, micrófonos de auriculares, webcams, capturadoras y dispositivos de grabación virtuales. Admite nombre personalizado, icono, visibilidad y volumen personalizado.

Su selector **Dispositivo de entrada preferido** funciona de la misma forma al iniciar Playnite. Las asignaciones de salida y entrada por juego pueden sustituir temporalmente estas preferencias globales. Si la restauración está activada, al cerrar el juego se recuperan los dispositivos que estaban activos antes de aplicar el perfil.

## Dispositivos ocultos

Los dispositivos ocultos desaparecen de los menús nativos de la extensión, del acceso rápido del mando y de las colecciones normales para temas. No se desactivan en Windows.

Los desarrolladores de temas pueden seguir accediendo a los dispositivos activos ocultos mediante `AllDevices` y `AllInputDevices` si crean una pantalla de gestión avanzada.

`KnownDevices` y `KnownInputDevices` incluyen además los endpoints inactivos. Cada elemento expone `State`, `StateName`, el texto localizado `Status` e `IsAvailable`. Un tema solo debería enviar un elemento a un comando de selección cuando `IsAvailable` sea `true`.

## Cambios realizados desde Windows

Audio Switcher actualiza sus listas al abrir menús, al usar **Actualizar audio** y cuando Windows informa de un endpoint añadido, quitado, habilitado o deshabilitado, o de un nuevo dispositivo predeterminado. Los cambios de propiedades del medidor de volumen se ignoran para que la interfaz no parpadee. La extensión trata la ausencia de un dispositivo predeterminado como un estado no disponible, no como un error fatal.

Si un controlador ha recreado o renombrado un dispositivo y ya no coincide con su personalizacion guardada, configura la nueva entrada y elimina la antigua de los ajustes si es necesario.




