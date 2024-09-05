# Guía para Configurar el Servidor de Assetto Corsa

Bienvenido a la guía completa de configuración del servidor de Assetto Corsa utilizando el panel **Panel.Homelabprojects.uk**. Esta guía te enseñará cómo editar los archivos de configuración (`server_cfg.ini`), añadir coches y pistas, subir mods personalizados y personalizar completamente tu servidor para una experiencia de simulación de carreras óptima.

## Índice

1. [Acceso a la Configuración del Servidor](#acceso-a-la-configuración-del-servidor)
2. [Editar el Archivo `server_cfg.ini`](#editar-el-archivo-server_cfg.ini)
   - [Configuraciones Básicas](#configuraciones-básicas)
   - [Sesiones de Carrera](#sesiones-de-carrera)
   - [Pistas](#pistas)
   - [Coches](#coches)
3. [Tablas de Pistas y Coches](#tablas-de-pistas-y-coches)
   - [Lista Completa de Pistas (Vanilla)](#lista-completa-de-pistas-vanilla)
   - [Lista Completa de Coches (Vanilla)](#lista-completa-de-coches-vanilla)
4. [Cómo Subir Pistas y Coches Personalizados](#cómo-subir-pistas-y-coches-personalizados)
   - [Subir Pistas](#subir-pistas)
   - [Subir Coches](#subir-coches)
5. [Consejos y Trucos Adicionales](#consejos-y-trucos-adicionales)

## Acceso a la Configuración del Servidor

Para comenzar, accede a tu servidor de Assetto Corsa a través de tu panel **Panel.Homelabprojects.uk**:

1. Inicia sesión en [Panel.Homelabprojects.uk](https://Panel.Homelabprojects.uk).
2. Selecciona tu servidor de Assetto Corsa de la lista de servidores disponibles.
3. Navega a la sección `Archivos` en el menú lateral izquierdo.
4. Encuentra y selecciona el archivo `server_cfg.ini` en la carpeta `/home/container/cfg/`.

## Editar el Archivo `server_cfg.ini`

El archivo `server_cfg.ini` es crucial para configurar tu servidor de Assetto Corsa. A continuación, se detallan las secciones y configuraciones más comunes que puedes ajustar.

### Configuraciones Básicas

Estas son las configuraciones principales que determinan el comportamiento básico del servidor:

| Configuración           | Descripción                                                                                            | Ejemplo            |
|-------------------------|--------------------------------------------------------------------------------------------------------|--------------------|
| `NAME`                  | Nombre del servidor que aparece en la lista pública de servidores.                                      | `HomeLabServer`    |
| `CARS`                  | Lista de coches permitidos en el servidor, separados por comas.                                         | `bmw_m3_e30`       |
| `CONFIG_TRACK`          | Configuración personalizada de la pista (si aplica).                                                    | `spa_config`       |
| `TRACK`                 | Pista en la que se correrá.                                                                             | `spa`              |
| `SUN_ANGLE`             | Ángulo del sol en la simulación, afectando la iluminación.                                              | `48`               |
| `PASSWORD`              | Contraseña para que los jugadores se unan al servidor (opcional).                                        | `1234`             |
| `ADMIN_PASSWORD`        | Contraseña para los administradores del servidor, necesaria para comandos especiales.                   | `admin123`         |
| `UDP_PORT`              | Puerto UDP utilizado para el servidor.                                                                  | `27001`            |
| `TCP_PORT`              | Puerto TCP utilizado para el servidor.                                                                  | `27001`            |
| `HTTP_PORT`             | Puerto HTTP utilizado para la interfaz web del servidor.                                                | `27002`            |
| `MAX_CLIENTS`           | Número máximo de jugadores permitidos en el servidor.                                                   | `18`               |
| `LOOP_MODE`             | Si está activado, el servidor repetirá las sesiones automáticamente.                                    | `1` (Activado)     |

### Sesiones de Carrera

Puedes configurar diferentes tipos de sesiones (Práctica, Clasificación, Carrera) en tu servidor. Cada sesión tiene su propia configuración:

```ini
[PRACTICE]
NAME=Practice Session
TIME=10
IS_OPEN=1

[QUALIFY]
NAME=Qualifying Session
TIME=10
IS_OPEN=1

[RACE]
NAME=Race Session
LAPS=5
WAIT_TIME=60
IS_OPEN=1
```

- **NAME**: Nombre de la sesión.
- **TIME**: Duración de la sesión en minutos.
- **LAPS**: Número de vueltas para la carrera.
- **WAIT_TIME**: Tiempo de espera antes de que comience la carrera.
- **IS_OPEN**: Determina si la sesión está abierta o cerrada.

### Pistas

La configuración de las pistas se realiza en la sección `[SERVER]` del archivo `server_cfg.ini`. Para cambiar la pista, actualiza la línea `TRACK` con el nombre de la pista deseada.

### Coches

Para añadir coches, edita la línea `CARS` en la sección `[SERVER]`. Puedes incluir varios coches separados por comas. Asegúrate de que los coches estén instalados en el servidor.

## Tablas de Pistas y Coches

Aquí tienes una lista completa de las pistas y coches disponibles en el modo Vanilla de Assetto Corsa.

### Lista Completa de Pistas (Vanilla)

| Nombre de la Pista        | Descripción                                                                                     |
|---------------------------|-------------------------------------------------------------------------------------------------|
| `imola`                   | Autodromo Internazionale Enzo e Dino Ferrari, una pista histórica en Italia.                    |
| `monza`                   | Autodromo Nazionale Monza, conocida por su velocidad y largas rectas.                           |
| `nurburgring`             | Nürburgring Nordschleife, una pista desafiante y larga en Alemania.                             |
| `silverstone`             | Silverstone Circuit, una pista histórica del Reino Unido.                                       |
| `spa`                     | Spa-Francorchamps, una de las pistas más icónicas del mundo situada en Bélgica.                 |
| `mugello`                 | Circuito del Mugello, una pista técnica ubicada en Italia.                                      |
| `barcelona`               | Circuit de Barcelona-Catalunya, conocido por su combinación de curvas de alta y baja velocidad.  |
| `brands_hatch`            | Brands Hatch, un circuito británico corto y técnico.                                            |
| `laguna_seca`             | WeatherTech Raceway Laguna Seca, famosa por su curva de sacacorchos.                            |
| `monza66`                 | Versión histórica del circuito de Monza de 1966.                                                |
| `vallelunga`              | Autodromo Vallelunga Piero Taruffi, un circuito técnico en Italia.                              |
| `zandvoort`               | Circuit Zandvoort, un circuito técnico en los Países Bajos con muchas elevaciones.              |

### Lista Completa de Coches (Vanilla)

| Nombre del Coche             | Descripción                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------|
| `abarth500`                  | Abarth 500 Esseesse, un compacto deportivo con gran manejo.                                       |
| `bmw_m3_e30`                 | BMW M3 E30, un coche clásico de carreras con tracción trasera.                                    |
| `bmw_m3_e92`                 | BMW M3 E92, una versión moderna y más potente del M3.                                             |
| `ferrari_458`                | Ferrari 458 Italia, un superdeportivo italiano conocido por su manejo ágil.                       |
| `lotus_evora`                | Lotus Evora GTE, un coche deportivo ligero diseñado para un manejo preciso.                       |
| `porsche_911_gt3`            | Porsche 911 GT3, un coche deportivo icónico con tracción trasera y gran potencia.                 |
| `audi_r8_lms`                | Audi R8 LMS, un coche de carreras de alto rendimiento con tracción total.                         |
| `pagani_zonda_r`             | Pagani Zonda R, un coche de pista ultra-exclusivo y rápido.                                       |
| `mclaren_mp412c`             | McLaren MP4-12C, un superdeportivo británico con un gran equilibrio de potencia y manejo.          |
| `mercedes_sls_amg`           | Mercedes-Benz SLS AMG, un coche deportivo alemán con un potente motor V8.                         |
| `lamborghini_huracan_gt3`    | Lamborghini Huracán GT3, un coche de carreras basado en el superdeportivo Huracán.                |
| `ferrari_f40`                | Ferrari F40, uno de los superdeportivos más icónicos de la década de 1980.                        |
| `alfa_romeo_giulietta_qv`    | Alfa Romeo Giulietta Quadrifoglio Verde, un coche deportivo compacto con tracción delantera.      |
| `toyota_gt86`                | Toyota GT86, un coche deportivo ligero con tracción trasera y gran manejo.                        |
| `mazda_mx5`                  | Mazda MX-5, un pequeño coche deportivo muy popular conocido por su agilidad y equilibrio.         |

##

 Cómo Subir Pistas y Coches Personalizados

### Subir Pistas

Para añadir una pista nueva a tu servidor de Assetto Corsa, sigue estos pasos:

1. **Descarga la Pista**: Encuentra y descarga la pista que deseas añadir desde un sitio de confianza, como RaceDepartment.
   
2. **Preparar la Pista**: Asegúrate de que la pista descargada esté en formato compatible (normalmente una carpeta con archivos necesarios).

3. **Sube la Pista al Servidor**:
   - Accede a [Panel.Homelabprojects.uk](https://Panel.Homelabprojects.uk).
   - Selecciona tu servidor de Assetto Corsa.
   - Navega a la sección `Archivos` y luego a la carpeta `/home/container/content/tracks/`.
   - Sube la carpeta completa de la pista que has descargado a esta ubicación.

4. **Configura la Pista en `server_cfg.ini`**:
   - Navega a la carpeta `/home/container/cfg/` y abre el archivo `server_cfg.ini`.
   - Encuentra la línea `TRACK=` y reemplázala con el nombre de la nueva pista (por ejemplo, `TRACK=monza`).

5. **Reinicia el Servidor**: Después de hacer los cambios, reinicia tu servidor para aplicar la nueva configuración.

### Subir Coches

Para añadir coches personalizados a tu servidor, sigue estos pasos:

1. **Descarga el Coche**: Encuentra y descarga el coche que deseas añadir desde un sitio de confianza.

2. **Preparar el Coche**: Asegúrate de que el coche descargado esté en formato compatible (normalmente una carpeta con archivos necesarios).

3. **Sube el Coche al Servidor**:
   - Accede a [Panel.Homelabprojects.uk](https://Panel.Homelabprojects.uk).
   - Selecciona tu servidor de Assetto Corsa.
   - Navega a la sección `Archivos` y luego a la carpeta `/home/container/content/cars/`.
   - Sube la carpeta completa del coche que has descargado a esta ubicación.

4. **Configura el Coche en `server_cfg.ini`**:
   - Ve a la carpeta `/home/container/cfg/` y abre `server_cfg.ini`.
   - Encuentra la línea `CARS=` y añade el nombre del coche descargado. Puedes listar varios coches separados por comas (por ejemplo, `CARS=ferrari_458,bmw_m3_e30`).

5. **Reinicia el Servidor**: Después de añadir nuevos coches, reinicia tu servidor para que los cambios surtan efecto.

## Consejos y Trucos Adicionales

- **Realiza Copias de Seguridad**: Siempre realiza copias de seguridad de tus archivos de configuración antes de hacer cualquier cambio.
- **Verifica Compatibilidad**: Asegúrate de que todas las pistas y coches personalizados sean compatibles con la versión de Assetto Corsa que estás utilizando en tu servidor.
- **Monitorea el Rendimiento**: Después de añadir nuevas pistas y coches, observa el rendimiento del servidor y ajusta las configuraciones si es necesario para evitar lag o problemas de conexión.
