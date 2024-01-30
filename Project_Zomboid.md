## Tabla de Contenido
- [Acceso al server](#Acceso-al-server)
  - [Desde steam](#Desde-Steam)
  - [Desde el juego](#Desde-el-juego)
- [Configuración del Servidor](#configuración-del-servidor)
- [Administración del Servidor](#administración-del-servidor)
- [Gestión de Archivos del Servidor](#Gestión-de-Archivos-del-Servidor)
  - [Vía Web](#Vía-Web)
  - [Vía SFTP](#Vía-SFTP)
- [Seguridad y Backups](#seguridad-y-backups)
- [Reinstalar server -> Volver a instalación inicial](#reinstalar-server)
- **[Instalación de MODS](#MODS)**
  - [Cliente](#Cliente)
  - [Servidor](#Servidor)
- [Solución de Problemas](#solución-de-problemas)
- [FAQs](#faqs)

## Acceso al server
hay dos formas de acceder al servidor:

  ### Desde steam

**Debe tener el juego cerrado**

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/4e5b1c26-cbfa-47ca-9718-bdcb8cc62a01)

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/07e0119f-57d9-4c60-bb9e-4f27b5dac070)

**AÑADE LA IP DEL SERVIDOR**

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/39fea523-f034-4d2b-8bb1-904801a50ee5)

  ## Desde el juego
![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/a339f1fe-5a8c-4b94-ba50-e3b187a35cc5)

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/ffc49d1e-191b-4150-948d-b94ed77ac529)

Rellena el formulario que esta enmarcadoe n rojo con la informacion de tu servidor [info](#configuración-del-servidor)

**🪪 Si quieres acceder cómo administrador presta atención a :**
| Admin Username/Password | Esta informacion se encuentra en [Configuración del servidor](#configuración-del-servidor)
## Configuración del Servidor

¿Listo para configurar tu servidor? Dirígete a la **Startup**
![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/a1b535ca-1f5d-4e0e-b3f1-1689c1d7d464)
| Variable          | Descripción |
|-------------------|-------------|
| Server Name       | Es el nombre interno del servidor, usado para los archivos de guardado y configuración. |
| Admin Username/Password | Las credenciales para acceder al servidor como administrador. |
| Steamport         | Define el puerto UDP del servidor. |
| Max Players       | El número máximo de jugadores que pueden conectarse al servidor. |
| Steam Beta Branch | Permite seleccionar una rama beta de Steam para la instalación. |
| Steam Auto Update | Activa o desactiva la actualización automática del servidor. |


## Administración del Servidor

Una vez dentro del servidor con la cuenta de Administrador nos saldran nuevas opciones:
![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/993e81ce-9644-4dcd-afaa-26c698e6dda2)

 nos interesa la pestaña de "Admin"

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/9204ad1f-752c-4d2f-9288-78cb04248e08)

Le damos clic y empezamos a editar:

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/82068e0e-2216-4f23-a8ea-fcab28bc8e75)

| Opción del Panel de Administrador | Descripción |
|-----------------------------------|-------------|
| Ver base de datos                 | Permite al administrador acceder y gestionar la base de datos del servidor. |
| Recuento de paquetes              | Muestra estadísticas sobre los paquetes de datos transmitidos por el servidor. |
| Revisar tus estadísticas          | Proporciona una visión general de las métricas y estadísticas del servidor. |
| Opciones de mundo abierto         | Permite personalizar las opciones para el mundo del juego, como la generación de recursos. |
| Editar tus privilegios de administrador | Modifica los niveles de acceso y permisos para cuentas de administrador. |
| Control del clima                 | Ajusta y configura el clima y las condiciones meteorológicas dentro del juego. |
| Buscador de objetos               | Facilita la búsqueda y gestión de objetos dentro del servidor. |
| Mostrar estadísticas              | Exhibe diversas estadísticas y datos de rendimiento del servidor. |
| Ver opciones del servidor         | Accede a la configuración general del servidor para realizar ajustes. |
| Zona sin PVP                      | Configura áreas específicas del mapa donde no está permitido el combate entre jugadores. |
| Lista de facciones (0)            | Gestiona las facciones o grupos de jugadores dentro del servidor. |
| Lista de refugios (0)             | Supervisa y administra los refugios creados por los jugadores. |
| Añadir zona segura                | Designa áreas del mapa como zonas seguras donde los jugadores están protegidos. |
| Ver tickets                       | Revisa y gestiona los tickets o informes enviados por los jugadores. |
| Mini marcador                     | Personaliza el minimapa y las marcas de ubicación para los jugadores. |


## Gestión de Archivos del Servidor
Administrar los archivos de tu servidor es esencial para el mantenimiento y la personalización del juego. Existen dos métodos principales para editar los archivos de tu servidor:
- [Vía Web](#Vía-Web) (Mas comodo pero el limite de subida es de 250mb)
- [Vía SFTP](#Vía-SFTP) (Sin limite de subida)

### Vía Web
La interfaz web del Panel Homelab permite una gestión de archivos fácil y directa. Aquí puedes:

- Navegar a través de los archivos del servidor.
- Editar archivos de configuración o de juego directamente en el navegador.
- Subir nuevos archivos o descargar los existentes.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/46957c57-1194-41ac-a6ca-77ad4a549bdd)

### Vía SFTP
Para archivos más grandes o para una gestión más avanzada, SFTP es la solución ideal. Con un cliente SFTP, puedes:
- Conectarte al servidor de archivos sin un límite de tamaño de subida.
- Transferir archivos de manera segura entre tu dispositivo local y el servidor.
- Editar archivos en tu editor local favorito y luego subirlos al servidor.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/6a373173-0df0-41e3-b097-4991441e4499)

🔑 La **contraseña** de acceso es la misma que la que usas para iniciar sesion en la web
> :warning: **Advertencia**: Necesitas un programa para poder acceder por SFTP. Recomendamos usar **[WinSCP](https://winscp.net/eng/download.php)**, que es una opción segura y fácil de usar.


## Seguridad y Backups

Dirijete a la pestaña de backups en el panel:
![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/8e3dbde3-29ba-4e81-bea7-5d970a806758)
aquí podrás crear un Backup de tu servidor:
![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/6f87704b-342c-4ec9-9864-7e1be35f9e4b)

## Reinstalar servidor

La opción de reinstalar tu servidor es esencialmente como hacerle un reset y comenzar de nuevo con la configuración inicial. Esto puede ser útil en situaciones en las que necesitas restablecer por completo el estado de tu servidor a su configuración original. A continuación, se explicará en detalle qué implica esta opción y cómo afecta a tu servidor.

Ve a la pestaña "Setting":

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/4858c392-46d0-4b5b-8a3c-2493c8c2263f)

Confirmas:

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/3796ec84-2dc6-4dc6-b132-4053ed37e701)

> :warning: **Advertencia**: Asegúrate de realizar una copia de seguridad de tus archivos antes de proceder con la reinstalación del servidor para evitar la pérdida de datos.


## MODS
### Cliente 
  **Vamos a la Workshop**

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/1991041d-1ffb-4845-b903-ef0a3443ec93)
  
**Elige un Mod:** Navega por el Workshop para encontrar un mod que te interese. Puedes buscar mods específicos o explorar las categorías disponibles.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/a0ccdad5-9ebf-434a-b3b6-62ee2839f995)


   **Suscríbete al Mod:** Cuando encuentres un mod que te guste, ábrelo y haz clic en el botón "Suscribirse". Esto iniciará automáticamente la descarga e instalación del mod.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/9bc575a1-ecac-4971-9e6c-5c3f1e185fd2)

**Espera la Instalación:** Si Project Zomboid está abierto, ciérralo y vuélvelo a abrir para que el mod se instale correctamente. Steam descargará automáticamente el mod y lo instalará en la carpeta correcta.

**Activa el Mod en el Juego:** Una vez que inicies Project Zomboid, ve al menú "Mods" en la pantalla principal. Aquí deberías ver una lista de los mods que has instalado. Marca la casilla junto al mod que deseas activar.




### Servidor

Para instalar mods en tu servidor de Project Zomboid a través del Panel HomeLabProjects, sigue estos pasos:

1. **Accede a tus archivos**:
   - Ve a la [sección de archivos.](#Gestión-de-Archivos-del-Servidor)

2. **Navega a la carpeta .cache**:
   - Dentro de los archivos del servidor, localiza y accede a la carpeta `.cache`.

3. **Entra en la carpeta Server**:
   - Sigue navegando hasta que encuentres la carpeta `Server`.

4. **Edita el archivo Project.ini**:
   - Busca el archivo `"Nombre de tu server".ini` y ábrelo para editarlo.

5. **Modifica la línea Mods=**:
   - Obtén el ID del Workshop del mod que deseas instalar, además del Mod ID.
  
  **Vamos a la Workshop**

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/1991041d-1ffb-4845-b903-ef0a3443ec93)
  
  **Buscamos los mods**
    
![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/28cddcd1-d19d-4dbd-bd5f-2cdbf3f18946)

   **Vamos a la descripción del mod**

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/347aa9f7-c8a5-4fd0-8ef3-d0e68d7ce345)

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/bd112ceb-d4c1-4f87-b791-63f064dc0631)



   - En la línea que contiene ``Mods=``, agrega el **Mod ID**. Para instalar múltiples mods, sepáralos con punto y coma (`;`). Por ejemplo:
     ```
     Mods=modoptions;BetterSortCC;TheStar;...
     ```

6. **Encuentra la línea WorkshopItems=**:
   - Aquí es donde debes poner los ID de los artículos del Workshop(**Workshop ID:**). También deben estar separados por punto y coma (`;`). Ejemplo:
     ```
     WorkshopItems=125325235;123892716948;283578623785;634634;...
     ```

Recuerda guardar los cambios en el archivo `"Nombre de tu server".ini` y reiniciar tu servidor para que los mods se apliquen correctamente. 
> :warning: **Advertencia**: Es recomendable hacer una copia de seguridad de tus archivos antes de realizar cualquier cambio para evitar la pérdida de datos.


## Solución de Problemas

## FAQs

