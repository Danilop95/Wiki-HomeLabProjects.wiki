# Documentación para Servidores de Arma 3

## Índice

- [Configuración del Servidor](#configuración-del-servidor)
- [Cómo Cambiar Mapas](#cómo-cambiar-mapas)
- [Cómo Instalar Mods](#cómo-instalar-mods)
- [Consejos Adicionales](#consejos-adicionales)

## Configuración del Servidor

### Variables de Configuración

| Opción                        | Descripción |
|-------------------------------|-------------|
| **Steam Username**            | Nombre de usuario de Steam usado para instalaciones y actualizaciones. |
| **Steam Password**            | Contraseña de Steam, requerida para la instalación y actualizaciones. Steam Guard debe estar desactivado. |
| **Server Binary**             | Binario del servidor a ejecutar (32-bit o 64-bit). |
| **Max Players**               | Número máximo de jugadores permitidos en el servidor. |
| **Server Password**           | Contraseña del servidor para los usuarios que se conectan. |
| **Auto Update**               | Activa las actualizaciones automáticas del servidor. |
| **Disable Mod Downloads/Updates** | Deshabilita las descargas y actualizaciones de mods si la cuenta no posee el juego base. |
| **Download Creator DLCs**     | Activa la descarga de DLCs creados por la comunidad durante la actualización automática. |
| **Modlist File**              | Archivo de lista de mods exportado desde A3 Launcher. |
| **Additional Mods**           | Lista separada por puntos y comas de carpetas de mods adicionales. |
| **Repair**                    | Opciones para reparar y validar archivos del servidor. |
| **Advanced Settings**         | Configuraciones avanzadas como ID de aplicación dedicada y URL de configuración básica. |

## Cómo Cambiar Mapas

Para cambiar mapas en un servidor de Arma 3, debes ajustar la variable `{{MAP_NAME}}` en la configuración de inicio del servidor. Puedes especificar el nombre del mapa que deseas cargar cuando el servidor se inicie.

## Cómo Instalar Mods

### En el Servidor

1. **Descargar Mods:** Usa SteamCMD o gestiona descargas directamente desde el Workshop de Steam si tu cuenta tiene acceso.
2. **Configurar Archivo de Mods:** Lista los mods que deseas cargar en el archivo de configuración del servidor, utilizando la ruta correcta para cada mod.
3. **Actualizar el Servidor:** Asegúrate de que todos los mods estén actualizados antes de iniciar el servidor.

### En el Cliente

1. **Instalar Mods:** Los jugadores deben descargar e instalar los mismos mods que el servidor desde el Workshop de Steam o desde fuentes confiables.
2. **Verificar Mods:** Los jugadores deben asegurarse de que sus mods estén actualizados y sean compatibles con la versión del servidor.

## Consejos Adicionales

> [!NOTE]
> La información útil que los usuarios deben saber, incluso al ojear el contenido.

> [!TIP]
> Consejos útiles para hacer las cosas mejor o más fácilmente.

> [!IMPORTANT]
> Información clave que los usuarios necesitan saber para lograr sus objetivos.

> [!WARNING]
> Información urgente que necesita atención inmediata del usuario para evitar problemas.

> [!CAUTION]
> Advierte sobre los riesgos o resultados negativos de ciertas acciones.

