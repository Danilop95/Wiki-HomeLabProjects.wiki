# Documentación C# Documentación Completa para Servidores de Factorio

## Índice

1. [Tipos de Servidores](#tipos-de-servidores)
2. [Cómo Instalar Mods en tu Servidor de Factorio](#cómo-instalar-mods-en-tu-servidor-de-factorio)
3. [Cómo Instalar Mods en el Cliente de Factorio](#cómo-instalar-mods-en-el-cliente-de-factorio)
4. [Cómo unirse a un servidor de Factorio](#cómo-unirse-a-un-servidor-de-factorio)

## Tipos de Servidores

| Tipo de Servidor | Descripción |
|------------------|-------------|
| [Clusterio](#Clusterio)        | Clusterio es un sistema que permite la operación de servidores maestros y esclavos en Factorio. Permite configurar nodos de gestión y nodos de servidor de juegos para una experiencia de juego escalable y personalizable. |
| [Factorio](#Factorio)         | Un servidor de Factorio dedicado que ofrece una experiencia de juego estándar para los jugadores. Permite configurar la versión de Factorio, el número máximo de jugadores, y otras opciones de juego. |
| [Factorio-ModUpdate](#Factorio-ModUpdate) | Similar al servidor de Factorio estándar, pero con la capacidad adicional de actualizar automáticamente los mods instalados en el servidor. Esto facilita la gestión de mods y mantiene el servidor actualizado con las últimas versiones de los mods. |

### Clusterio

#### Variables de Servicio

| Variable              | Descripción                                                                                   | Valores Permitidos                               |
|-----------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------|
| **Modo del Servidor** | Establece el modo de operación del clúster del servidor, puede ser "master" o "slave".        | `master` o `slave`                               |
| **Nivel de Registro** | Nivel de detalle de los registros del servidor.                                                | `"none"`, `"fatal"`, `"error"`, `"warn"`, `"audit"`, `"info"`, `"verbose"` |
| **Administrador del Servidor** | Nombre de cuenta de superadministrador.                                           | Máximo 64 caracteres                            |
| **Nombre del Esclavo** | Nombre del servidor esclavo en la interfaz web maestra.                                         | Máximo 20 caracteres                             |
| **URL del Maestro**   | URL de conexión al servidor maestro.                                                          | Máximo 64 caracteres                             |
| **Token del Maestro** | Token de autenticación utilizado para conectarse al servidor maestro.                          | Máximo 256 caracteres                            |
| **Plugins**            | Plugins de Clusterio para instalar. Separar con espacio.                                        | Máximo 512 caracteres                            |
| **Nombre del Clúster** | Nombre de su servidor maestro de Cluster.                                                     | Máximo 20 caracteres                             |

### Factorio

#### Variables de Servicio

| Variable                      | Descripción                                                                                   | Valores Permitidos                               |
|-------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------|
| **Versión de Factorio**       | Versión de Factorio a instalar y utilizar.                                                     | Entre 3 y 12                                     |
| **Máximo de Jugadores**       | Número total de espacios permitidos en el servidor.                                             | Entre 1 y 100                                    |
| **Nombre del Guardado**       | Nombre del guardado para el servidor.                                                          | Entre 1 y 100 caracteres alfanuméricos           |
| **Token del Servidor**        | Su token de factorio.com, necesario para que su servidor sea visible en la lista pública.      | Máximo 100 caracteres alfanuméricos              |
| **Nombre del Servidor**       | Nombre del juego tal como aparecerá en la lista de juegos.                                      | Máximo 100 caracteres                            |
| **Descripción del Servidor**  | Descripción del juego que aparecerá en la lista.                                               | Máximo 200 caracteres                            |
| **Nombre de Usuario del Servidor** | Nombre de usuario utilizado para el servidor.                                             | Máximo 40 caracteres                             |
| **Intervalo de Guardado Automático** | Tiempo entre guardados automáticos especificado en minutos.                            | Entre 1 y 3 dígitos                               |
| **Ranuras de Guardado Automático**   | El número de guardados automáticos a mantener.                                            | Entre 1 y 3 dígitos                               |
| **Expulsión por Inactividad** | Tiempo especificado en minutos para expulsar a los jugadores inactivos. 0 está apagado.       | Entre 1 y 3 dígitos                               |

### Factorio-ModUpdate

(Mismo que Factorio)

## Cómo Instalar Mods en tu Servidor de Factorio

Instalar mods es una excelente manera de personalizar tu experiencia de juego. Puedes instalar mods simples que agregarán elementos al juego o instalar mods complejos que alterarán cómo funciona el juego. Esta guía te mostrará cómo instalar mods en tu servidor de Factorio fácilmente.

1. Encuentra el mod que te gustaría usar en el Portal de Mods de Factorio.
2. Haz clic en Descargar.
3. Conéctate a tu servidor a través de FTP.
4. Abre el directorio Mods.
5. Sube el archivo .zip.
6. Reinicia tu servidor.
¡Ahora has instalado mods en tu servidor!

Nota: Los mods de Factorio no funcionarán si descomprimes los archivos. Asegúrate de subir solo archivos .zip.

## Cómo Instalar Mods en el Cliente de Factorio

1. Descarga el mod de tu elección desde el Portal de Mods.
2. Abre la carpeta de mods de la aplicación. La ubicación de esta carpeta depende de tu sistema operativo actual:
   - Para Windows: C:/Users/NombreDeUsuario/AppData/Roaming/Factorio/mods/
   - Para Linux: ~/.factorio/mods/
   - Para Mac OS X: ~/Library/Application Support/factorio/mods/
3. Arrastra el archivo .zip comprimido a la carpeta.
4. Reinicia tu juego.
Puedes administrar tus mods instalados dentro de la página de Mods en el juego, ubicada en el menú principal.

# Cómo unirse a un servidor de Factorio



## Configuración del Token del Servidor

Si deseas unirte a tu servidor a través del navegador público, primero deberás configurar el token del servidor.

1. Visita el sitio web [Perfil de Factorio](https://www.factorio.com/profile).
2. Inicia sesión en tu cuenta existente o regístrate.
3. En la página de perfil, busca la sección Token Factorio.
4. Presiona el botón Reveal y luego copia la cadena de caracteres.
5. Navega hasta el Panel de HomelabProjects, luego dirígete a la pestaña Customizations.
6. En el campo Token, pega la cadena de caracteres copiada y en Username, ingresa el nombre de usuario de tu perfil de Factorio.
7. Regresa al panel principal y reinicia el servidor para cargar estos cambios.

## Unirse con una Dirección IP

1. Visita la página del Panel de HomelabProjects y luego inicia sesión.
2. Desplázate hacia abajo hasta la sección `IP:Port` del panel.
3. A la derecha, copia la dirección IP completa.
4. Inicia el juego Factorio en tu computadora.
5. En el menú, selecciona Multiplayer, seguido por Connect to address.
6. En la ventana emergente, pega la IP de tu servidor, luego presiona Connect.

## Unirse con el Navegador del Juego

1. Inicia Factorio desde tu computadora.
2. En el menú, selecciona Multiplayer, seguido por Browse public games.
3. Utiliza el botón de búsqueda o los filtros para limitar los resultados de un servidor.
4. Selecciona el servidor que deseas utilizar para que aparezcan los detalles.
5. Presiona el botón verde "Unirse al juego" para conectarte al servidor.

Una vez que te hayas unido al servidor, podrás unirte rápidamente al servidor más reciente desde el menú principal. Esto puede ser beneficioso después de realizar un reinicio o simplemente para unirte al servidor deseado sin repetir estos pasos cada vez.

## Problemas Comunes

- **El Servidor no se Inicia:** Asegúrate de configurar correctamente el servidor en modo público. Agrega tanto el nombre de usuario como el token de tu cuenta en la pestaña de personalizaciones. Una vez agregada la información necesaria, simplemente reinicia el servidor del juego desde el panel antes de volver a intentarlo.

- **No se Puede Establecer la Comunicación de Red con el Servidor:** Asegúrate de que el servidor esté iniciado y en línea desde el Panel HomelabProjects. Confirma que la dirección IP ingresada para el juego coincida con la que se muestra en el panel del servidor, luego intenta conectarte nuevamente.

Para obtener más información, consulta la [Página de Steam de Factorio](https://store.steampowered.com/app/427520/Factorio/).
