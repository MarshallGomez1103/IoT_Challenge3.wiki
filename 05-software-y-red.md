# 05 ◈ Software y Red (MQTT)

> [!IMPORTANT]
> La arquitectura y las características descritas son propuestas pendientes de comprobación mediante implementación y evidencia reproducible.


Firmware embebido del ESP32, integración MQTT, servicios del gateway Raspberry Pi, persistencia SQLite y telemetría hacia Ubidots en el WMS.

![Módulo Wiki 05/11](https://img.shields.io/badge/Módulo%20Wiki-05%2F11-0ea5e9?style=for-the-badge)

![Dominio: Software & Redes](https://img.shields.io/badge/Dominio-Software%20%26%20Redes-6366f1?style=for-the-badge)


# Diseño e Implementación de Software y Telecomunicaciones

**Firmware Embebido, Integración MQTT y Servicios Gateway.** El ESP32 deja de ser un servidor aislado para convertirse también en cliente MQTT (Publish/Subscribe), mientras la Raspberry Pi concentra la telemetría, la persistencia y el puente hacia la nube.

***

## ◈ Diagramas UML del Sistema

UML de casos de uso: pendiente de incorporar

Casos de uso: interacción de la Autoridad con el Dashboard Web y la Alarma Física.

UML de estados de alarmas: pendiente de incorporar

Máquina de estados de las alarmas: Normal → Preventiva → Crítica → Silenciada.

UML de secuencia MQTT: pendiente de incorporar

Secuencia de telemetría: ESP32 → (WLAN/MQTT) → Mosquitto (RPi) → SQLite → Ubidots.

***

## ⬡ Firmware del Nodo de Borde (ESP32)

**Herramientas:** Core ESP32, `PubSubClient` (MQTT), `WiFi`, `DHT`, `Wire`.

### El Superloop Concurrente

El firmware usa `millis()` en lugar de `delay()` para que la recolección de sensores, el servidor WLAN local y el envío MQTT convivan sin bloqueos.

```cpp
void loop() {
  unsigned long ahora = millis();

  // 1. Adquisición periódica de sensores (no bloqueante)
  if (ahora - tUltimaLectura >= INTERVALO_LECTURA) {
    tUltimaLectura = ahora;
    leerSensores();          // DHT, BMP180, LDR + distancia por ISR
    calcularFusion();        // Índice de Riesgo 80/20
    actualizarAlarmas();     // Máquina de estados de alarmas
  }

  // 2. Atención del servidor web local (redundancia in-situ)
  servidorWeb.handleClient();

  // 3. Telemetría MQTT (publish/subscribe)
  if (ahora - tUltimoEnvio >= INTERVALO_MQTT) {
    tUltimoEnvio = ahora;
    publicarTelemetria();    // wms/sabana/nodo1/telemetria
  }
  mqtt.loop();               // procesa mensajes entrantes (ACK remoto)
}
```

### Módulos Internos

> **Adquisición**
>
> Captura del pulso ECHO por ISR (`CHANGE` + `micros()`) y lectura de DHT, BMP180 y LDR.

> **Fusión**
>
> Cálculo del Índice de Riesgo 80/20 a partir de nivel y variables ambientales.

> **Servidor Web Local**
>
> Tablero WLAN servido por el ESP32 para redundancia in situ sin depender de la nube.

> **Módulo de Telemetría (MQTT)**
>
> Nuevo cliente MQTT que publica telemetría y se suscribe a órdenes remotas.

### Manejo de Errores (Tolerancia a Fallos)

> [!WARNING]
>
> Si un sensor climático devuelve `NaN`, el sistema **no se detiene**: el nivel de agua sigue reportándose y el nodo transiciona a `ESTADO_FALLA`, señalando datos ambientales no confiables sin perder la medición crítica de nivel.

***

## ▸ Arquitectura de Red y Telemetría

### Gateway Local (Raspberry Pi)

La Raspberry Pi ejecuta **Mosquitto** como broker MQTT local y un script (Python / Node) que **suscribe** la telemetría, la guarda en **SQLite** para persistencia y luego hace de **bridge** reenviando los datos hacia **Ubidots**. Así, aun sin Internet, los datos quedan almacenados localmente y se sincronizan al recuperar la conexión.

### Diccionario de Tópicos MQTT

Los tópicos de control difieren entre las secciones de la propuesta; el contrato definitivo de ACK está pendiente de definición y verificación.

| Tópico | Dirección | Propósito |
| - | - | - |
| `wms/sabana/nodo1/telemetria` | ESP32 **publica** | Payload JSON con todas las variables medidas |
| `wms/sabana/nodo1/alarmas/estado` | ESP32 **publica** | Cambio de estado crítico de la alarma |
| `wms/sabana/nodo1/alarmas/ack` | ESP32 **suscribe** | Recibe la orden de silencio remoto (ACK) |

### Ejemplo ilustrativo de estructura del payload (JSON)

Los valores no representan mediciones verificadas.

```json
{
  "nodo": "nodo1",
  "nivel": 72.4,
  "riesgo": 0.68,
  "luz": 845,
  "temp": 24.3,
  "humedad": 58.1,
  "presion": 1012.5,
  "estado": "PREVENTIVA",
  "ts": 1730563200
}
```

> [!NOTE]
>
> El payload se mantiene liviano (JSON plano) para minimizar el ancho de banda y la carga de parseo en el gateway.

***

## ◈ Dashboards y Control Bidireccional

El sistema expone dos tableros que conviven:

> **Dashboard Local (WLAN)**
>
> Servido por el ESP32 sobre la red local para visualización in situ, independiente de la nube.

> **Dashboard Global (Ubidots)**
>
> Panel en la nube que consume la telemetría MQTT con históricos, alertas y control remoto.

> [!WARNING]
>
> La **Alarma Tipo 1** (buzzer y LED rojo) requiere reconocimiento (Acknowledge): se silencia **presencialmente** con el botón físico o **remotamente** publicando un `"1"` en el tópico `wms/sabana/nodo1/alarmas/ack`.

***

[← 04. Hardware y Sensores](04-hardware)
[06. Módulo de IA →](06-modulo-ia)
