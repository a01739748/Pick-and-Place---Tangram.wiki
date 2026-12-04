### Página: `UFactory-Lite 6`

```markdown
# Control del Robot UFactory Lite 6

El control del manipulador se realiza mediante una arquitectura cliente-servidor donde MATLAB calcula las poses cartesianas $(X, Y, Z, \text{Roll}, \text{Pitch}, \text{Yaw})$ y la Raspberry Pi ejecuta las trayectorias sobre el brazo robótico.

## Parámetros de Operación (`configTangram.m`)

* **Dirección IP del robot:** `192.168.1.157` (conectado por Ethernet a la Raspberry Pi).
* **Protocolo de enlace:** SSH (`192.168.50.1`) con respaldo REST HTTP en `http://192.168.50.1:8081`.
* **Pose de captura (`POSE_FOTO`):** `[150, 0, 200, 180, 0, 0]` mm / grados (fuera del campo de visión de la cámara).
* **Alturas de trabajo:** `Z_AGARRE = 86 mm`, `Z_PLACE = 90 mm`, `Z_SEGURA = 200 mm`.
* **Velocidades:** Traslado horizontal `80 mm/s`, descenso/ascenso vertical `20 mm/s`.
* **Límites de seguridad en espacio de trabajo:** $X \in [100, 400]\text{ mm}$, $Y \in [-300, 300]\text{ mm}$.

## Archivos de Control

| Archivo | Ubicación | Función |
| :--- | :--- | :--- |
| `RobotRemoto.m` | `matlab/` | Clase cliente que gestiona la sesión remota, valida límites y envía comandos `pickAndPlace` y `mover`. |
| `probar_robot_ssh.m` | `matlab/` | Prueba unitaria de conectividad SSH y tiempos de respuesta. |
| `servidor_robot.py` | `raspberry/` | Servicio residente que recibe instrucciones y controla el SDK del UFactory Lite 6. |
| `comando_robot.py` | `raspberry/` | Intérprete de comandos individuales de posición y accionamiento de pinza. |
| `servidor-robot-tangram.service` | `raspberry/` | Unidad `systemd` para el arranque automático del controlador en la Raspberry Pi. |

## Secuencia de Manipulación

Al ejecutar `armar_tangram.m` con `cfg.MODO_SIMULACION = false`:
1. Se inicializa el robot (`robot.inicializar()`) y se traslada a `POSE_FOTO` con la pinza abierta.
2. Por cada pieza válida en la cola de planificación, `revisarLimites()` verifica que las coordenadas de agarre y depósito estén dentro del área permitida.
3. `robot.pickAndPlace()` desplaza el efector sobre el centroide de la pieza, desciende a `Z_AGARRE` (`86 mm`), cierra la pinza, aplica la rotación `dYaw` y deposita la pieza en `Z_PLACE` (`90 mm`).
4. En caso de interrupción (`Ctrl+C` o excepción), el manejador `onCleanup` ejecuta `robot.stop()`.