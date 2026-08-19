# Configuración de dispositivos

Abre `Complementos > Configuración de extensiones > Genérico > Audio Switcher`.

## Dispositivos de salida

La pestaña **Dispositivos > Salida** muestra los dispositivos de reproducción de Windows. Para cada dispositivo puedes configurar:

- Un nombre personalizado que Audio Switcher usará en lugar del nombre de Windows.
- Un icono opcional incluido con la extensión.
- Si el dispositivo sera visible en los listados normales de Audio Switcher.
- Un volumen personalizado opcional que se aplicará al convertirlo en la salida predeterminada.

El nombre original de Windows sigue visible en la configuración para que puedas identificar el hardware.

En la parte superior de la página, **Dispositivo de salida preferido** permite seleccionar la salida que Audio Switcher aplicará al iniciar Playnite. Elige **Mantener el predeterminado de Windows** si quieres que Audio Switcher deje intacta la selección actual de Windows. Esto también conserva un dispositivo Bluetooth, de streaming o de otro tipo seleccionado por Windows al cambiar entre Playnite Desktop y Fullscreen.

El bloque **Dispositivos del sistema** reúne todos los endpoints en una misma tarjeta temática y los separa mediante el color de borde del tema. Cada fila destaca las etiquetas **Dispositivo**, **Estado** y **Batería**. Los valores de batería utilizan la misma paleta semántica que Session Controller Manager: rojo al 0 %, naranja del 1 % al 20 %, amarillo del 21 % al 50 % y verde del 51 % al 100 % o mientras carga. Cuando no hay lectura se usa un gris neutro. Las etiquetas conservan el color de texto del tema y solo se colorea el valor de batería, mejorando la legibilidad entre temas.

Cada fila también muestra el estado que comunica Windows. **Dispositivos del sistema** sigue la lista viva de Windows que usa Fullscreen: aquí aparecen los endpoints **Disponible**, **Deshabilitado** y desconocidos. Los dispositivos **Desconectado** y **No presente** se ocultan hasta que Windows los vuelva a informar. Se recuerdan el nombre, el icono y la visibilidad para cuando regresen. La batería solo se muestra en dispositivos disponibles, así que unos auriculares desconectados no conservan un porcentaje antiguo.

## Dispositivos de entrada

La pestaña **Dispositivos > Entrada** utiliza el mismo modelo para micrófonos, micrófonos de auriculares, webcams, capturadoras y dispositivos de grabación virtuales. Admite nombre personalizado, icono, visibilidad y volumen personalizado.

Su selector **Dispositivo de entrada preferido** funciona de la misma forma al iniciar Playnite. Las asignaciones de salida y entrada por juego pueden sustituir temporalmente estas preferencias globales. Si la restauración está activada, al cerrar el juego se recuperan los dispositivos que estaban activos antes de aplicar el perfil.

## Dispositivos ocultos

Los dispositivos ocultos desaparecen de los menús nativos de la extensión, del acceso rápido del mando y de las colecciones normales para temas. No se desactivan en Windows.

Los desarrolladores de temas pueden seguir accediendo a los dispositivos activos ocultos mediante `AllDevices` y `AllInputDevices` si crean una pantalla de gestión avanzada.

`KnownDevices` y `KnownInputDevices` incluyen además los endpoints inactivos. Cada elemento expone `State`, `StateName`, el texto localizado `Status` e `IsAvailable`. Un tema solo debería enviar un elemento a un comando de selección cuando `IsAvailable` sea `true`.

## Cambios realizados desde Windows

Audio Switcher actualiza sus listas al abrir o refrescar sus menús y controles. Los dispositivos pueden desaparecer al desconectarlos o desactivarlos. La extensión trata la ausencia de un dispositivo predeterminado como un estado disponible, no como un error fatal.

Si un controlador ha recreado o renombrado un dispositivo y ya no coincide con su personalizacion guardada, configura la nueva entrada y elimina la antigua de los ajustes si es necesario.




