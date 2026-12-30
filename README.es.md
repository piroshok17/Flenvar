# <img src="media/icon.svg" width="36" alt=""> Flenvar

**0.33.0 · Beta 4 privada · Windows x64 · Rust**

[English](README.md) · [Acceso a la API de Minecraft](API.md) · [Privacidad](PRIVACY.md#privacidad) · [Discord](https://discord.gg/bPFFfw7MRw)

Flenvar es un launcher independiente para Minecraft: Java Edition. Elige una instalación en la barra superior y pulsa **Jugar** desde cualquier sección. Flenvar prepara los archivos y ejecuta Java directamente, sin abrir otro launcher.

**¿Dónde se descarga?** La beta es privada. Este repositorio contiene únicamente documentación y capturas.

**¿Funciona el inicio de sesión?** En la última prueba real, Microsoft y Xbox autorizaron el acceso. Minecraft respondió con HTTP 403 antes de comprobar la licencia. Ya hemos solicitado acceso a la API. Queda por verificar el arranque completo con una cuenta con licencia.

![Inicio de Flenvar con el selector de instalación y los botones Jugar y Continuar](media/home-es.jpg)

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

Explora Modrinth, importa archivos `.mrpack` compatibles o prueba Vanilla por separado sin tocar tus mods ni tus partidas. El menú lateral también da acceso a recursos, shaders y copias. En las versiones compatibles, **Entrar** indica a Minecraft a qué servidor conectarse.

## Compatibilidad y soporte

- Vanilla y Fabric con Java 21 o 25 según la versión. El soporte de Forge y NeoForge para 1.21.1 es experimental.
- El [diagnóstico de arranque](API.md#verification-status) permite probar Java y los gráficos antes de iniciar sesión. Estas pruebas terminan antes de abrir el juego.
- La interfaz y la actividad opcional de Discord admiten español, inglés, ruso, portugués de Brasil, francés, alemán e italiano. Las capturas usan datos de ejemplo.

Proyecto de [piroshok17](https://github.com/piroshok17). Al [comunicar un fallo](https://github.com/piroshok17/Flenvar/issues), indica la versión y los pasos para reproducirlo. Evita publicar credenciales, códigos de acceso, direcciones privadas o registros completos.

**PRODUCTO NO OFICIAL DE MINECRAFT. SIN APROBACIÓN NI AFILIACIÓN CON MOJANG O MICROSOFT.**
