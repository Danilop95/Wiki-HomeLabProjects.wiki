# Documentación de Conan Exiles

## Introducción

Conan Exiles es un juego de supervivencia en un mundo abierto basado en el universo de Conan el Bárbaro. Para disfrutar al máximo del juego, puedes configurar y administrar tu propio servidor de Conan Exiles para jugar con amigos u otros jugadores en línea. A continuación, se detallan las variables de servicio disponibles para configurar un servidor de Conan Exiles.

## Variables de Servicio

| Variable | Descripción | Valores Permitidos |
|----------|-------------|--------------------|
| **App id** | El ID correspondiente al juego para descargar. | `443030` |
| **Auto Update** | Decide si deseas actualizar automáticamente tu servidor. | `1` (Sí) o `0` (No) |
| **Query Port** | Puerto de consulta del servidor. | Entre 1 y 65535 |
| **Server Name** | El nombre de tu servidor. | Máximo 40 caracteres |
| **Server Password** | Contraseña del servidor. | Máximo 255 caracteres |
| **WINEDEBUG** | Opciones de depuración de Wine. | Cualquier valor de cadena |
| **WINEPATH** | Ruta de Wine. | Ruta del sistema de archivos |
| **WINETRICKS_RUN** | Ejecutar trucos de Wine. | Cualquier valor de cadena |
| **Windows** | ¿Instalar Windows en el servidor? | `1` (Sí) o `0` (No) |
| **Rcon port** | Puerto de acceso administrativo remoto. | Entre 1 y 65535 |


