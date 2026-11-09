# 05 · Software y Red (MQTT)

**Firmware embebido del ESP32, integración MQTT bidireccional, servicios del gateway Raspberry Pi 4, persistencia SQLite (*Offline-First*) y telemetría hacia Ubidots.**

---

## Diagramas UML del Sistema

El software del WMS opera bajo una arquitectura orientada a eventos en el borde y almacenamiento diferido en el gateway local, garantizando continuidad operativa ante cortes de Internet.

### 1. Diagrama de Casos de Uso (Operación y Control)

```mermaid
flowchart LR
    Autoridad(["👤 Operador / Entidad CAR"])
    ESP32(["⚡ Nodo Borde ESP32"])
    Ubidots(["☁️ Ubidots Cloud"])

    subgraph Sistema_WMS["Sistema de Monitoreo Hídrico (WMS)"]
        UC1["Monitorear nivel y riesgo en tiempo real"]
        UC2["Recibir alerta acústica/lumínica in situ"]
        UC3["Silenciar alarma localmente (Botón / HTTP)"]
        UC4["Silenciar alarma remotamente (MQTT ACK)"]
        UC5["Consultar históricos y soporte IA"]
    end

    Autoridad --> UC1
    Autoridad --> UC2
    Autoridad --> UC3
    Autoridad --> UC4
    Autoridad --> UC5
    UC1 -.-> ESP32
    UC1 -.-> Ubidots
    UC3 --> ESP32
    UC4 --> Ubidots
```

### 2. Máquina de Estados de Alarmas (Borde Autónomo)

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> PREVENTIVA : Riesgo >= 70%
    PREVENTIVA --> NORMAL : Riesgo < 65% (Histéresis)
    PREVENTIVA --> CRITICA : Riesgo > 85%
    NORMAL --> CRITICA : Riesgo > 85%
    CRITICA --> SILENCIADA : Botón GPIO14 / HTTP / MQTT ACK
    SILENCIADA --> NORMAL : Riesgo < 65% (Rearme automático)
    NORMAL --> DEGRADADA : Lectura climática == NaN
    DEGRADADA --> NORMAL : Sensor climático recuperado
```

### 3. Diagrama de Secuencia MQTT (Telemetría y Lazo ACK)

```mermaid
sequenceDiagram
    autonumber
    participant S as Sensores + ISR
    participant E as ESP32 (Borde)
    participant M as Mosquitto (RPi 4)
    participant B as Bridge Python + SQLite
    participant U as Ubidots Cloud

    loop Ciclo no bloqueante millis()
        S->>E: Nivel (ISR) + DHT11 / BMP180 / LDR
        E->>E: Fusión 80/20 + Evaluación Umbrales
        E->>M: PUBLISH wms/sabana/nodo1/telemetria (JSON)
        M->>B: Entrega local (QoS 0)
        B->>B: INSERT INTO lecturas (synced=0)
        alt Conectividad WAN activa
            B->>U: Reenvío MQTT/TLS
            B->>B: UPDATE lecturas SET synced=1
        else Corte de Internet (Offline-First)
            B->>B: Retención en cola local SQLite
        end
    end

    Note over U,E: Lazo de Control Bidireccional (Silenciado Remoto)
    U->>M: PUBLISH wms/sabana/nodo1/alarmas/ack ("1")
    M->>E: Notificación inmediata al suscriptor
    E->>E: Apaga Buzzer (Mantiene LED Rojo activo)
    E->>M: PUBLISH wms/sabana/nodo1/alarmas/estado (ACK OK)
