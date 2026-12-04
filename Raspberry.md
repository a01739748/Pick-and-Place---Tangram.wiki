# 1. Despliegue Autónomo en Raspberry Pi (100% MATLAB)

Este módulo cubre la adquisición de imágenes mediante cámara web USB conectada a la Raspberry Pi y la ejecución autónoma del algoritmo compilado directamente desde MATLAB sin requerir una sesión activa en la PC.

## Requisitos de Software y Hardware

* **Hardware:** Raspberry Pi [Modelo, ej. 4B], cámara web USB [Modelo/Resolución] conectada al puerto USB, fuente de alimentación dedicada y enlace Ethernet/Wi-Fi.
* **Toolboxes de MATLAB (PC de desarrollo):**
  * *MATLAB Support Package for Raspberry Pi Hardware*
  * *MATLAB Coder* / *Computer Vision Toolbox* / *Image Processing Toolbox*

## Archivos Involucrados

| Archivo | Función |
| :--- | :--- |
| `matlab/abrirCamara.m` | Inicializa el objeto de conexión `raspi` y configura la interfaz `webcam` con la resolución calibrada. |
| `matlab/CamaraManager.m` | Gestiona el ciclo de captura, reconexión y entrega de fotogramas limpios al pipeline de visión. |
| `matlab/tomarFotoRaspberry.m` | Rutina dedicada a la captura directa desde el sensor conectado a la Raspberry Pi. |
| `matlab/compilar_tangram.m` | Script maestro de generación de código (`codegen` / `deploy`) que compila la función principal en un ejecutable nativo Linux ARM dentro de la Raspberry Pi. |
| `fotos/reporte_prueba_compilado.txt` | Bitácora de verificación del binario compilado corriendo de forma autónoma. |

## Procedimiento de Despliegue (Deploy desde MATLAB)

1. **Configuración de Red:** Ejecutar `raspberry/configurar_red_RED_Tangram.sh` para asegurar una IP fija entre la estación de trabajo y la Raspberry Pi.
2. **Validación de Hardware:** Desde la consola de MATLAB, verificar el enlace con la placa y la cámara:
   ```matlab
   r = raspi('[IP_RASPBERRY]', 'pi', '[CONTRASEÑA]');
   cam = webcam(r, 1);