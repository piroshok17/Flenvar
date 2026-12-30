# Flenvar · Beta 4

[English](#privacy) · [Español](#privacidad) · [Home](README.md)

## Privacy


This describes the design of the private Beta 4 build. Full Minecraft sign-in remains unverified.

- **Local data.** The application keeps profiles, Java paths, its WebView2 data, installation files, game directories and the public application ID under `%LOCALAPPDATA%\Flenvar\alpha-01`. Removing a profile keeps its game directory and shared downloads.
- **Local reuse and destinations.** During installation, the launcher checks matching files under `%APPDATA%\.minecraft` and copies verified files to its cache. Server addresses are stored locally in plain text even when hidden on screen. Launch counts, durations and backups stay on this computer. Quick Play passes the destination to Java. The game can record it in logs. Discord presence excludes server addresses and world names.
- **Activity and support.** Recent activity summarizes the last launch, duration and launch count per installation. Flenvar can inspect local game output, `latest.log` and recent client crash reports to classify failures. Review the support summary before copying it to the clipboard. Flenvar does not automatically send it. Opening the Discord invitation is a separate action from enabling Rich Presence.
- **Network requests.** Installation checks and downloads contact Mojang and Minecraft distribution services. The interface connects to the launcher on a temporary loopback port. It does not need a public web server.
- **Optional services.** Installing loaders may contact Fabric, Forge or NeoForge repositories. Modrinth searches send the query and game version, and update checks can send a mod file hash. Images and downloads use the Modrinth CDN. If enabled, Discord Rich Presence shares activity, elapsed time, game version and loader with the local Discord client. Custom installation names and covers are omitted.
- **Sign-in.** The player enters a device code on a Microsoft page. The Rust process requests Xbox authorization, a Minecraft session, Java Edition entitlements and the player profile. The launcher does not request the Microsoft password. The game token stays in process memory until launch. If the player selects Remember me on Windows, the launcher requests offline access and stores a refresh token protected by Windows DPAPI for that Windows user.
- **Launching.** The Minecraft access token is passed to the Java process as a command-line argument. Local tools with sufficient permissions may be able to read it. Do not share process command lines or unreviewed logs.
- **Signing out.** Signing out removes the saved session. Closing the launcher alone keeps a remembered session available for renewal. Browser sessions and a running game may remain active. Back up worlds before manually removing local data.

## Privacidad

Este documento describe la Beta 4 privada. Queda por validar el inicio de sesión completo en Minecraft.

- **Datos locales.** Flenvar guarda los perfiles, las rutas de Java, los datos de WebView2, las descargas, las carpetas de juego y el identificador público de la aplicación en `%LOCALAPPDATA%\Flenvar\alpha-01`. Eliminar un perfil conserva sus mundos y las descargas compartidas.
- **Archivos locales y destinos.** Al instalar, Flenvar comprueba archivos de `%APPDATA%\.minecraft` y copia los que coinciden a su caché. Las direcciones de servidores se guardan en texto plano aunque estén ocultas en pantalla. El historial de uso y las copias se mantienen en el equipo. Quick Play pasa el destino a Java y el juego podría registrarlo. Discord no recibe las direcciones ni los nombres de los mundos.
- **Actividad y soporte.** La actividad reciente resume el último inicio, la duración y el número de arranques por instalación. Flenvar puede consultar la salida del juego, `latest.log` e informes de cierre recientes del cliente para clasificar fallos. Revisa el resumen de soporte antes de copiarlo al portapapeles. Flenvar no lo envía automáticamente. Abrir la invitación de Discord es independiente de activar Rich Presence.
- **Conexiones.** Las comprobaciones y descargas usan los servicios de Mojang y Minecraft. La interfaz se comunica con el launcher en el propio equipo mediante un puerto temporal.
- **Servicios opcionales.** Instalar cargadores puede consultar los repositorios de Fabric, Forge o NeoForge. Las búsquedas de Modrinth envían el texto y la versión del juego. Comprobar actualizaciones puede enviar la huella de un mod. Las imágenes y descargas usan la red de distribución de Modrinth. Si activas Discord Rich Presence, Flenvar comunica al cliente de Discord la actividad, el tiempo transcurrido, la versión y el cargador. Omite nombres personalizados y portadas.
- **Inicio de sesión.** El usuario introduce un código de dispositivo en una página de Microsoft. El proceso de Rust solicita autorización a Xbox, una sesión de Minecraft, la información de licencia y el perfil. Flenvar no pide la contraseña de Microsoft. Mantiene los tokens de sesión en memoria y solo guarda el token de renovación si el usuario elige Recordarme en Windows. En ese caso solicita acceso sin conexión y protege el archivo con DPAPI para ese usuario de Windows.
- **Arranque.** Java recibe el token de Minecraft como argumento. Otras herramientas locales con permisos suficientes podrían leerlo. No compartas la línea de comandos ni registros sin revisarlos.
- **Cierre de sesión.** Cerrar sesión elimina la sesión guardada. Si marcas Recordarme, cerrar solo la ventana permite renovar la sesión más adelante. El navegador y una partida abierta pueden seguir activos. Guarda una copia de los mundos antes de borrar los datos locales.
