# 3. Comunicación y Compartición de Coordenadas vía ThingSpeak

Para permitir la interoperabilidad y el monitoreo en tiempo real entre la Raspberry Pi y la PC, se implementó un canal IoT en **ThingSpeak** encargado de publicar y sincronizar las coordenadas espaciales de cada pieza detectada.

## Archivos Involucrados

* `matlab/RegistroThingSpeak.m`: Empaqueta los datos geométricos de cada pieza detectada y los publica en la nube mediante `thingSpeakWrite`.
* `matlab/leer_thingspeak.m`: Consulta los últimos registros del canal mediante `thingSpeakRead` para sincronizar el estado del tablero en la PC.
* `matlab/credencialesThingSpeak.m`: Almacena el identificador del canal (`Channel ID`) y las llaves de acceso (`Write API Key` / `Read API Key`). *(Nota: las llaves privadas se omiten del repositorio por seguridad).*

## Mapa de Campos del Canal ThingSpeak

* **Channel ID:** `[TU_CHANNEL_ID]`
* **Frecuencia de actualización:** `[Ej. Cada 15 segundos / por evento de detección]`

| Campo (Field) | Nombre de Variable | Tipo / Unidad | Descripción |
| :--- | :--- | :--- | :--- |
| **Field 1** | `Pieza_ID` | Entero (`1–7`) | Identificador de la pieza (Triángulo grande, mediano, chico, cuadrado, romboide). |
| **Field 2** | `Coord_X` | Flotante (`mm`) | Coordenada X del centroide respecto al origen calibrado del tablero. |
| **Field 3** | `Coord_Y` | Flotante (`mm`) | Coordenada Y del centroide respecto al origen calibrado del tablero. |
| **Field 4** | `Orientacion` | Flotante (`grados`) | Ángulo de rotación de la pieza detectada respecto al eje horizontal. |
| **Field 5** | `Estado_Sync` | Entero (`0 / 1`) | Bandera de control (`1` = nueva coordenada lista para procesar, `0` = ejecutada). |

## Diagrama de Flujo de Datos

```text
[Raspberry Pi + Cámara Web]
       │
       ▼ (Detección autónoma MATLAB)
[RegistroThingSpeak.m] ──(HTTPS / REST API)──▶ [Nube ThingSpeak (Fields 1-5)]
                                                        │
                                                        ▼ (thingSpeakRead)
                                               [PC MATLAB (leer_thingspeak.m)]