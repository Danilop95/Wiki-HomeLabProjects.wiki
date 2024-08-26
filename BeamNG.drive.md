# Documentación de BeamNG.drive

## Índice

1. [Introducción](#introducción)
2. [BeamMP Servers](#beammp-servers)
3. [Variables de Configuración de Servidores BeamMP](#variables-de-configuración-de-servidores-beammp)
   - [Explicación de Variables](#explicación-de-variables)
   - [Cómo Obtener la Clave de Autenticación](#cómo-obtener-la-clave-de-autenticación)
4. [Mapas Disponibles](#mapas-disponibles)
   - [Lista de Mapas](#lista-de-mapas)
---

## Introducción

**BeamNG.drive** es un simulador de vehículos en un mundo abierto que ofrece una experiencia realista de conducción y física de vehículos. Para maximizar la experiencia de juego, puedes configurar y administrar diferentes tipos de servidores para jugar con amigos u otros jugadores en línea.

### BeamMP Servers

![image](https://github.com/user-attachments/assets/b555e73e-0815-406d-89fb-b4c417a7a371)


Los **servidores BeamMP** ofrecen opciones avanzadas de configuración para crear entornos de juego personalizados y mejorar la experiencia multijugador en BeamNG.drive. Estos servidores permiten ajustar diversas variables para adaptarse a las necesidades y preferencias de los jugadores.

## Variables de Configuración de Servidores BeamMP

A continuación, se detallan las variables de servicio disponibles para configurar un servidor BeamMP:

| Variable                 | Descripción                                                                                          | Valores Permitidos                                |
|--------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| **Server Name**          | El nombre de tu servidor. Esto es lo que aparece en la lista de servidores.                           | Máximo 128 caracteres                              |
| **Server Description**   | Establece la descripción del servidor.                                                               | Máximo 128 caracteres                              |
| **BeamMP Server Version**| La versión del servidor BeamMP que se instalará.                                                     | `latest` o versiones específicas (ejemplo: v3.1.0) |
| **Authentication Key**   | La clave de autenticación para tu servidor.                                                          | Máximo 64 caracteres                               |
| **Max Players**          | El número máximo de jugadores permitidos en el servidor.                                             | Entre 1 y 100                                      |
| **Private**              | ¿Debería ser el servidor privado?                                                                    | `true` o `false`                                   |
| **Max Cars**             | El número máximo de autos permitidos por jugador.                                                    | Entre 1 y 10                                       |
| **Map**                  | El mapa para tu servidor.                                                                            | [Consulta la lista de mapas disponibles](#lista-de-mapas)                     |
| **Chat logging**         | Habilitar el registro de chat por el servidor.                                                       | `true` o `false`                                   |
| **Match**                | El tipo de emparejamiento para el servidor.                                                          | `Server-debian` o `Server-linux`                   |


### Cómo Obtener la Clave de Autenticación

La **Authentication Key** es una clave única necesaria para la autenticación del servidor en BeamMP. Sigue estos pasos para obtener tu clave de autenticación:

1. Visita el sitio oficial de BeamMP [aquí](https://beammp.com/).
2. Crea una cuenta o inicia sesión si ya tienes una.
3. Navega a la sección de configuración del servidor.
4. Genera una nueva clave de autenticación desde el panel de usuario.
5. Copia la clave generada y pégala en el archivo de configuración de tu servidor bajo la variable **Authentication Key**.

## Mapas Disponibles

A continuación se muestra una tabla con los mapas disponibles para tu servidor BeamMP. Cada mapa tiene una breve descripción y una ruta de archivo correspondiente para su configuración en el servidor.

| Mapa                  | Descripción                                                                                                                                 | Ruta del archivo                           | Imagen del Mapa |
|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|-----------------|
| **gridmap_v2**        | Un mapa básico y abierto diseñado para pruebas generales y experimentación con físicas de vehículos.                                         | `/levels/gridmap/info.json`                | ![image](https://github.com/user-attachments/assets/a33854c9-f8bc-4352-bfe5-b9e1e38d5193) |
| **automation_test_track** | Un circuito de pruebas detallado, ideal para probar el rendimiento y la maniobrabilidad de los vehículos.                                | `/levels/automation_test_track/info.json`   | ![image](https://github.com/user-attachments/assets/b364b969-5ed0-439e-82db-39fe42c667bd) |
| **east_coast_usa**    | Un mapa que representa un pequeño pueblo y áreas rurales del este de Estados Unidos, con una mezcla de carreteras pavimentadas y caminos de tierra. | `/levels/east_coast_usa/info.json`         | ![image](https://github.com/user-attachments/assets/7f663821-08a3-4c00-8d6d-2ce5e96f40c4) |
| **hirochi_raceway**   | Un circuito de carreras profesional con varias configuraciones de pista, ideal para carreras competitivas.                                   | `/levels/hirochi_raceway/info.json`        | ![image](https://github.com/user-attachments/assets/fe043615-cc68-4251-ad15-3392de4ab55f) |
| **italy**             | Un mapa extenso que representa una región costera italiana con carreteras sinuosas y pueblos pintorescos.                                     | `/levels/italy/info.json`                  | ![image](https://github.com/user-attachments/assets/ec1b12c0-763b-406f-8e1e-ff8625110119) |
| **jungle_rock_island**| Una isla tropical con caminos desafiantes y terrenos variados, perfecta para conducción todoterreno.                                          | `/levels/jungle_rock_island/info.json`     | ![image](https://github.com/user-attachments/assets/296519ed-c786-4528-bb7f-dbd2d82a33d1) |
| **industrial**        | Un entorno industrial con fábricas, almacenes y obstáculos, ideal para pruebas de vehículos industriales o maniobras de precisión.            | `/levels/industrial/info.json`             | ![image](https://github.com/user-attachments/assets/06182110-113f-4738-a211-93cc4861e111) |
| **small_island**      | Una pequeña isla con carreteras estrechas y paisajes pintorescos, adecuada para conducción casual o carreras cortas.                          | `/levels/small_island/info.json`           | ![image](https://github.com/user-attachments/assets/3a03376c-adce-4197-83d1-2747b6cabe54) |
| **smallgrid**         | Un mapa de prueba simple, ideal para configuraciones rápidas y pruebas de físicas de vehículos.                                               | `/levels/smallgrid/info.json`              | ![image](https://github.com/user-attachments/assets/e2ebd3a8-a238-498e-94e9-0e5ef42ac2ab) |
| **utah**              | Un mapa basado en los paisajes desérticos de Utah, con cañones, carreteras de montaña y senderos todoterreno.                                 | `/levels/utah/info.json`                   | ![image](https://github.com/user-attachments/assets/229cb6e7-78d9-48f7-a845-17bcf3925ff4) |
| **west_coast_usa**    | Un extenso mapa urbano y suburbano basado en la costa oeste de Estados Unidos, con autopistas y calles de la ciudad.                          | `/levels/west_coast_usa/info.json`         | ![image](https://github.com/user-attachments/assets/32eaf776-26aa-411a-967d-2f89c5e51fcb) |
| **driver_training**   | Un mapa diseñado para la práctica de habilidades de conducción, con diversos escenarios de entrenamiento.                                     | `/levels/driver_training/info.json`        | ![Driver Training](URL_IMAGEN_DRIVER_TRAINING) |
| **derby**             | Un estadio de derbi de demolición, ideal para competiciones destructivas y pruebas de choque.                                                 | `/levels/derby/info.json`                  | ![Derby](URL_IMAGEN_DERBY) |