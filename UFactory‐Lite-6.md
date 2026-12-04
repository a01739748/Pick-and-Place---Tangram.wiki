### Página 3: `Control-del-Robot` (Criterio 2 — 20 pts)
*(Haz clic en "New Page" y ponle de título `Control-del-Robot`).*

```markdown
# 2. Control del Manipulador Robótico

El sistema de actuación traduce las poses cartesianas calculadas por visión artificial $(X, Y, \theta)$ en movimientos físicos de recogida (*pick*), rotación y colocación (*place*) de cada pieza sobre el tablero.

## Arquitectura de Control

Se emplea una arquitectura modular desacoplada donde la capa de alto nivel envía objetivos cartesianos y el controlador de bajo nivel en Python ejecuta la cinemática y el accionamiento del efector final (ventosa/gripper):

* **Controlador de Bajo Nivel (Raspberry Pi - Python):**
  * `raspberry/servidor_robot.py`: Servidor permanente que escucha comandos de movimiento y gestiona la seguridad y límites de trabajo del robot.
  * `raspberry/comando_robot.py`: Módulo ejecutable que recibe coordenadas específicas `(x, y, angulo)` y ejecuta la secuencia de aproximación, sujeción, traslado y liberación.
  * `raspberry/prueba_movimiento.py`: Script de calibración de ejes, punto *Home* y verificación de repetibilidad mecánica.
  * `raspberry/servidor-robot-tangram.service`: Servicio `systemd` que arranca el controlador automáticamente al encender la Raspberry Pi.
* **Interfaz de Comando Remoto (PC - MATLAB):**
  * `matlab/RobotRemoto.m`: Clase orientada a objetos en MATLAB que gestiona la sesión remota y despacha las trayectorias planificadas hacia el robot.
  * `matlab/probar_robot_ssh.m`: Script de diagnóstico para validar latencia y respuesta de comandos vía SSH.

## Flujo de Ejecución de una Maniobra

1. El servicio `servidor-robot-tangram.service` permanece activo en segundo plano esperando instrucciones.
2. Al recibir una terna `(X_mm, Y_mm, Theta_deg)`:
   * El robot se desplaza a una altura segura $Z_{seguro}$ sobre el centroide de la pieza origen.
   * Desciende a $Z_{pick}$, activa el efector final y eleva la pieza.
   * Rota el eje de orientación según $\Delta\theta$ para alinear la pieza con la plantilla objetivo.
   * Se traslada a la coordenada destino $(X_{dest}, Y_{dest})$, desciende a $Z_{place}$ y libera la pieza.