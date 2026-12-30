# <img src="media/icon.svg" width="36" alt=""> Flenvar

**Alpha privada 0.24.0 · Windows x64 · Rust** &nbsp; [English](README.md) · [Revisión de la API](API.md) · [Privacidad](PRIVACY.md#privacidad)

Flenvar es un launcher independiente para Minecraft: Java Edition. Cada instancia tiene sus propios mundos, mods, límite de memoria y ajustes de ventana. Flenvar prepara los archivos y ejecuta Java directamente.

**Estado del inicio de sesión.** Hemos solicitado acceso a los servicios de Minecraft. El último intento real del que tenemos constancia devolvió HTTP 403 al solicitar la sesión de Minecraft, antes de comprobar la licencia. Queda pendiente verificar el arranque completo con una cuenta válida. Este repositorio público contiene únicamente documentación y capturas.

![Inicio de Flenvar sin sesión, con la instancia activa y el botón Jugar](media/home-es.png)

## Funciones

- **Preparar una instancia.** Elige Vanilla o Fabric, configura Java 21 o 25 y reutiliza archivos verificados de una instalación local. Forge y NeoForge tienen soporte experimental para 1.21.1.
- **Analizar sin conexión.** En Instalación → Analizar sin conexión puedes ver qué archivos tiene Flenvar, cuáles puede copiar de `.minecraft` y cuánto falta por descargar. El análisis necesita los metadatos locales de la versión y conserva intactos los archivos.
- **Gestionar mods.** Busca en Modrinth, importa packs compatibles y comprueba dependencias. La prueba de Vanilla aislado conserva intactos los mods y mundos originales.
- **Proteger partidas.** Importa un mundo, crea una copia verificada antes de jugar o restaura una partida en una carpeta nueva.
- **Elegir destino.** Quick Play permite indicar un mundo o servidor al arrancar versiones compatibles. Jugar requiere una sesión válida de Microsoft, licencia de Java Edition y perfil de jugador.

| Mundos | Servidores guardados |
| --- | --- |
| ![Controles para crear copias y jugar](media/worlds-es.png) | ![Favoritos con direcciones ocultas](media/servers-es.png) |

## Pruebas realizadas

Java 25 localizó las clases de inicio de Vanilla y Fabric para 26.1.2. La prueba termina antes de abrir el juego. Consulta los [resultados y las solicitudes a la API](API.md) para conocer su alcance.

| Diagnóstico de arranque | Catálogo de Fabric |
| --- | --- |
| ![Prueba rápida de Java](media/diagnostics-es.png) | ![Instalación de mods](media/mods-es.png) |

Las capturas usan datos de ejemplo. La interfaz está disponible en español, inglés y ruso.

Proyecto de [piroshok17](https://github.com/piroshok17). Puedes [comunicar problemas](https://github.com/piroshok17/Flenvar/issues) sin compartir credenciales, códigos de dispositivo, direcciones privadas ni registros completos.

**PRODUCTO NO OFICIAL DE MINECRAFT. SIN APROBACIÓN NI AFILIACIÓN CON MOJANG O MICROSOFT.**
