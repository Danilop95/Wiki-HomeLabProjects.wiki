# Documentación para Servidores Ark: Survival Evolved

## Índice
- [Configuración del Servidor](#configuración-del-servidor)
- [Información sobre los Mapas en ARK](#información-sobre-los-mapas-en-ark)
- [Cómo Añadir Mods](#cómo-añadir-mods)
  - [En el Servidor](#en-el-servidor)
  - [En el Cliente](#en-el-cliente)
- [Consejos Adicionales](#consejos-adicionales)

## Configuración del Servidor

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/c1780926-6477-402f-abf1-65ce04756065)


| Opción              | Descripción                                                      | Valores Permitidos                                        |
|---------------------|------------------------------------------------------------------|----------------------------------------------------------|
| **Server Password** | Contraseña que los jugadores deben proporcionar para unirse al servidor. | Valor predeterminado: `Ninguno` |
| **Admin Password**  | Contraseña para acceder a los comandos de administrador.        | Valor predeterminado: `ajhsdgJHASGDJAHsgdjhagsd87234234234hj234` |
| **Server Map**      | Mapa utilizado en el servidor.                                  | Opciones: `TheIsland`, `TheCenter`, `Ragnarok`, `ScorchedEarth_P`, `Aberration_P`, `Extinction`, `Valguero_P`, `Genesis`, `CrystalIsles`, `Gen2`, `Fjordur` |
| **Server Name**     | Nombre del servidor ARK que aparece en la lista pública.        | Valor predeterminado: `[ESP] HomeLabProjects #1` |
| **Rcon Port**       | Puerto RCON para usar con herramientas RCON.                    | Valor predeterminado: `27016` |
| **Query Port**      | Puerto de consulta para el navegador del servidor Steam y ARK.  | Valor predeterminado: `27015` |
| **Auto-update**     | Actualiza automáticamente el servidor al iniciarse.             | `0` para desactivar, `1` para activar |
| **Battle Eye**      | Activa el sistema anti-trampas BattleEye.                        | `0` para desactivar, `1` para activar |
| **App ID**          | ID de aplicación para Ark en Steam para actualizaciones.        | Valor predeterminado: `376030` |
| **Additional Arguments** | Argumentos adicionales para iniciar el servidor.           | Ejemplo: `-crossplay -exclusivejoin` |
| **Mods**            | IDs de mods separados por comas para cargar en el servidor.     | Ejemplo: `761535755,1404697612` |
| **Max Players**     | Número máximo de jugadores permitidos simultáneamente.          | Valor predeterminado: `12` |


### Información sobre los Mapas en ARK: Survival Evolved

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/3dde937a-2f64-4e73-954d-6a5a6f04d59f)


| **Mapa**             | **Descripción**                                              | **Link a la Wiki**                                         |
|----------------------|--------------------------------------------------------------|----------------------------------------------------------|
| **TheIsland**        | El mapa original del juego, que incluye playas, selvas, y una gran variedad de criaturas. | [ARK Wiki - TheIsland](https://ark.fandom.com/wiki/The_Island) |
| **TheCenter**        | Un mapa más grande que The Island, con una gran diversidad de biomas y estructuras únicas. | [ARK Wiki - TheCenter](https://ark.fandom.com/wiki/The_Center) |
| **Ragnarok**         | Un mapa extenso con paisajes inspirados en mitologías nórdicas, incluye volcanes, castillos y más. | [ARK Wiki - Ragnarok](https://ark.fandom.com/wiki/Ragnarok) |
| **ScorchedEarth_P**  | Un mapa desértico con nuevas criaturas, paisajes áridos y tormentas de arena. | [ARK Wiki - ScorchedEarth_P](https://ark.fandom.com/wiki/Scorched_Earth) |
| **Aberration_P**     | Un mapa subterráneo con biomas bioluminiscentes y criaturas mutadas. | [ARK Wiki - Aberration_P](https://ark.fandom.com/wiki/Aberration) |
| **Extinction**       | Un mapa apocalíptico con criaturas corruptas y ciudades en ruinas. | [ARK Wiki - Extinction](https://ark.fandom.com/wiki/Extinction) |
| **Valguero_P**       | Un mapa con varios biomas únicos, como llanuras heladas, selvas y biomas subterráneos. | [ARK Wiki - Valguero_P](https://ark.fandom.com/wiki/Valguero) |
| **Genesis**          | Un mapa dividido en varios biomas que incluyen una selva, un océano, un volcán y más. | [ARK Wiki - Genesis](https://ark.fandom.com/wiki/Genesis:_Part_1) |
| **CrystalIsles**     | Un mapa con entornos de fantasía, como islas flotantes, biomas de cristales y más. | [ARK Wiki - CrystalIsles](https://ark.fandom.com/wiki/Crystal_Isles) |
| **Gen2**             | Un mapa dividido en dos hemisferios con tecnología avanzada y entornos alienígenas. | [ARK Wiki - Gen2](https://ark.fandom.com/wiki/Genesis:_Part_2) |
| **Fjordur**          | Un mapa inspirado en paisajes nórdicos con islas, fiordos y biomas únicos. | [ARK Wiki - Fjordur](https://ark.fandom.com/wiki/Fjordur) |

## Cómo Añadir Mods

### En el Servidor
1. **Encuentra y Descarga Mods:** Ve a [Steam Workshop](https://steamcommunity.com/app/346110/workshop/) para encontrar y suscribirte a los mods deseados.
2. **Obten los IDs de los Mods:** Cada mod tiene un ID único. Copia estos IDs de las URLs de Steam Workshop.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/57df0ee3-f499-4aa5-b498-53cae2bf2057)

3. **Configura los Mods en el Servidor:** Inserta los IDs de los mods en la configuración del servidor en el campo `{{MOD_ID}}`, separados por comas.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/85c7a339-d481-4d97-bb43-2701ef95299f)

4. **Argumentos Adicionales:** Algunos mods requieren argumentos adicionales para funcionar. Usa `{{ARGS}}` para agregar argumentos como `-crossplay`.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/a56be8c4-52ce-4a3f-ad99-cab545b5f406)


5. **Reinicia el Servidor:** Reinicia el servidor para que cargue los mods instalados.


### En el Cliente
1. **Suscríbete a los Mods:** Desde [Steam Workshop](https://steamcommunity.com/app/346110/workshop/), encuentra el mod deseado y haz clic en "Suscribirse".
2. **Espera a la Descarga Automática:** Steam descargará automáticamente el mod en tu cliente.
3. **Inicia el Juego:** Abre ARK y asegúrate de que el mod esté activo en la sección de "Mods".

> [!WARNING]
> - **Compatibilidad:** Asegúrate de que los mods sean compatibles con la versión de ARK que estás ejecutando.
> - **Documentación del Mod:** Consulta la documentación específica del mod para instrucciones detalladas sobre la instalación y el uso.

## Consejos Adicionales

> [!IMPORTANT]
> - **Backups:** Haz copias de seguridad de tu servidor antes de instalar mods para evitar problemas en caso de incompatibilidad.
> - **Auto-update:** Activa la actualización automática para mantener tu servidor actualizado.

> [!TIP]
> - Suscríbete a mods en [Steam Workshop](https://steamcommunity.com/app/346110/workshop/) para descargarlos automáticamente.
> - Contacta a soporte en [info@homelabprojects.es](mailto:info@homelabprojects.es) para obtener más ayuda.
