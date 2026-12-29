# <img src="media/icon.svg" width="36" alt=""> Flenvar

**Windows x64 · Rust · Alpha 4** &nbsp; / &nbsp; [English](README.md) · [Privacidad](PRIVACY.md#privacidad)

Flenvar es un launcher independiente para Minecraft Java Edition. Cada instancia tiene su propia carpeta de mundos y ajustes. Las instalaciones comparten los archivos del juego que ya se han verificado.

![Inicio de Flenvar con Supervivencia seleccionada](media/home-es.png)

## Estado del proyecto

La aplicación para Windows está en pruebas privadas. Este repositorio contiene la presentación y las capturas del proyecto. El ejecutable y el código fuente todavía no se distribuyen aquí.

| Función | Alpha 4 |
| --- | --- |
| Instancias | Puedes crear y editar perfiles. Cambiarles el nombre conserva la carpeta de juego. |
| Vanilla | Comprueba los archivos con los datos de Mojang, permite pausar la instalación y reutiliza los archivos válidos. |
| Java | Detecta copias locales de 64 bits y permite instalar Java 21 o 25 en una carpeta de Flenvar. |
| Idiomas | Español, inglés y ruso. Los nombres personalizados se mantienen. |
| Cuenta Microsoft | El flujo se ha probado con respuestas simuladas. El acceso real sigue pendiente. |
| Arranque directo | El proceso de Java se ha probado con un programa de prueba. Falta validar una partida con una cuenta real. |

Nahui Hardcore y Skyblock son perfiles de ejemplo. La instalación de cargadores de mods sigue en desarrollo.

## Acceso a los servicios de Minecraft

Flenvar necesita autenticar al usuario a través de Microsoft y Xbox, comprobar la licencia de Java Edition y obtener su perfil de Minecraft. Para iniciar el juego exige una sesión válida, una licencia y un perfil. La gestión de instancias está disponible sin iniciar sesión.

## Gestión de Java

El panel indica la versión necesaria, las instalaciones compatibles detectadas y el tamaño de la descarga opcional. Elegir un ejecutable local mantiene los ajustes de Java del sistema.

![Panel de Java 25 con el selector de archivos](media/java-es.png)

Desarrollado por [piroshok17](https://github.com/piroshok17). Para consultas públicas, usa [Issues](https://github.com/piroshok17/Flenvar/issues). Evita publicar códigos de acceso, tokens y líneas de comandos completas.

**Producto independiente, sin aprobación ni afiliación con Mojang o Microsoft.**
