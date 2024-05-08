# Documentación para Servidores de Satisfactory

## Configuración del Servidor

| Opción                                   | Descripción                                                                                                            | Valores Permitidos                     |
|------------------------------------------|------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| **Server Query Port (Required)**         | Puerto que los clientes utilizarán para conectarse al lobby (no al mundo del juego).                                  | Rango: 1024 a 65536                    |
| **Beacon Port (Required)**               | Puerto para que los clientes se comuniquen con el servidor sin una conexión de juego normal.                          | Rango: 1024 a 65536                    |
| **Actualizaciones Automáticas**          | Verifica rápidamente si hay actualizaciones del servidor al iniciarse y las aplica si es necesario.                    | `1` para habilitar, `0` para deshabilitar |
| **Validar Archivos del Servidor (Reparación)** | Valida todos los archivos del servidor cuando las actualizaciones automáticas están habilitadas.                  | `true` para habilitar, dejar vacío o `false` para deshabilitar |
| **Intervalo de Guardado Automático**     | Frecuencia con la que el servidor genera un nuevo guardado automático.                                                   | Mínimo: 1                                |
| **Número de Guardados Automáticos Rotativos** | Número de guardados automáticos de sesión que el servidor mantendrá antes de eliminar el más antiguo.                | Mínimo: 0                                |
| **Subir Informes de Errores**            | Determina si el servidor debe subir informes de errores para ayudar a identificar problemas para futuros parches.    | `true` o `false`                        |
| **Desactivar Eventos Estacionales**      | Desactiva los eventos estacionales activos.                                                                             | `true` o `false`                        |
| **[Experimental] Max Players**           | Cantidad máxima de jugadores permitidos en el servidor.                                                                 | Mínimo: 1                                |
| **[Avanzado] Tiempo de Espera de Conexión Inicial del Cliente** | Tiempo en segundos para esperar que se establezca una nueva conexión de cliente.                                         | Mínimo: 1                                |
| **[Avanzado] Tiempo de Espera de Conexión Establecida del Cliente** | Tiempo en segundos para esperar antes de considerar que una conexión de cliente establecida ha agotado el tiempo.    | Mínimo: 1                                |
| **[Avanzado] Calidad de Red**           | Configuración de red para el servidor de juego.                                                                         | `0` (Baja), `1` (Media), `2` (Alta), `3` (Ultra) |
| **[Avanzado] Nombre de la Rama**        | Rama beta para instalar o cambiar. Requiere reinstalación para cambiar.                                                 | `public`, `experimental`, o dejar vacío   |
| **[Avanzado] ID de la Aplicación del Servidor Dedicado de Satisfactory** | ID de la aplicación de Steam utilizada para la instalación y actualizaciones.                                           | Mínimo: 1                                |

## Configuraciones Adicionales

- **Actualizaciones Automáticas:** Configura esta opción en `1` para habilitar las actualizaciones automáticas al iniciar el servidor.

- **Validar Archivos del Servidor:** Puedes habilitar esta opción ingresando `true` en `{{VALIDATE}}`. Ten en cuenta que aumentará el tiempo de inicio del servidor.

- **Subir Informes de Errores:** Establece esta opción en `true` para ayudar a los desarrolladores a identificar problemas.

## Consejos Adicionales

- **Actualizaciones:** Mantén el servidor actualizado para aprovechar las últimas mejoras y correcciones de seguridad.
- **Seguridad:** Implementa medidas de seguridad sólidas para proteger el servidor contra accesos no autorizados.

