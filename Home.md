# Tangram Robot — Documentación de Hardware, Control y Telemetría

Bienvenido a la documentación técnica del subsistema embebido, control robótico y comunicaciones del proyecto **Tangram Robot**.

## Arquitectura General del Sistema

El proyecto integra visión artificial en **MATLAB** desplegada sobre **Raspberry Pi**, control cinemático de un manipulador robótico y sincronización de coordenadas en la nube mediante **ThingSpeak**.

### Índice de Módulos Documentados

1. **[1. Despliegue Autónomo en Raspberry Pi (100% MATLAB)](Despliegue-Raspberry-MATLAB)** — Configuración de cámara web, captura embebida y compilación/despliegue autónomo desde MATLAB.
2. **[2. Control del Manipulador Robótico](Control-del-Robot)** — Arquitectura cliente-servidor, comunicación SSH/Socket y ejecución de rutinas *Pick & Place*.
3. **[3. Comunicación y Telemetría con ThingSpeak](Comunicacion-ThingSpeak)** — Estructura del canal IoT, envío de poses $(X, Y, \theta)$ y lectura remota desde PC.

## Estructura del Código Fuente Relacionado

* `matlab/` — Scripts de conexión con hardware (`raspi`), gestión de cámara (`abrirCamara.m`, `CamaraManager.m`), compilación (`compilar_tangram.m`), cliente del robot (`RobotRemoto.m`) y módulos de ThingSpeak (`RegistroThingSpeak.m`, `leer_thingspeak.m`).
* `raspberry/` — Demonios de control (`servidor_robot.py`, `comando_robot.py`), servicios `systemd` y scripts de red (`configurar_red_RED_Tangram.sh`).
* `fotos/` — Evidencias de calibración, pruebas de compilación (`reporte_prueba_compilado.txt`) y resultados de armado.