```

---

## Firmware del Nodo de Borde (ESP32)

**Stack de desarrollo:** Arduino Core for ESP32 (`C++`), `PubSubClient` (MQTT), `WiFi.h`, `WebServer.h`, `Adafruit_BMP085`, `DHT` y `LiquidCrystal_I2C`.

### El Superloop Concurrente No Bloqueante

El firmware prohíbe `delay()` y `pulseIn()`. La captura ultrasónica se ejecuta por interrupción hardware (`IRAM_ATTR` en flanco `CHANGE` con `micros()`), mientras el bucle principal planifica cada subsistema mediante ventanas temporales de `millis()`:

```cpp
void loop() {
  unsigned long ahora = millis();

  // 1. Adquisición periódica de sensores y fusión 80/20 (no bloqueante)
  if (ahora - tUltimaLectura >= INTERVALO_LECTURA) {
    tUltimaLectura = ahora;
    leerSensores();          // DHT11, BMP180, LDR + distancia desde ISR volatile
    calcularFusion();        // Índice de Riesgo 80% Nivel / 20% Ambiente
    actualizarAlarmas();     // Máquina de estados (70% / 85% / histéresis 65%)
  }

  // 2. Atención del servidor web local (redundancia in situ sobre WLAN)
  servidorWeb.handleClient();

  // 3. Cliente MQTT (reconexión asíncrona + publicación + escucha ACK)
  if (!mqtt.connected()) {
    reconectarMQTTNoBloqueante(ahora);
  }
  mqtt.loop();               // Procesa mensajes entrantes (wms/sabana/nodo1/alarmas/ack)

  if (ahora - tUltimoEnvio >= INTERVALO_MQTT) {
    tUltimoEnvio = ahora;
    publicarTelemetria();    // Publica JSON en wms/sabana/nodo1/telemetria
  }
}
```

### Módulos Internos y Tolerancia a Fallos

*   **Adquisición e ISR (`HC-SR04` + Ambientales):** La interrupción mide el pulso `ECHO` con timeout de seguridad de `35 ms`. Los sensores ambientales (`DHT11`, `BMP180`, `LDR`) se leen periódicamente sin frenar el flujo de red.
*   **Degradación Controlada (`ESTADO_DEGRADADA`):** Si el `DHT11` o el bus I²C devuelven `NaN` o error de lectura, el nodo **no se detiene ni reinicia**; reporta `"sensor_ok": false` en la trama JSON y mantiene operativa la vigilancia crítica del nivel ultrasónico.
*   **Servidor Web Local (`HTTP Basic Auth`):** Expone el dashboard local (`192.168.4.1` / IP LAN) y el endpoint protegido `POST /actuator/ack` para operación autónoma sin acceso a Internet.

---

## Arquitectura de Red, Gateway y Telemetría

### Gateway Local (Raspberry Pi 4)

La Raspberry Pi ejecuta el broker **Mosquitto** (puerto TCP `1883` en LAN) junto con un servicio demonizado en **Python (`paho-mqtt` + `sqlite3`)** que implementa una estrategia *Offline-First* (*Store-and-Forward*):

```sql
CREATE TABLE IF NOT EXISTS lecturas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nodo TEXT NOT NULL,
    dist_cm REAL NOT NULL,
    nivel_pct REAL NOT NULL,
    riesgo REAL NOT NULL,
    luz_pct INTEGER,
    temp_c REAL,
    hum_pct REAL,
    presion_hpa REAL,
    estado TEXT NOT NULL,
    ts INTEGER NOT NULL,
    synced INTEGER DEFAULT 0
);
```

1. **Persistencia inmediata:** Cada trama recibida del ESP32 se escribe en SQLite con `synced = 0`.
2. **Sincronización WAN:** Cuando hay conectividad a Internet, el *worker* envía los registros pendientes a **Ubidots** vía MQTT/TLS y los marca con `synced = 1`.
3. **Puente de retorno:** Suscribe las órdenes emitidas desde Ubidots y las reinyecta en el broker local para que el ESP32 ejecute el silenciado inmediato.

### Diccionario Oficial de Tópicos MQTT

| Tópico MQTT | Dirección (ESP32) | QoS | Propósito Operativo |
| :--- | :--- | :---: | :--- |
| `wms/sabana/nodo1/telemetria` | **Publish** | `0` | Envío periódico de variables físicas, índice de riesgo y estado |
| `wms/sabana/nodo1/alarmas/estado` | **Publish** | `1` | Notificación de transición de alarma y confirmación de ACK |
| `wms/sabana/nodo1/alarmas/ack` | **Subscribe** | `1` | Recepción de orden remota (`"1"`) para silenciar el buzzer |

### Estructura del Payload de Telemetría (JSON)

Trama JSON plana optimizada para bajo ancho de banda y calibrada para las condiciones atmosféricas de Sabana Centro (~2.560 msnm):

```json
{
  "nodo": "nodo1",
  "dist_cm": 8.9,
  "nivel_pct": 74.0,
  "riesgo": 0.74,
  "luz_pct": 88,
  "temp_c": 22.2,
  "hum_pct": 66.0,
  "presion_hpa": 754.2,
  "estado": "PREVENTIVA",
  "sensor_ok": true,
  "ts": 1794235200
}
```

---

## Dashboards y Control Bidireccional

| Capa de Visualización | Acceso y Protocolo | Capacidades de Operación |
| :--- | :--- | :--- |
| **Dashboard Local (WLAN)** | Navegador en red local · `HTTP` (`Basic Auth`) | Telemetría en tiempo real sin nube, estado de sensores y botón `/actuator/ack` |
| **Dashboard Global (Ubidots)** | Plataforma Cloud · `MQTT / TLS` | Históricos multivariables, alertas institucionales y switch remoto (`wms/sabana/nodo1/alarmas/ack`) |

> **Protocolo de Reconocimiento (`ACK`):** Ante una **Alarma Tipo 1** (riesgo $> 85\%$), el silenciado mediante el pulsador físico (`GPIO 14`), el dashboard local o la publicación de `"1"` en `wms/sabana/nodo1/alarmas/ack` desactiva únicamente la señal sonora (`Buzzer`), manteniendo encendido el **LED Rojo** hasta que el nivel físico descienda por debajo de la banda de histéresis ($< 65\%$).

---
**Navegación:** [← 04 · Hardware y Sensores](04-Hardware-y-Sensores) | [06 · Módulo de IA →](06-Modulo-de-IA)
