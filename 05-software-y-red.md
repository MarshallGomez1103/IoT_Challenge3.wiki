# 05 · Software y Red (MQTT)

![Módulo 05/11](https://img.shields.io/badge/Módulo%20Wiki-05%2F11-0ea5e9?style=for-the-badge)
![Dominio: Software y Red](https://img.shields.io/badge/Dominio-Software%20y%20Red-6366f1?style=for-the-badge)

**Propósito:** documentar el firmware del ESP32, los diagramas UML de la solución y de cada módulo, el contrato MQTT, la persistencia SQLite del gateway y la integración con Ubidots.

> **📍 Ubicación en la guía:** Enunciado §2 *Desarrollo teórico modular → UML de la solución y de cada módulo software*.

---

## 1. Stack y organización del software

| Capa | Tecnología | Responsabilidad |
| :--- | :--- | :--- |
| **Borde** | Arduino Core for ESP32 (C++), `PubSubClient`, `WiFi.h`, `WebServer.h`, `Adafruit_BMP085`, `DHT`, `LiquidCrystal_I2C` | Adquisición, fusión, alarma y tablero local |
| **Gateway** | Python 3, `paho-mqtt`, `sqlite3`, `systemd` | Broker, persistencia y *store-and-forward* |
| **Nube** | Ubidots (MQTT/TLS) | Históricos, dashboards y ACK remoto |
| **IA** | Python + `google-genai` | Predicción, anomalías y recomendación |

> **📝 TODO — Estructura de repositorio**
> Publicar el código con esta organización y enlazarlo desde 11:
> ```
> /firmware/esp32_wms/        # sketch Arduino
> /gateway/bridge_mqtt.py     # suscriptor + SQLite + Ubidots
> /gateway/ia_analyst.py      # módulo de IA
> /gateway/systemd/           # unidades de servicio
> /docs/                      # esquemáticos y cuaderno
> ```

---

## 2. UML de la solución

### 2.1 Casos de uso

```mermaid
flowchart LR
    Autoridad(["👤 Operador / Entidad CAR"])
    ESP32(["⚡ Nodo borde ESP32"])
    Ubidots(["☁️ Ubidots Cloud"])

    subgraph Sistema_WMS["Sistema de Monitoreo Hídrico (WMS)"]
        UC1["Monitorear nivel y riesgo en tiempo real"]
        UC2["Recibir alerta acústica/lumínica in situ"]
        UC3["Silenciar alarma localmente (botón / HTTP)"]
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

### 2.2 Máquina de estados de alarmas (borde autónomo)

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> PREVENTIVA : Riesgo >= 70%
    PREVENTIVA --> NORMAL : Riesgo < 65% (histéresis)
    PREVENTIVA --> CRITICA : Riesgo > 85%
    NORMAL --> CRITICA : Riesgo > 85%
    CRITICA --> SILENCIADA : Botón GPIO14 / HTTP / MQTT ACK
    SILENCIADA --> NORMAL : Riesgo < 65% (rearme automático)
    NORMAL --> DEGRADADA : Lectura climática == NaN
    DEGRADADA --> NORMAL : Sensor climático recuperado
```

### 2.3 Secuencia MQTT (telemetría y lazo ACK)

```mermaid
sequenceDiagram
    autonumber
    participant S as Sensores + ISR
    participant E as ESP32 (borde)
    participant M as Mosquitto (RPi 4)
    participant B as Bridge Python + SQLite
    participant U as Ubidots Cloud

    loop Ciclo no bloqueante millis()
        S->>E: Nivel (ISR) + DHT11 / BMP180 / LDR
        E->>E: Fusión 80/20 + evaluación de umbrales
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

    Note over U,E: Lazo de control bidireccional (silenciado remoto)
    U->>M: PUBLISH wms/sabana/nodo1/alarmas/ack ("1")
    M->>E: Notificación inmediata al suscriptor
    E->>E: Apaga buzzer (mantiene LED rojo activo)
    E->>M: PUBLISH wms/sabana/nodo1/alarmas/estado (ACK OK)
```

### 2.4 Diagrama de módulos software

```mermaid
classDiagram
    class Adquisicion {
        +leerISR()
        +leerDHT11()
        +leerBMP180()
        +leerLDR()
        +distancia_cm
    }
    class Fusion {
        +calcularNivel()
        +calcularETP()
        +indiceRiesgo()
    }
    class Alarmas {
        +evaluar()
        +silenciar()
        +estado
    }
    class ServidorWeb {
        +handleClient()
        +POST_actuator_ack()
    }
    class ClienteMQTT {
        +publicarTelemetria()
        +suscribirACK()
        +reconectar()
    }
    class Gateway {
        +persistir()
        +sincronizar()
        +publicarIA()
    }

    Adquisicion --> Fusion
    Fusion --> Alarmas
    Alarmas --> ServidorWeb
    Alarmas --> ClienteMQTT
    ClienteMQTT --> Gateway
```

---

## 3. Firmware del nodo de borde (ESP32)

### 3.1 Superloop concurrente no bloqueante

El firmware prohíbe `delay()` y `pulseIn()`. La captura ultrasónica se ejecuta por interrupción hardware (`IRAM_ATTR`, flanco `CHANGE`, `micros()`), mientras el bucle principal planifica cada subsistema con ventanas de `millis()`:

```cpp
void loop() {
  unsigned long ahora = millis();

  // 1. Adquisición periódica de sensores y fusión 80/20 (no bloqueante)
  if (ahora - tUltimaLectura >= INTERVALO_LECTURA) {
    tUltimaLectura = ahora;
    leerSensores();          // DHT11, BMP180, LDR + distancia desde ISR volatile
    calcularFusion();        // índice de riesgo 80% nivel / 20% ambiente
    actualizarAlarmas();     // máquina de estados (70% / 85% / histéresis 65%)
  }

  // 2. Atención del servidor web local (redundancia in situ sobre WLAN)
  servidorWeb.handleClient();

  // 3. Cliente MQTT (reconexión asíncrona + publicación + escucha ACK)
  if (!mqtt.connected()) {
    reconectarMQTTNoBloqueante(ahora);
  }
  mqtt.loop();               // procesa wms/sabana/nodo1/alarmas/ack

  if (ahora - tUltimoEnvio >= INTERVALO_MQTT) {
    tUltimoEnvio = ahora;
    publicarTelemetria();    // publica JSON en wms/sabana/nodo1/telemetria
  }
}
```

### 3.2 Módulos internos y tolerancia a fallos

- **Adquisición e ISR (`HC-SR04` + ambientales):** la interrupción mide `ECHO` con timeout de seguridad de 35 ms; los sensores ambientales se leen periódicamente sin frenar la red.
- **Degradación controlada (`ESTADO_DEGRADADA`):** si `DHT11` o el bus I²C devuelven `NaN`, el nodo **no se reinicia**; reporta `"sensor_ok": false` y mantiene la vigilancia del nivel ultrasónico.
- **Servidor web local (`HTTP Basic Auth`):** expone el dashboard (`192.168.4.1` o IP LAN) y el endpoint protegido `POST /actuator/ack`.

### 3.3 Endpoints del tablero local

| Método | Ruta | Función | Protección |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Dashboard con variables y estado de alarma | Basic Auth |
| `GET` | `/api/telemetria` | JSON con la última lectura | Basic Auth |
| `POST` | `/actuator/ack` | Silencia el buzzer | Basic Auth |

---

## 4. Gateway local (Raspberry Pi 4)

La Raspberry Pi ejecuta el broker **Mosquitto** (TCP `1883` en LAN) y un servicio demonizado en **Python (`paho-mqtt` + `sqlite3`)** con estrategia *Offline-First* (*store-and-forward*).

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

1. **Persistencia inmediata:** cada trama del ESP32 se escribe con `synced = 0`.
2. **Sincronización WAN:** al haber Internet, el *worker* envía los pendientes a Ubidots vía MQTT/TLS y los marca `synced = 1`.
3. **Puente de retorno:** suscribe las órdenes de Ubidots y las reinyecta en el broker local para que el ESP32 ejecute el silenciado.

> **📝 TODO — Operación del gateway**
> Añadir: unidad `systemd` (`wms-bridge.service`), ruta de la base (`/var/lib/wms/wms_telemetry.db`), política de rotación y logs.

---

## 5. Diccionario oficial de tópicos MQTT

| Tópico | Dirección (ESP32) | QoS | Propósito |
| :--- | :--- | :---: | :--- |
| `wms/sabana/nodo1/telemetria` | **Publish** | `0` | Variables físicas, índice de riesgo y estado |
| `wms/sabana/nodo1/alarmas/estado` | **Publish** | `1` | Transición de alarma y confirmación de ACK |
| `wms/sabana/nodo1/alarmas/ack` | **Subscribe** | `1` | Orden remota (`"1"`) para silenciar el buzzer |
| `wms/sabana/nodo1/ia` | **Publish** (gateway) | `1` | Dictamen del módulo de IA |

> **📌 Regla de consistencia:** este diccionario es la **fuente única de verdad**. Cualquier página que mencione un tópico debe usar exactamente estos nombres. El antiguo `wms/cmd/actuator/ack` queda descartado.

---

## 6. Estructura del payload de telemetría (JSON)

Trama plana optimizada para bajo ancho de banda y calibrada para Sabana Centro (~2 560 msnm):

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

| Campo | Unidad | Rango | Nota |
| :--- | :--- | :--- | :--- |
| `nivel_pct` | % | 0–100 | Calibración 5–20 cm |
| `riesgo` | adimensional | 0.0–1.0 | **No es porcentaje**: 0.74 equivale a 74 % |
| `luz_pct` | % | 0–100 | Proxy de radiación (LDR) |
| `temp_c` | °C | 0–50 | DHT11 |
| `hum_pct` | % | 20–90 | DHT11 |
| `presion_hpa` | hPa | 300–1100 | BMP180 |
| `ts` | s (epoch) | — | UTC |

> **📌 Regla de unidades:** los umbrales se expresan en porcentaje (70 %, 85 %, 65 %) y el campo `riesgo` en escala 0–1. La conversión es `riesgo × 100`.

---

## 7. Dashboards y control bidireccional

| Capa | Acceso y protocolo | Capacidades |
| :--- | :--- | :--- |
| **Dashboard local (WLAN)** | Navegador en red local · HTTP Basic Auth | Telemetría en tiempo real, estado de sensores y `/actuator/ack` |
| **Dashboard global (Ubidots)** | Plataforma cloud · MQTT/TLS | Históricos multivariables, alertas institucionales y switch remoto |

> **Protocolo de reconocimiento (ACK):** ante una **Alarma Tipo 1** (riesgo > 85 %), el silenciado mediante el pulsador (`GPIO 14`), el dashboard local o la publicación de `"1"` en `wms/sabana/nodo1/alarmas/ack` desactiva **solo el buzzer**, manteniendo el **LED rojo** hasta que el nivel baje de la histéresis (< 65 %).

---

## 8. Seguridad y buenas prácticas

| Control | Implementación |
| :--- | :--- |
| **Autenticación local** | `HTTP Basic Auth` en el ESP32 |
| **Broker** | `allow_anonymous false`, ACL por usuario y tópico |
| **Secretos** | Variables de entorno; nunca en el repositorio |
| **Nube** | Token de Ubidots con permisos mínimos (RBAC) |
| **TLS** | Solo en el gateway (el ESP32 no hace TLS) |
| **Actualizaciones** | Versionado SemVer y *changelog* |

---

## ✅ Checklist de cierre

- [ ] Los cuatro tópicos coinciden literalmente con 03, 07 y 08.
- [ ] El campo `riesgo` está documentado como 0–1 en todo el proyecto.
- [ ] El código del gateway está publicado y enlazado en 11.
- [ ] Las unidades `systemd` están documentadas.
- [ ] El diagrama de módulos refleja el código real.

---
**Navegación:** [← 04 · Hardware y Esquemáticos](04-hardware) · [Inicio](Home) · [06 · Módulo de IA →](06-modulo-ia)
