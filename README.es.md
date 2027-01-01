# <img src="media/icon.svg" width="36" alt=""> Flenvar

**0.65.5 · Beta pública 1 · Windows x64 · Rust**

[English](README.md) · [Acceso a la API de Minecraft](API.md) · [Privacidad](PRIVACY.md#privacidad) · [Discord](https://discord.gg/bPFFfw7MRw)

[**Instalador para Windows x64**](https://github.com/piroshok17/Flenvar/raw/refs/heads/main/downloads/Flenvar-Setup-0.65.5-Windows-x64.exe) · [ZIP 0.65.4](https://github.com/piroshok17/Flenvar/raw/refs/heads/main/downloads/Flenvar-0.65.4-Portable-Windows-x64.zip) · [SHA-256](#sha-256)

Flenvar es un launcher independiente para Minecraft Java Edition. Puedes gestionar instalaciones, importar partidas, organizar mods y probar skins sin invitación. La cuenta de Flenvar es opcional y el acceso a la nube sigue por invitación.

> **Antes de descargar**  
> Para jugar necesitas una cuenta Microsoft con licencia de Java Edition. El 1 de enero de 2027, Flenvar 0.65.0 llegó a la comprobación de licencia en Windows (HTTP 200). La cuenta de prueba no tenía licencia de Java Edition y el proceso se detuvo antes de cargar el perfil. Falta probar el arranque con una cuenta con licencia. [Detalles de la prueba](API.md#verification-status).

**Desde la 0.65.4 instalada** abre Acerca de, descarga el instalador y cierra Flenvar antes de ejecutarlo. Conserva la instalación anterior para actualizarla.

## Primeros pasos

1. Descarga el instalador o el ZIP. Cierra Flenvar y haz una copia de `%LOCALAPPDATA%\Flenvar\alpha-01` antes de actualizar.
2. Ambos ejecutables están sin firmar. Comprueba el SHA-256 de tu descarga con PowerShell. Mantén activas las protecciones de Windows.
3. Ejecuta el instalador o extrae el ZIP y abre **Flenvar.exe**. Necesitas [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
4. El instalador detecta una instalación registrada y conserva la ruta anterior. Esta actualización aún requiere validación en Windows. El ZIP también guarda los perfiles en el equipo.
5. Para conectar tu cuenta del juego, elige **Cuentas → Microsoft · Minecraft Java**. La contraseña de Microsoft se introduce en el navegador.

### SHA-256

```powershell
Get-FileHash -Algorithm SHA256 .\Flenvar-Setup-0.65.5-Windows-x64.exe
Get-FileHash -Algorithm SHA256 .\Flenvar-0.65.4-Portable-Windows-x64.zip
```

- EXE `cba830e61a23a74478484f783bf931b3ce3a3ea85891fb287606c713f05a815d`
- ZIP 0.65.4 `61eeab3a845c016b2459233bcf8c1eb4853042630af7eede53fe91da353e86a3`

En **Acerca de** puedes desactivar la consulta a GitHub al iniciar. Si hay una versión posterior, pulsa **Descargar instalador**. Flenvar compara el SHA-256 y abre la carpeta. Cierra el launcher antes de ejecutar el archivo. Para seguir usando el ZIP, la versión disponible en ZIP aún es la 0.65.4.

Las capturas pueden corresponder a una beta anterior.

![Inicio de Flenvar con el selector de instalación y los botones Jugar y Continuar](media/home-es.jpg)

## Cuentas de Flenvar

Si tienes una invitación, pulsa **Crear cuenta** y confirma el correo con el código que recibas. Puedes guardar en tu perfil la skin de vista previa, el idioma y las preferencias de Discord. Para jugar siguen siendo necesarios el inicio de sesión de Microsoft y una licencia de Minecraft.

Con la sesión cerrada, pulsa **¿Olvidaste tu contraseña?**. Introduce el código del correo y una contraseña nueva. Vuelve a entrar en Flenvar. La contraseña de Microsoft se mantiene. Nunca publiques códigos ni invitaciones en Discord o GitHub.

En **Cuentas → Cambiar nombre** puedes editar tu usuario de Flenvar. Se conservan el correo y la identidad de Minecraft. El propietario puede buscar testers y suspender o reactivar su acceso a la nube sin borrar perfiles ni instalaciones locales. El panel del propietario reúne testers, historial e invitaciones. Los contadores indican el acceso de todos los testers, incluso al buscar por nombre.

## Skin del perfil

Al iniciar sesión, Personalización carga la skin de Flenvar y su modelo de brazos. Las skins locales y los borradores tienen prioridad. Elige Clásico o Slim y pulsa **Actualizar skin del perfil** para conservar el cambio en tu cuenta. **Quitar skin local** vuelve a mostrar la skin del perfil sin borrar el PNG original.

## Armario local

Abre **Personalización**, importa un PNG de 64 × 64, elige el modelo y pulsa **Armario local → Guardar copia**. Puedes guardar 24 skins, marcar favoritas y exportar texturas en PNG. Elige una miniatura para probarla y guarda la selección en la instalación actual. Las copias siguen disponibles para las demás cuentas de Flenvar del mismo usuario de Windows al cerrar sesión.

## Herramientas de instalación

- Busca instalaciones por nombre, versión o cargador. Marca tus favoritas con la estrella para filtrarlas o reconocerlas en el selector superior.
- Si el máximo de RAM de Java supera la memoria disponible, **Jugar** te permite ajustar la asignación antes de arrancar. Si falla la comprobación previa, puedes reintentarla desde el mismo panel.
- En **Personalización**, arrastra un PNG de 64 × 64 píxeles de hasta 1 MiB. Elige el modelo clásico o delgado, gira el personaje y pulsa **Caminar**. Los borradores duran hasta que cierres Flenvar. Guarda cada skin en su instalación para conservarla.

![Vista previa local con el modelo de ejemplo de Flenvar](media/appearance-es.jpg)

La skin solo cambia la vista previa de Flenvar. Tu perfil de Minecraft y la apariencia dentro del juego se mantienen.

## Instalaciones y partidas locales

Una **instalación** agrupa la versión de Minecraft, el cargador, los mods y los ajustes. Una **partida local** es un mundo guardado en esa instalación. Por ejemplo, puedes tener dos mundos con los mismos mods de Fabric y otra instalación de Vanilla con sus propias partidas.

| Instalaciones | Partidas locales |
| --- | --- |
| ![Cambio de instalación sin salir de la lista](media/installations-es.jpg) | ![Buscador de mundos y avisos de versión](media/worlds-es.jpg) |

- Cambia de instalación sin volver a Inicio ni perder tu posición en la lista. **Jugar** en la barra superior abre la instalación. Para entrar directamente en un mundo, usa el botón de esa partida en las versiones compatibles.
- Comprueba si hay diferencias de versión, crea una copia antes de abrir un mundo o restaura una partida en una carpeta nueva.
- Pulsa el reloj para consultar el último inicio, la duración y el número de arranques de cada instalación. El tiempo incluye la carga y los menús.

## Mods y servidores

| Catálogo de Fabric | Servidores guardados |
| --- | --- |
| ![Mods de Modrinth e importación de paquetes](media/mods-es.jpg) | ![Servidores con las direcciones ocultas](media/servers-es.jpg) |

Explora Modrinth, importa archivos `.mrpack` compatibles o prueba Vanilla por separado sin tocar tus mods ni tus partidas. Encontrarás los recursos y shaders en **Mods → Instalados** y las copias en **Partidas locales → Copias**. En las versiones compatibles, **Entrar** indica a Minecraft a qué servidor conectarse.

## Compatibilidad y soporte

- Vanilla y Fabric con Java 21 o 25 según la versión. El soporte de Forge y NeoForge para 1.21.1 es experimental.
- El [diagnóstico de arranque](API.md#verification-status) permite probar Java y los gráficos antes de iniciar sesión. Estas pruebas terminan antes de abrir el juego.
- La interfaz y la actividad opcional de Discord admiten español, inglés, ruso, portugués de Brasil, francés, alemán e italiano. Las capturas usan datos de ejemplo.

Proyecto de [piroshok17](https://github.com/piroshok17). Al [comunicar un fallo](https://github.com/piroshok17/Flenvar/issues), indica la versión y los pasos para reproducirlo. Evita publicar credenciales, códigos de acceso, direcciones privadas o registros completos.

Puedes apoyar el desarrollo con una estrella en GitHub o una aportación voluntaria en [Ko-fi](https://ko-fi.com/piroshok17_).

**PRODUCTO NO OFICIAL DE MINECRAFT. SIN APROBACIÓN NI AFILIACIÓN CON MOJANG O MICROSOFT.**
