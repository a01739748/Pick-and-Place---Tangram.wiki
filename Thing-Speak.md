# Comunicación y Telemetría con ThingSpeak

El registro de poses y estados de ejecución se realiza mediante la clase `RegistroThingSpeak.m`, utilizando la API REST de ThingSpeak (`https://api.thingspeak.com/update`) en paralelo al ciclo de control del robot.

## Funcionamiento de la Cola Asíncrona

Debido a que las cuentas gratuitas de ThingSpeak limitan la escritura a **1 registro cada 15 segundos**, `RegistroThingSpeak` implementa una cola FIFO gobernada por un objeto `timer` de MATLAB con periodo de verificación de `1 s` e intervalo mínimo de envío de `16 s`:

* `armar_tangram.m` encola dos eventos por cada pieza procesada mediante `reg.encolar()`: uno para la pose de **agarre** y otro para la pose de **colocación**.
* El temporizador despacha las peticiones HTTP POST (`webwrite`) en segundo plano mientras el robot ejecuta sus trayectorias, evitando bloqueos en el lazo de control.
* Al finalizar el armado, `reg.vaciar()` espera hasta `300 s` (`cfg.THINGSPEAK.ESPERA_FINAL_MAX_S`) para terminar de transmitir los registros pendientes.

## Archivos Involucrados

* `matlab/RegistroThingSpeak.m`: Clase encargada de gestionar la cola, reintentos (máximo 5 por paquete) y peticiones HTTP POST.
* `matlab/credencialesThingSpeak.m`: Define el identificador del canal (`ts.canal`) y la llave de escritura (`ts.writeKey`).
* `matlab/leer_thingspeak.m`: Consulta los registros almacenados en el canal desde la estación de trabajo.
* `matlab/configTangram.m`: Habilita el módulo mediante `cfg.THINGSPEAK.USAR = true`.

## Estructura del Canal

Cada envío transmite 8 campos numéricos y un campo de estado textual:

| Campo | Variable | Unidad / Formato | Descripción |
| :--- | :--- | :--- | :--- |
| **Field 1** | `X` | `mm` | Coordenada X en el marco del robot |
| **Field 2** | `Y` | `mm` | Coordenada Y en el marco del robot |
| **Field 3** | `Z` | `mm` | Altura Z (`86` en agarre, `90` en colocación) |
| **Field 4** | `Roll` | `grados` | Orientación Roll del efector (`180°`) |
| **Field 5** | `Pitch` | `grados` | Orientación Pitch del efector (`0°`) |
| **Field 6** | `Yaw` | `grados` | Ángulo Yaw de agarre o colocación |
| **Field 7** | `idPieza` | Entero (`1–5`) | `1`: Triángulo grande, `2`: Mediano, `3`: Chico, `4`: Cuadrado, `5`: Rombo |
| **Field 8** | `etapa` | Entero (`1–2`) | `1`: Agarre (*pick*), `2`: Soltar (*place*) |
| **Status** | `status` | Cadena de texto | Identificador de operación (ej. `"cuadrado - agarre"`) |

## Flujo de Datos

```text
armar_tangram.m
   │
   ├─► registrarPlan() ──► RegistroThingSpeak.encolar()
   │                             │
   │                    [Timer cada 16 s]
   │                             ▼
   │               POST [api.thingspeak.com/update](https://api.thingspeak.com/update) (Fields 1–8 + status)
   │                             │
   │                             ▼
   └─► reg.vaciar() ◄── Canal ThingSpeak ──► leer_thingspeak.m (PC)