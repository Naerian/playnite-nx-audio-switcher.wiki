# Perfiles por juego

Los perfiles por juego permiten que Audio Switcher prepare automáticamente el audio de Windows al iniciar un juego concreto.

## Configurar un perfil

Abre el menú contextual de un juego en la vista de escritorio o Fullscreen y selecciona **Audio Switcher**. Un perfil puede contener:

- Un dispositivo de salida.
- Un dispositivo de entrada o grabación.
- Un volumen para la sesión del juego.
- Un proceso de audio opcional para identificar la sesión correcta del mezclador de Windows.
- Un modo de audio espacial si la integración experimental esta activada.

La opción actual o asignada aparece marcada en cada submenu. Usa **Restablecer perfil del juego** para eliminar todos los ajustes de Audio Switcher guardados para ese juego. Audio Switcher solicita confirmación e indica que esta acción del menú contextual se aplica inmediatamente.

## Gestor central de perfiles

Abre `Complementos > Configuración de extensiones > Genérico > Audio Switcher > General > Perfiles por juego` para revisar todos los perfiles guardados. Cada fila permite cambiar la salida, la entrada, el modo de audio espacial y el volumen del juego, o marcar el perfil completo para eliminarlo después de confirmarlo. Los cambios solo se aplican al guardar la configuración; si cancelas el diálogo, se conserva cualquier perfil retirado únicamente de la lista visible. Si un juego ya no existe en la biblioteca de Playnite, su perfil sigue apareciendo como juego desconocido para que pueda eliminarse de forma segura.

La misma fila contiene el selector opcional **Proceso de audio**. Usa **Examinar** para seleccionar un `.exe` conocido con el juego cerrado, o inicia el juego, haz que reproduzca sonido, pulsa **Detectar** y selecciona el ejecutable propietario de su sesión activa. Mantén **Detección automática** para los juegos que ya funcionen normalmente.

## Asociar el proceso desde el menú del juego

Este es el método recomendado para launchers, emuladores y juegos cuyo perfil de volumen no encuentre la sesión correcta:

1. Abre el menú contextual del juego y selecciona `Audio Switcher > Proceso de audio`, justo debajo de **Volumen del juego**.
2. Usa **Elegir ejecutable...** para buscarlo desde una carpeta de instalación conocida sin iniciar el juego.
3. Como alternativa, inicia el juego, espera a que produzca sonido, abre de nuevo el mismo menú y selecciona una de las sesiones activas. Audio Switcher marca como **Recomendado** un proceso cuando pertenece al árbol del juego en ejecución o a su carpeta de instalación.

Las entradas detectadas contienen únicamente sesiones de reproducción activas de Windows y excluyen el propio proceso de Playnite. La selección directa admite cualquier `.exe`, aunque no esté ejecutándose. Ambos métodos crean automáticamente el perfil si todavía no existe. Elige **Detección automática** en el mismo menú para eliminar únicamente la asociación manual sin borrar el resto del perfil.

La selección directa es útil si ya conoces el ejecutable real. La detección activa es más segura cuando un launcher inicia otro programa, como `Game-Win64-Shipping.exe`, porque seleccionar el propio launcher no coincidiría con la sesión que produce el sonido.

La asociación solo afecta al volumen guardado para la sesión del juego. Las asignaciones de salida, entrada y Sonido espacial siguen funcionando de forma independiente. Si el proceso configurado no está activo al iniciar, Audio Switcher vuelve de forma segura a la detección automática habitual.

## Comportamiento al iniciar

Cuando Playnite inicia el juego, Audio Switcher aplica primero los dispositivos de salida y entrada guardados. Después busca la sesión del juego en el mezclador de Windows y aplica el volumen configurado.

Las sesiones de audio no siempre se crean de inmediato. Audio Switcher reintenta después del lanzamiento y sigue el proceso iniciado por Playnite, sus procesos hijos, los procesos de la carpeta de instalación del juego y las nuevas sesiones del mezclador. Esto cubre flujos habituales con launchers y Steam sin modificar aplicaciones ajenas.

Cuando existe un proceso de audio manual, Audio Switcher busca primero ese ejecutable. Todas sus sesiones activas reciben el volumen guardado; si no encuentra ninguna, conserva la detección automática como alternativa.

## Restauración

Si activas **Restaurar los dispositivos anteriores al cerrar el juego**, Audio Switcher recupera la salida y la entrada que estaban activas antes de aplicar el perfil.

Windows puede recordar el volumen de una aplicación después de cerrar su proceso. El volumen guardado se vuelve a aplicar en el siguiente inicio, pero Audio Switcher no restaura un valor anterior del mezclador al cerrar el juego.

## Si no se asigna un dispositivo

Una salida o entrada sin asignar no se modifica. El juego utiliza el dispositivo predeterminado de Windows activo al iniciarse, incluida cualquier salida o entrada global preferida que se aplicase al arrancar Playnite.

Si un dispositivo asignado está deshabilitado, desconectado o ya no existe, Audio Switcher conserva el dispositivo predeterminado actual de Windows y registra el fallback sin interrumpir el resto del perfil.

## Juegos que ignoran el cambio

Algunos juegos solo abren su dispositivo de audio durante el inicio. Configura el perfil antes de lanzar el juego. Si un juego ya abierto no cambia después de una selección manual, reinícialo.



