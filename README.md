# Scripts de Administración de Sistemas (Linux / Windows)

Colección de scripts orientados a la automatización y administración de servicios de red y sistema, organizando flujos de instalación, configuración, validación y monitoreo.

## Estructura del repositorio

```text
Scripts_Admin_Sistemas_L-W-main/
└── Downloads/
    ├── DHCP/
    │   ├── instalacion.sh
    │   ├── configuracion.sh
    │   ├── validaciones.sh
    │   ├── monitoreo.sh
    │   └── orquestacion.sh
    ├── DNS/
    │   ├── interfaz.sh
    │   ├── confip.sh
    │   ├── internet.sh
    │   ├── inputs.sh
    │   ├── bind.sh
    │   ├── configbind.sh
    │   ├── validar.sh
    │   ├── reinicio.sh
    │   └── test.sh
    ├── funciones_ssh.sh
    ├── funciones_utils.sh
    ├── dhcp_setup2.sh
    ├── dns-scripts.sh
    ├── http.sh
    ├── setup_ftp.sh
    ├── setup_ftp.ps1
    ├── orquestador_linux.sh
    └── main.sh
```

## Módulos y funcionalidades

* **DHCP (`Downloads/DHCP/` y `dhcp_setup2.sh`):** Scripts divididos por responsabilidad para instalación, configuración, validaciones, monitoreo y orquestación del servicio.
* **DNS / BIND (`Downloads/DNS/` y `dns-scripts.sh`):** Automatización paso a paso que cubre configuración de interfaz e IP, verificación de conectividad, entrada de datos, instalación/configuración de BIND, validación, reinicio y pruebas.
* **Servicios adicionales (`http.sh`, `setup_ftp.sh`, `setup_ftp.ps1`):** Scripts para despliegue y configuración de servicios HTTP y FTP (incluyendo un script en PowerShell para entornos Windows).
* **Utilidades y orquestación (`main.sh`, `orquestador_linux.sh`, `funciones_ssh.sh`, `funciones_utils.sh`):** Puntos de entrada principales, flujos de orquestación en Linux y librerías auxiliares para utilidades y conexiones SSH.

## Requisitos previos

* Sistema operativo Linux compatible con Bash (para los scripts `.sh`) y/o Windows con PowerShell (para `setup_ftp.ps1`).
* Permisos de administración (`sudo` / `root` o privilegios elevados según el servicio a configurar).
* Acceso a red o repositorios locales para la instalación de paquetes correspondientes (como servidor DHCP, BIND, servidor HTTP o FTP).

## Uso

1. Clona o descarga el repositorio en tu equipo:
   ```bash
   git clone https://github.com/JorgeAguirre203/Scripts_Admin_Sistemas_L-W/tree/main
   cd Scripts_Admin_Sistemas_L-W-main/Downloads
   ```
2. Otorga permisos de ejecución a los scripts que vayas a utilizar:
   ```bash
   chmod +x *.sh DHCP/*.sh DNS/*.sh
   ```
3. Ejecuta el script principal o el módulo correspondiente según tu objetivo:
   ```bash
   sudo ./main.sh
   # o bien un orquestador específico, por ejemplo:
   sudo ./orquestador_linux.sh
   ```

> **Nota:** Revisa los parámetros y variables de cada script antes de ejecutarlos en entornos de producción o de prueba.

## Estado del proyecto

* Algunos scripts (como `setup_ftp.ps1`) se encuentran en fase inicial o pendientes de desarrollo.
* Se recomienda documentar variables de entorno, argumentos y casos de prueba a medida que evolucione el repositorio.

## Contribuciones

Las sugerencias, mejoras o correcciones son bienvenidas mediante *issues* o *pull requests*.
