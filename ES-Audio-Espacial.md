# Audio espacial

El cambio de audio espacial es una integración experimental para usuarios avanzados. Audio Switcher no incluye ni descarga silenciosamente ejecutables de terceros.

## Herramientas compatibles

- [SoundVolumeView](https://www.nirsoft.net/utils/sound_volume_view.html): utilidad portable de NirSoft para el audio de Windows con interfaz gráfica y comandos.
- [svcl](https://www.nirsoft.net/utils/sound_volume_command_line.html): versión exclusiva para línea de comandos.

Descarga la herramienta directamente desde NirSoft y guárdala en una carpeta permanente.

## Configuración

1. Abre la configuración de Audio Switcher y selecciona **General > Audio espacial**.
2. Activa la integración experimental.
3. Usa **Examinar** para seleccionar `SoundVolumeView.exe` o `svcl.exe`.
4. Usa la acción de prueba o estado para comprobar que el ejecutable existe y tiene un nombre reconocido.
5. Abre el submenu `Audio Switcher > Audio espacial` de un juego y elige un modo.

Las opciones del perfil incluyen no cambiar, desactivado, Windows Sonic para auriculares, Dolby Atmos para auriculares y Dolby Atmos para cine en casa.

## Aplicación del perfil

Al iniciar el juego, Audio Switcher cambia primero el dispositivo de salida configurado y después pide a la herramienta externa que aplique el audio espacial a la salida predeterminada actual.

## Limitación del estado

Windows no ofrece a la extensión una API pública estable que informe del formato de audio espacial activo. La marca representa el último modo aplicado por Audio Switcher durante la sesión actual de Playnite. Un cambio realizado desde Windows u otro programa puede no reflejarse.

Si un comando no funciona, prueba el dispositivo y el modo exactos directamente con la herramienta de NirSoft, exporta el diagnóstico e incluye los logs de Playnite al informar del problema.




