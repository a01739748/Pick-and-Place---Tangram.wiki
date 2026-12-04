# Equipo - Miembros
Christopher Franz Garcia Rodriguez - A01413199
Paola Garcia Llaguno Nava - A01739748
Levi Azrael Pasaflores Retana - A01425971
# Tangram Robot — Documentación Técnica

Documentación de la arquitectura de hardware, despliegue embebido en Raspberry Pi, control del manipulador UFactory Lite 6 y telemetría en ThingSpeak para el armado automatizado de Tangram.

## Arquitectura del Sistema

El sistema opera en tres capas conectadas sobre la subred `RED_Tangram` (`192.168.50.0/24`):

1. **Adquisición y Visión (`matlab/`):** Captura de escena mediante cámara web USB, detección de contornos/vértices y emparejamiento geométrico con las casillas del tablero (`armar_tangram.m`, `probar_deteccion.m`).
2. **Nodo Embebido y Actuación (`raspberry/`):** Ejecución en Raspberry Pi 5 (`192.168.50.1`) y control cinemático por Ethernet del robot UFactory Lite 6 (`192.168.1.157`).
3. **Telemetría (`RegistroThingSpeak.m`):** Publicación asíncrona de coordenadas y etapas de movimiento en la nube de ThingSpeak.

## Módulos Documentados

* [Raspberry](Raspberry) — Configuración de cámara, red y despliegue autónomo desde MATLAB.
* [UFactory-Lite 6](UFactory-Lite-6) — Comunicación SSH/HTTP, parámetros de movimiento y secuencia *Pick & Place*.
* [Thing Speak](Thing-Speak) — Estructura del canal IoT y envío de poses cartesianas.

## Organización del Repositorio

* `matlab/`: Scripts de calibración (`calibrar_con_tablero.m`), detección (`detectarPiezas.m`), planificación (`planificarTangram.m`), control remoto (`RobotRemoto.m`), compilación (`compilar_tangram.m`) y envío a ThingSpeak (`RegistroThingSpeak.m`).
* `raspberry/`: Servidores en Python (`servidor_robot.py`, `servidor_camara.py`, `comando_robot.py`), unidades `systemd` y scripts de configuración de red.
* `fotos/`: Registros de calibración, diagnósticos de detección y resultados de armado.