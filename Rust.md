# Documentación para Servidores Rust

## Índice
1. [Tipos de Servidores](#tipos-de-servidores)
2. [Configuraciones para Cada Tipo de Servidor](#configuraciones-para-cada-tipo-de-servidor)
   - [Vanilla](#vanilla)
   - [Autowipe](#autowipe)
   - [Staging](#staging)
3. [Cómo Añadir un Mapa Personalizado](#cómo-añadir-un-mapa-personalizado)
4. [Cómo Añadir Mods con Oxide](#cómo-añadir-mods-con-oxide)
5. [Consejos Adicionales](#consejos-adicionales)

## Tipos de Servidores

| Tipo de Servidor | Descripción | Casos de Uso |
|------------------|-------------|--------------|
| **Vanilla** | Servidor estándar de Rust con la experiencia de juego predeterminada. Es uno de los pocos servidores con soporte para Oxide. | Servidores que quieren una experiencia sin modificaciones. |
| **Autowipe** | El servidor elimina automáticamente datos y se reinicia con cada actualización. Soporta Oxide. | Ideal para servidores que buscan mantener frescura y contenido actualizado. |
| **Staging** | Versión en desarrollo utilizada para pruebas y nuevas características. | Servidores que desean probar las últimas características antes del lanzamiento oficial. |

## Configuraciones para Cada Tipo de Servidor

### **Vanilla**
- **Server Name:** El nombre del servidor en la lista pública.
  - Valor predeterminado: `A Rust Server`
  - Consejos: Elige un nombre único para atraer jugadores.
  
- **Level:** Tipo de mapa para el servidor.
  - Opciones: `Procedural Map`, `Custom Map`
  - Valor predeterminado: `Procedural Map`
  - **Tipos de mapa:**
    | Tipo de Mapa         | Descripción                                                              |
    |----------------------|--------------------------------------------------------------------------|
    | **Procedural Map**   | Mapa generado automáticamente en cada arranque con un tamaño específico.|
    | **Custom Map**       | Permite usar mapas personalizados con diseño propio.                    |
  
- **Description:** Descripción bajo el título del servidor.
  - Valor predeterminado: `Powered by Pterodactyl`
  - Consejos: Usa `\n` para saltos de línea.

- **OxideMod:** Activa o desactiva el soporte para Oxide.
  - Valor: `1` para activado, `0` para desactivado
  - Usar si necesitas soporte para mods.

- **World Size:** Tamaño del mapa, influye en el tamaño del mundo generado.
  - Valor predeterminado: `3000`
  - Rango: `1000` a `6000`
  - Consejos: Ajusta este valor según el tamaño de tu comunidad.

### **Autowipe**
- **Regen Server:** Limpia el servidor y regenera el seed al reinstalar.
  - Valor: `1` para activar, `0` para desactivar
  - Usar si quieres un servidor limpio con cada actualización.
  
- **Files to Remove:** Lista de archivos a eliminar durante la regeneración.
  - Configura los archivos a eliminar.

- **Level:** Tipo de mapa para el servidor.
  - Opciones: `Procedural Map`, `Custom Map`
  - Valor predeterminado: `Procedural Map`

- **OxideMod:** Activa o desactiva el soporte para Oxide.
  - Valor: `1` para activado, `0` para desactivado
  - Usar si necesitas soporte para mods.

### **Staging**
- **Branch:** Selecciona la rama a instalar.
  - Opciones: `staging`, `workcart`
  - Usar si quieres probar las últimas características.

- **SRCDS_APPID:** Identificador para el staging.
  - Valor: `258550`

- **Level:** Tipo de mapa para el servidor.
  - Opciones: `Procedural Map`, `Custom Map`
  - Valor predeterminado: `Procedural Map`

## Cómo Añadir un Mapa Personalizado

> [!TIP]
> Para usar un mapa personalizado:
> 1. Sube el archivo `.map` o `.sav` a una carpeta de tu elección en el servidor.
> 2. Copia la URL directa del archivo.
> 3. Pega la URL en el campo `Custom Map URL` en la configuración del servidor.
> 4. Reinicia el servidor para aplicar los cambios.

## Cómo Añadir Mods con Oxide

> [!TIP]
> Sigue estos pasos para añadir mods con Oxide:
> 1. **Instala Oxide:** Asegúrate de que Oxide esté activado en la configuración del servidor. Solo está disponible para los tipos de servidor Vanilla y Autowipe.
> 2. **Descarga los Mods:** Ve a [uMod](https://umod.org/) o [Oxide](https://umod.org) para descargar los mods. Los mods suelen descargarse como archivos `.dll`.
> 3. **Sube los Mods:** Sube los archivos `.dll` a la carpeta `oxide/plugins` en tu servidor.
>     - Usa un cliente FTP para acceder al servidor.
> 4. **Configura los Mods:** Algunos mods tienen archivos de configuración adicionales que necesitarás configurar.
>     - Encuentra los archivos de configuración en `oxide/config`.
>     - Abre los archivos `.json` y ajusta los valores según tus necesidades.
> 5. **Reinicia el Servidor:** Reinicia el servidor para cargar los mods.
>     - Los mods deberían activarse automáticamente después del reinicio.

> [!IMPORTANT]
> - Asegúrate de que los mods sean compatibles con tu versión de Rust.
> - Verifica la documentación del mod para cualquier paso adicional específico.
> - Si encuentras problemas con los mods, consulta el soporte en el sitio web de uMod o contacta a [info@homelabprojects.es](mailto:info@homelabprojects.es).


## Consejos Adicionales

> [!IMPORTANT]
> - El servidor puede tardar unos minutos en aparecer en la lista de servidores.
> - Asegúrate de establecer correctamente el nombre del servidor.

> [!TIP]
> - Para servidores con mods, asegúrate de activar Oxide (disponible solo en Vanilla y Autowipe).
> - Visita [Oxide](https://umod.org) para encontrar mods y su documentación.

> [!WARNING]
> - Si tienes problemas o necesitas ayuda con la configuración, contacta a soporte en [info@homelabprojects.es](mailto:info@homelabprojects.es).
