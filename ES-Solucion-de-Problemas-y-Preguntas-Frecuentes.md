# Solucion de problemas y preguntas frecuentes

## No aparece un dispositivo

Comprueba que está activo y habilitado en Windows. Desde 1.15.3, Resumen, Fullscreen y el indicador de Escritorio también se actualizan cuando Windows informa de un endpoint añadido, quitado, habilitado o deshabilitado, o de un nuevo predeterminado. Sigue pudiendo reabrir el menú o la configuración de Audio Switcher, o usar **Actualizar audio**. Revisa también si está oculto en **Dispositivos > Salida** o **Dispositivos > Entrada**.

Audio Switcher muestra los endpoints vivos de Windows. Un dispositivo desconectado o no presente se oculta en **Dispositivos** de Desktop y en los menús normales hasta que Windows lo vuelva a informar. Los endpoints deshabilitados en la configuración de sonido de Windows también se ocultan de forma predeterminada; activa **Mostrar dispositivos deshabilitados por el sistema** en esa página de Salida o Entrada para verlos.

Si **Dispositivos del sistema** está vacío en Desktop mientras la bandeja de Windows o Fullscreen sí muestran altavoces, actualiza a 1.15.2 o posterior. Esa versión también restaura las listas cuando Playnite Sounds (NAudio) está cargado. Evita ejecutar Playnite como administrador y busca en Playnite.log la línea `Audio Switcher output enumeration`.

## Mis auriculares inalámbricos no muestran la batería

Audio Switcher comprueba primero las propiedades genéricas de batería publicadas por Windows. Después examina los nodos de servicio Bluetooth PnP asociados al mismo contenedor físico, incluido el valor que utiliza la configuración Bluetooth de Windows 11. Por último, consulta los controles HID estándar de solo lectura, como `Battery Strength` y los campos de carga/capacidad de Battery System. Algunos auriculares Bluetooth y receptores USB admiten alguna de estas rutas, mientras que muchos receptores utilizan protocolos propietarios sin documentar. Si ninguna fuente segura ofrece un valor, las tarjetas y el resumen muestran un guion largo. La barra superior de Desktop muestra el icono configurado; incluso con **Mostrar porcentaje en lugar del icono**, ese icono vuelve como alternativa cuando no existe una lectura real. El widget Fullscreen, configurado de forma independiente, puede ocultarse en lugar de inventar una estimación. Vuelve a conectar el dispositivo y usa **Actualizar audio** para solicitar una actualización inmediata; en condiciones normales la batería se refresca automáticamente aproximadamente una vez por minuto.

El diagnóstico de sesiones de audio de Mantenimiento incluye cada contenedor de audio, el proveedor de batería utilizado, el nodo Bluetooth PnP asociado, VID/PID HID y los controles estándar encontrados. Esta información permite añadir proveedores específicos de forma segura. Audio Switcher nunca envía comandos propietarios desconocidos durante la consulta automática de batería.

## Windows no tiene micrófono predeterminado

Audio Switcher admite este estado. Las opciones de entrada pueden omitirse hasta que exista un dispositivo de grabación activo; la salida y el resto del menú del juego deben seguir funcionando. Actualiza a la última versión si al abrir el menú aparece un error relacionado con `GetDefaultRecordingDevice` o `0x80070490`.

## No se aplica el volumen de un perfil

Espera unos segundos tras el inicio porque Windows puede crear tarde la sesión del mezclador. Si sigue fallando:

1. Abre las herramientas de mantenimiento de Audio Switcher en la vista de escritorio.
2. Exporta el diagnóstico mientras el juego está abierto y produciendo sonido.
3. Comprueba si aparece el juego, el launcher o un proceso hijo esperado.
4. Mientras el juego produce sonido, usa `Audio Switcher > Proceso de audio` en su menú contextual y selecciona el ejecutable correcto. Da prioridad a una entrada marcada como **Recomendado**.
5. Si el problema continúa, incluye el informe y los logs de Playnite en una issue de GitHub.

La asociación manual es opcional y solo actúa sobre el volumen del juego. Si el ejecutable guardado no está disponible en un inicio posterior, Audio Switcher vuelve a la detección automática de sesiones.

## El slider del juego actual no está disponible

Todavia no existe una sesión de Windows compatible. El juego debe estar abierto y normalmente debe haber producido sonido. Un launcher también puede retrasar o sustituir el proceso final.

## No aparece Spotify, el navegador o UniPlaySong

La aplicación debe exponer una sesión de reproducción activa normal de Windows. Inicia la reproducción, refresca las sesiones multimedia y exporta el diagnóstico si sigue sin aparecer.

Audio Switcher filtra intencionadamente Playnite y varias sesiones habituales de launchers o del sistema. UniPlaySong puede controlarse cuando su reproducción se expone mediante una sesión Core Audio normal, tanto si pertenece a su propio proceso como a un proceso de Playnite que pueda distinguirse con seguridad.

## Veo Chrome pero no la web o la canción

Es el comportamiento esperado. Core Audio identifica la aplicación o sesión del navegador, no un titulo de pestaña fiable ni los datos de Now Playing. Varias sesiones del navegador pueden agruparse en una sola fila.

## Un Slider personalizado muestra el volumen pero no lo cambia

Usa una propiedad editable con `Mode=TwoWay`:

```xml
<Slider Value="{PluginSettings Plugin=AudioSwitcher, Path=CurrentVolumePercent, Mode=TwoWay}" />
```

Para una navegación fiable con mando, utiliza los controles de volumen incluidos.

## No se puede navegar por un panel Fullscreen personalizado

Convierte el panel en un ámbito de foco y configura la navegación direccional como contenida. Usa `AudioSwitcher_DeviceList` u otros controles incluidos siempre que sea posible. Consulta [Integración con temas](ES-Integracion-con-Temas).

## El acceso directo del mando no responde

Comprueba que está activado, que Playnite recibe la entrada del mando y que existen al menos dos salidas visibles compatibles. La combinación predeterminada es `Back + RB`.

## El audio espacial no cambia

Comprueba que la ruta del ejecutable sigue existiendo. Prueba el comando exacto directamente con SoundVolumeView o svcl. El texto admitido puede diferir de la etiqueta de Windows; por ejemplo, SoundVolumeView suele esperar `Windows Sonic`.

## ¿Dónde se guardan los ajustes?

Playnite almacena los datos del plugin en su directorio de datos de extensiones usando el ID de Audio Switcher. Es preferible utilizar la copia integrada en lugar de copiar archivos individuales manualmente.

## Audio Switcher modifica o desactiva dispositivos de Windows?

No. Cambia la selección de endpoint predeterminado y el volumen de endpoints o sesiones. Ocultar un dispositivo solo lo elimina de los listados de Audio Switcher.





