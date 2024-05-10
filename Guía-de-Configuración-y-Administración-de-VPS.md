
<details open="open">
<summary>Índice</summary>

- [Distribuciones Disponibles](#distribuciones-disponibles)
- [Selección de Distribución](#selección-de-distribución)
- [Acceso por VNC](#acceso-por-vnc)
- [Enable UEFI](#enable-uefi)
- [Puertos Extra](#puertos-extra)
- [**Expansión de Disco**](#expansión-de-disco)
</details>

## Distribuciones Disponibles

| **Distribución**       | **Descripción**                        |
|------------------------|-----------------------------------------|
| **Alpine**             | Una distribución ligera y segura.      |
| **Arch**               | Enfocada en usuarios avanzados.        |
| **Debian 12**          | Estable y popular para servidores.     |
| **Debian 11**          | Versión anterior de Debian.           |
| **Debian 10**          | Versión aún más antigua.              |
| **Debian 12 Desktop**  | Debian con entorno de escritorio.      |
| **Ubuntu 22.04**       | LTS, estable y con soporte prolongado.|
| **Ubuntu 20.04**       | LTS, versión anterior.                |
| **Ubuntu 18.04**       | LTS, versión más antigua.             |
| **Ubuntu 22.04 Desktop**| Ubuntu con entorno de escritorio.    |
| **Fedora 39**          | Distribución con software más reciente.|
| **FreeBSD 15**         | Sistema operativo avanzado y seguro.  |
| **CentOS 15**          | Basado en Red Hat Enterprise Linux.   |
| **Windows 98**         | Versión de Windows para pruebas.      |
| **Kali**               | Para pruebas de seguridad y hacking.  |
| **Shell de Solución de Problemas**| Entorno para diagnosticar problemas. |

## Selección de Distribución

Puedes seleccionar la distribución en la pestaña de "Startup".

![Distribuciones Disponibles](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/c3ee98c4-385c-47cd-9264-254ba6938682)

## Acceso por VNC

VNC permite acceder a tu servidor con una interfaz gráfica de usuario. Se puede activar desde el panel de control. Es útil para acceder de forma remota y administrar el servidor visualmente.

- **Cómo activarlo**: Activa la opción 'Enable VNC' durante la configuración del servidor para acceder al entorno gráfico.

![Activar VNC](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/4942d7bb-377e-4555-8ea4-669ba34b5a9b)

# Acceso a la Máquina Virtual a través de VNC

Para conectarte a la máquina virtual utilizando VNC, sigue estos pasos:

1. **Inicia la Máquina Virtual:** Asegúrate de que la máquina virtual esté en funcionamiento y que su puerto VNC esté abierto para conexiones remotas.

    ![Máquina Virtual Ejecutándose](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/a2aa2dca-2458-48cc-b5c2-19ae6a73f28d)

2. **Abre VNC Viewer:** Usa tu cliente VNC preferido (por ejemplo, VNC Viewer) e introduce la dirección IP y el número de puerto de la máquina virtual. En este ejemplo, la dirección IP es `89.44.21.21` y el puerto es `27000`. Por lo tanto, la dirección a introducir sería:

    ```
    89.44.21.21:27000
    ```

    ![Configuración de VNC Viewer](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/9a15b6cd-6dbf-4e6e-843d-b5bc054dc6ee)

3. **Advertencia de Seguridad:** Es posible que recibas una advertencia de que la conexión no está cifrada. Continúa si confías en la red.

    ![Advertencia de Seguridad](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/e5d6d02c-5f0e-4829-bd77-b24ed924ec43)

4. **Accede a la Máquina Virtual:** Una vez conectado, deberías tener acceso al entorno de escritorio de la máquina virtual, lo que te permitirá interactuar con ella según lo necesites.

    ![Escritorio de la Máquina Virtual](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/7091c518-770f-43fe-b13d-607e7134a115)



## Enable UEFI

UEFI proporciona características avanzadas de firmware que mejoran el rendimiento y la seguridad del sistema.

- **Cómo usarlo**: Durante la configuración del servidor, habilita 'Enable UEFI' si tu sistema requiere esta opción.

![Activar UEFI](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/50c27e1d-daf1-405f-93ba-c0d3d7d2d4ad)

## Puertos Extra

Puedes asignar puertos adicionales para acceder a servicios específicos en tu servidor.

- **Cómo usarlos**: Introduce los números de puerto adicionales que deseas habilitar separados por espacios durante la configuración del servidor.

## Expansión de Disco

Las máquinas VPS se generan con un disco pequeño. Para expandirlo, sigue estos pasos:

### Acceso a Troubleshooting Shell

Durante el proceso de arranque, accede a la Troubleshooting Shell para diagnosticar problemas.
![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/370377d4-61af-4942-8111-53e87d9a53e3)


### Redimensionamiento del Disco

Ejecuta el siguiente comando para expandir tu disco usando `qemu-img`:

```bash
qemu-img resize diskname.qcow2 +50G
```

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/274c9917-6e40-4eb5-a55b-a1ffb66c180c)

**Arranque:** Una vez que el disco ha sido redimensionado, procede a arrancar el sistema. Este paso típicamente implica salir de la consola de solución de problemas y continuar el proceso de arranque o reiniciar la máquina.
 
**Expansión de la Partición y del Sistema de Archivos:** Después de que el sistema ha arrancado, sigue estos pasos para expandir las particiones y el sistema de archivos:
    
    -   Utiliza `growpart` para extender la partición. Aquí expandes la primera partición en el disco `/dev/sda`:
    
        `growpart /dev/sda 1` 
        
    -   Redimensiona el sistema de archivos usando `resize2fs` para la partición extendida `/dev/sda1`:

        `resize2fs /dev/sda1`

Asegúrate de reemplazar `diskname` con el nombre real de tu disco y ajustar `+50G` al tamaño que necesites.
Para ver el nombre de los discos puedes ir a la pestaña "Files" y ver los nombres.

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/68413a83-7c21-4c0f-b140-71d6e7304023)


### Arranque

Una vez que el disco haya sido redimensionado, inicia el sistema para que los cambios surtan efecto.

### Expansión de Partición y Sistema de Archivos

![image](https://github.com/Danilop95/Wiki-HomeLabProjects/assets/59531081/e659f93b-d38f-4c09-867e-746e081311d0)

Después de arrancar, sigue estos pasos para expandir las particiones y el sistema de archivos:

Usa `growpart` para extender la partición:
   
    `growpart /dev/sda 1` 
    
    Asegúrate de especificar el disco y la partición correcta (`/dev/sda 1` es solo un ejemplo).
    
Redimensiona el sistema de archivos con `resize2fs`:
    
    `resize2fs /dev/sda1` 
    
    Nuevamente, reemplaza `/dev/sda1` con la partición correcta.