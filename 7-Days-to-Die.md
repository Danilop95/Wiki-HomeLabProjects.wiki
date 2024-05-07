# Documentación para Servidores 7 Days to Die

## Configuración de Servidor

| Opción             | Descripción                                              | Valores Permitidos             |
|--------------------|----------------------------------------------------------|--------------------------------|
| **Max Players**    | Número máximo de jugadores permitidos simultáneamente.   | Valor predeterminado: `8`     |
| **Game Difficulty**| Dificultad del juego, de 0 (más fácil) a 5 (más difícil). | Rango: `0` a `5`              |
| **Source AppID**   | ID de la aplicación para 7 Days to Die.                  | Valor predeterminado: `294420`|
| **Auto Update**    | Actualiza automáticamente el servidor al iniciarse.      | `0` para desactivar, `1` para activar |
| **ld lib path**    | Define la ruta de la biblioteca de Linux para el juego.  | Valor predeterminado: `.`     |
| **Beta Branch**    | Rama beta para instalar, requiere reinstalación para cambiar. | Valor predeterminado: N/A |
| **Telnet Password**| Contraseña opcional para acceder a Telnet.               | Valor predeterminado: `N/A`   |
| **Telnet Port**    | Puerto para conexiones Telnet.                           | Valor predeterminado: `8081`  |
| **Network Protocols** | Protocolos de red que no se deben usar.                | Ejemplo: `LiteNetLib, SteamNetworking`|

### Configuraciones Adicionales

- **Max Players:** El valor predeterminado es `8`. Para cambiar el número de jugadores, ajusta el valor de `{{MAX_PLAYERS}}`.
  
- **Game Difficulty:** Configura el nivel de dificultad con un valor entre `0` (más fácil) y `5` (más difícil).

- **Auto Update:** Activa la actualización automática configurando `{{AUTO_UPDATE}}` a `1`. Esto mantendrá el servidor actualizado con la última versión.

- **Telnet:** Para habilitar Telnet, configura una contraseña en `{{PASSWORD}}` y define el puerto en `{{TELNET_PORT}}`.

## Cómo Añadir Mods

> [!TIP]
> Sigue estos pasos para añadir mods a 7 Days to Die:
> 1. **Encuentra y Descarga Mods:** Ve a [Nexus Mods](https://www.nexusmods.com/7daystodie) o [7 Days to Die Mods](https://7daystodiemods.com) para encontrar y descargar mods.
> 2. **Extrae y Sube los Mods:** Extrae los archivos `.zip` o `.rar` y sube las carpetas a `Mods` en tu servidor. 
>     - Usa un cliente FTP para acceder al servidor.
> 3. **Configura los Mods:** Algunos mods pueden requerir configuraciones adicionales.
>     - Encuentra los archivos de configuración en la carpeta `Configs`.
> 4. **Reinicia el Servidor:** Reinicia el servidor para que los mods sean cargados.

> [!WARNING]
> - Asegúrate de que los mods sean compatibles con la versión de 7 Days to Die que estás ejecutando.
> - Consulta la documentación del mod para más detalles específicos sobre la instalación.

## Consejos Adicionales

> [!IMPORTANT]
> - **Backups:** Haz una copia de seguridad de tu servidor antes de instalar mods para evitar posibles problemas.
> - **Beta Branch:** Si decides cambiar de rama beta, realiza una reinstalación completa del servidor.

> [!TIP]
> - Visita [7 Days to Die Mods](https://7daystodiemods.com) para encontrar mods y su documentación.
> - Contacta a soporte en [info@homelabprojects.es](mailto:info@homelabprojects.es) para más ayuda.
