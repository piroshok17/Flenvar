# <img src="media/icon.svg" width="36" alt=""> Flenvar

**Alpha privada 0.10.1 · Windows x64 · Rust** &nbsp; [English](README.md) · [Acceso a la API en inglés](API.md) · [Privacidad](PRIVACY.md#privacidad)

Flenvar es un launcher independiente para Minecraft: Java Edition. Puedes mantener una partida Vanilla y otra con mods de Fabric en instancias separadas, cada una con sus propios mundos, ajustes y límite de memoria.

**La solicitud de acceso a los servicios de Minecraft está pendiente de resolución.** Para jugar se necesita una sesión válida, una licencia de Java Edition y un perfil de jugador. Puedes gestionar las instancias sin iniciar sesión. Este repositorio contiene únicamente documentación y capturas.

![Inicio sin sesión con la portada Taiga nevada y tres instancias independientes](media/home-es.png)

## Para qué se solicita acceso

Cuando el jugador decide iniciar sesión, Microsoft gestiona la autenticación en el navegador. Flenvar utiliza la autorización de Xbox para obtener una sesión de Minecraft, comprobar la licencia y recuperar el perfil de Java Edition antes de iniciar el juego directamente. Flenvar no incluye una copia de Minecraft.

Las pruebas de cuenta usan respuestas simuladas. Queda por verificar el arranque completo con una cuenta real. [Consultas, gestión de errores y pruebas en inglés](API.md).

## Funciones de esta versión

| Apartado | Funciones |
| --- | --- |
| Instalación | Comprobar archivos con los metadatos de Mojang, reutilizar descargas y elegir Java 21 o 25. |
| Fabric | Instalar el cargador en versiones compatibles, revisar dependencias e importar packs de Modrinth en instancias independientes. |
| Contenido local | Desactivar mods, buscar actualizaciones y recuperar archivos de la papelera de cada instancia. |
| Personalización | Cambiar portadas, elegir español, inglés o ruso y activar Discord Rich Presence de forma opcional. |

![Catálogo de Fabric con el pack de rendimiento y la instalación individual de mods](media/mods-es.png)

Nahui Hardcore e Isla flotante son ejemplos. La etiqueta NeoForge corresponde a una plantilla. Esta versión solo instala Vanilla y Fabric.

Proyecto de [piroshok17](https://github.com/piroshok17). Para consultas públicas, usa [Issues](https://github.com/piroshok17/Flenvar/issues). Nunca publiques códigos de acceso, tokens ni líneas de comandos de procesos.

**PRODUCTO NO OFICIAL DE MINECRAFT. SIN APROBACIÓN NI AFILIACIÓN CON MOJANG O MICROSOFT.**
