# Notificaciones, copias y diagnóstico

## Notificaciones

La pestaña **Notificaciones** contiene un interruptor general. Abre **Notificaciones por cambios** para las categorías separadas:

- Cambios de dispositivo de salida.
- Cambios de dispositivo de entrada.
- Cambios de volumen.
- Cambios de silencio.
- Cambios de perfiles por juego.
- Cambios de audio espacial.
- Exportaciones de diagnóstico.

Desactivar las notificaciones informativas normales no oculta los errores importantes. Cuando un perfil modifica varios ajustes al iniciar un juego, Audio Switcher agrupa el resultado en una sola notificación.

## Exportar diagnóstico de sesiones

Abre Audio Switcher en la vista de escritorio y usa **Mantenimiento > Diagnóstico de sesiones de audio**.

El informe de texto describe las sesiones de reproducción visibles para Audio Switcher, incluyendo PID, nombre del proceso, ruta del ejecutable, nombre de la sesión, ruta del icono, volumen y estado de silencio. Utilizalo cuando:

- Un perfil de volumen por juego mantenga un valor incorrecto.
- El slider del juego actual de un tema no encuentre el juego.
- Una aplicación no aparezca en el mezclador multimedia.
- Un launcher cree un proceso diferente al esperado.

Revisa el informe antes de compartirlo porque las rutas pueden incluir tu nombre de usuario de Windows o la estructura de tus carpetas.

## Exportar una copia

Usa **Mantenimiento > Copia y restauración > Exportar copia de configuración** para crear un JSON con los ajustes de Audio Switcher, las personalizaciones de dispositivos y los perfiles por juego.

## Restaurar una copia

Usa **Importar copia de configuración** y selecciona un archivo creado por Audio Switcher. La configuración importada sustituye los ajustes y perfiles correspondientes. Revisa las asignaciones si Windows o un controlador ha recreado un dispositivo con otro identificador.

Conviene conservar una copia antes de realizar cambios importantes en dispositivos, controladores o Windows.




