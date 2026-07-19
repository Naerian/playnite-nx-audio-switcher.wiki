# Perfiles por juego

Los perfiles por juego permiten que Audio Switcher prepare automáticamente el audio de Windows al iniciar un juego concreto.

## Configurar un perfil

Abre el menú contextual de un juego en la vista de escritorio o Fullscreen y selecciona **Audio Switcher**. Un perfil puede contener:

- Un dispositivo de salida.
- Un dispositivo de entrada o grabación.
- Un volumen para la sesión del juego.
- Un modo de audio espacial si la integración experimental esta activada.

La opción actual o asignada aparece marcada en cada submenu. Usa **Restablecer perfil del juego** para eliminar todos los ajustes de Audio Switcher guardados para ese juego.

## Gestor central de perfiles

Abre `Complementos > Configuración de extensiones > Genérico > Audio Switcher > Perfiles por juego` para revisar todos los perfiles guardados. Cada fila permite cambiar la salida, la entrada, el modo de audio espacial y el volumen del juego, o eliminar el perfil completo. Los cambios solo se aplican al guardar la configuración. Si un juego ya no existe en la biblioteca de Playnite, su perfil sigue apareciendo como juego desconocido para que pueda eliminarse de forma segura.

## Comportamiento al iniciar

Cuando Playnite inicia el juego, Audio Switcher aplica primero los dispositivos de salida y entrada guardados. Después busca la sesión del juego en el mezclador de Windows y aplica el volumen configurado.

Las sesiones de audio no siempre se crean de inmediato. Audio Switcher reintenta después del lanzamiento y sigue el proceso iniciado por Playnite, sus procesos hijos, los procesos de la carpeta de instalación del juego y las nuevas sesiones del mezclador. Esto cubre flujos habituales con launchers y Steam sin modificar aplicaciones ajenas.

## Restauración

Si activas **Restaurar los dispositivos anteriores al cerrar el juego**, Audio Switcher recupera la salida y la entrada que estaban activas antes de aplicar el perfil.

Windows puede recordar el volumen de una aplicación después de cerrar su proceso. El volumen guardado se vuelve a aplicar en el siguiente inicio, pero Audio Switcher no restaura un valor anterior del mezclador al cerrar el juego.

## Si no se asigna un dispositivo

Una salida o entrada sin asignar no se modifica. El juego utiliza el dispositivo predeterminado de Windows activo al iniciarse, incluida una salida preferida de Fullscreen si se ha aplicado.

Si un dispositivo asignado está deshabilitado, desconectado o ya no existe, Audio Switcher conserva el dispositivo predeterminado actual de Windows y registra el fallback sin interrumpir el resto del perfil.

## Juegos que ignoran el cambio

Algunos juegos solo abren su dispositivo de audio durante el inicio. Configura el perfil antes de lanzar el juego. Si un juego ya abierto no cambia después de una selección manual, reinícialo.



