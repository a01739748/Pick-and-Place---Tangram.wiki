# Despliegue Autónomo en Raspberry Pi

Configuración de la Raspberry Pi 5 para la adquisición de imagen mediante cámara web USB y ejecución autónoma del código generado desde MATLAB.

## Hardware y Red

* **Placa:** Raspberry Pi 5 (`rpi5-A01413199.local` / `192.168.50.1`, usuario `a01413199`).
* **Interfaz de cámara:** Cámara web USB conectada directamente a la Raspberry Pi.
* **Toolboxes requeridos en MATLAB:** *MATLAB Support Package for Raspberry Pi Hardware*, *MATLAB Coder*, *Image Processing Toolbox* y *Computer Vision Toolbox*.

## Archivos Principales

| Archivo | Descripción |
| :--- | :--- |
| `matlab/abrirCamara.m` | Inicializa el enlace con el hardware y configura la captura de video. |
| `matlab/CamaraManager.m` | Administra la lectura de fotogramas y descarta cuadros antiguos del búfer. |
| `matlab/tomarFotoRaspberry.m` | Obtiene la captura de la escena desde el nodo remoto. |
| `matlab/compilar_tangram.m` | Configura y ejecuta el despliegue (`deploy` / `codegen`) hacia la arquitectura ARM de la Raspberry Pi. |
| `raspberry/configurar_red_RED_Tangram.sh` | Configura la interfaz de red estática entre la estación de trabajo y la placa. |

## Proceso de Despliegue

1. **Configuración de enlace:** Verificar conectividad en la subred `RED_Tangram` (`192.168.50.1`) y validar la acceso mediante llave SSH (`%USERPROFILE%\.ssh\tangram_pi`).
2. **Conexión desde MATLAB:**
   ```matlab
   r = raspi('192.168.50.1', 'a01413199', '<password>');
   cam = webcam(r, 1);