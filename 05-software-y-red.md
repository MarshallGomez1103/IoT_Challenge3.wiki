# 05 · Software y Red (MQTT)

![Módulo 05/12](https://img.shields.io/badge/Módulo%20Wiki-05%2F12-0ea5e9?style=for-the-badge)
![Dominio: Software y Red](https://img.shields.io/badge/Dominio-Software%20y%20Red-6366f1?style=for-the-badge)

**Propósito:** documentar la arquitectura de software del nodo de borde y del gateway: planificador cooperativo no bloqueante del ESP32, máquina de estados finitos, contrato y diccionario jerárquico MQTT, persistencia relacional SQLite y lazo de control bidireccional con Ubidots.

---

## 1. Stack y organización del software

| Capa | Entorno y librerías | Responsabilidad técnica |
| :--- | :--- | :--- |
| **Borde (ESP32)** | Arduino C++, `PubSubClient`, `WiFi.h`, `Adafruit_BMP085`, `DHT.h`, `LiquidCrystal_I2C`, `Wire.h` | Muestreo concurrente por `millis()`, filtrado digital, evaluación de umbrales, visualización LCD y telemetría MQTT. |
| **Gateway (RPi 5)** | Python 3, `paho-mqtt`, `sqlite3`, `systemd` | Broker Mosquitto local, persistencia *Offline-First* en SQLite y puente de retransmisión hacia la nube. |
| **Nube (Ubidots)** | Ubidots IoT Cloud (MQTT/TLS) | Almacenamiento histórico global, cuadros de mando interactivos y emisión de órdenes remotas (ACK). |
| **Analítica e IA** | Python 3 + Google Gemini API | Ingesta de históricos de 24 horas para diagnóstico predictivo y detección de anomalías hídricas. |

### Estructura modular del repositorio

```
/firmware/esp32_wms/
├── ESP32_Sensores.ino        # Firmware de borde: superloop no bloqueante y máquina de estados
├── config.h                  # Calibración de distancias, cuartiles de Chía y pines
/gateway/
├── bridge_mqtt.py            # Suscriptor Mosquitto + Persistencia SQLite + Worker Ubidots
├── ia_analyst.py             # Agregador de telemetría y cliente Google Gemini API
├── schema.sql                # DDL de la base de datos relacional local
└── systemd/
    └── wms-bridge.service    # Unidad de arranque demonizada en Linux
/docs/                        # Diagramas UML, esquemáticos y gemelo digital 3D
```

---

## 2. Arquitectura de software y diagramas de comportamiento

### 2.1 Máquina de estados de alarmas (borde autónomo)

El nodo evalúa continuamente las variables hidrometeorológicas gobernado por una máquina de estados determinista con histéresis anti-rebote:

```mermaid
stateDiagram-v2
    [*] --> ESTADO_NORMAL
    ESTADO_NORMAL --> ESTADO_AMARILLO : Indice Ambiental >= 70%
    ESTADO_AMARILLO --> ESTADO_NORMAL : Indice Ambiental < 65% (histéresis)
    ESTADO_NORMAL --> ESTADO_ROJO : Distancia >= 15.0 cm (Nivel crítico)
    ESTADO_AMARILLO --> ESTADO_ROJO : Distancia >= 15.0 cm (Prioridad física)
    ESTADO_ROJO --> ESTADO_SILENCIADO : Botón GPIO14 / MQTT ACK ("1")
    ESTADO_SILENCIADO --> ESTADO_NORMAL : Distancia <= 14.5 cm (Rearme de nivel)
    ESTADO_ROJO --> ESTADO_NORMAL : Distancia <= 14.5 cm (Recuperación)
    ESTADO_NORMAL --> ESTADO_DEGRADADO : DHT o BMP desconectado (NaN)
    ESTADO_DEGRADADO --> ESTADO_NORMAL : Sensores climáticos recuperados
```

* **Estado Normal (`ESTADO_NORMAL`):** Distancia segura ($< 15.0\ \text{cm}$) e índice ambiental normal ($< 70\ \%$). LED en verde y buzzer inactivo.
* **Estado Amarillo / Preventivo (`ESTADO_AMARILLO`):** Demanda evaporativa atmosférica severa ($F_{\text{clima}} \ge 70\ \%$) pero con reserva de agua suficiente. El LED parpadea en patrón amarillo/naranja cada 350 ms; el buzzer permanece apagado para evitar alertas sonoras innecesarias.
* **Estado Rojo / Crítico (`ESTADO_ROJO`):** Nivel de agua en cota crítica ($d \ge 15.0\ \text{cm}$, capacidad útil agotada). Tiene máxima prioridad sobre las condiciones ambientales; conmuta el LED a rojo fijo y activa el buzzer en pulsos de 140 ms.
* **Estado Silenciado (`ESTADO_SILENCIADO`):** Tras recibir confirmación de reconocimiento (ACK local por pulsador `GPIO 14` o remoto vía MQTT), se silencia el buzzer pero el LED rojo permanece activo como testigo físico de alerta hasta que el tanque supere el nivel de rearme ($d \le 14.5\ \text{cm}$).
* **Estado Degradado (`ESTADO_DEGRADADO`):** Ante la falla de lectura de un transductor ambiental (`NaN`), el nodo no se reinicia; marca bandera de advertencia sensorial en la telemetría y sostiene la protección ultrasónica de nivel.

---

### 2.2 Secuencia de telemetría y lazo ACK bidireccional

```mermaid
sequenceDiagram
    autonumber
    participant S as Sensores (Ultrasonido / Clima)
    participant E as ESP32 (Firmware Borde)
    participant M as Mosquitto (Gateway RPi 5)
    participant B as Bridge Python + SQLite
    participant U as Ubidots Cloud

    loop Planificador cooperativo millis()
        S->>E: Adquisición periódica (250 ms / 2000 ms)
        E->>E: Fusión multiplicativa IEC/ISO 31010 + FAO-56
        E->>M: PUBLISH wms/sabana/nodo1/telemetria (JSON)
        M->>B: Entrega local por socket TCP 1883
        B->>B: INSERT INTO lecturas (synced=0)
        alt Conectividad WAN activa
            B->>U: Forward telemetría MQTT/TLS
            B->>B: UPDATE lecturas SET synced=1
        else Intermitencia de red (Offline-First)
            B->>B: Retención en cola SQLite local
        end
    end

    Note over U,E: Lazo de control remoto bidireccional (ACK)
    U->>M: PUBLISH wms/sabana/nodo1/alarmas/ack ("1")
    M->>E: Entrega inmediata al suscriptor de borde
    E->>E: Silencia buzzer (mantiene LED rojo de advertencia)
    E->>M: PUBLISH wms/sabana/nodo1/alarmas/estado (ACK OK)
```

---

### 2.3 Diagrama de módulos de software

```mermaid
classDiagram
    class ModuloAdquisicion {
        +medirDistancia() float
        +leerADCPromedio() int
        +leerDHT() void
        +leerPresionBMP() float
    }
    class ModuloCalculo {
        +convertirLuzAPorcentaje(adc) float
        +calcularIndiceEvaporacionRelativo() float
        +calcularRiesgoMultiplicativo() float
    }
    class ModuloControlAlarmas {
        +actualizarNivelCritico() void
        +actualizarEstadoFusion() void
        +actualizarActuadores() void
        +procesarACK() void
    }
    class InterfazUsuario {
        +revisarBoton() void
        +mostrarPantalla() void
        +imprimirLineaFija() void
    }
    class ComunicacionMQTT {
        +publicarTelemetria() void
        +callbackMensajeACK() void
        +mantenerConexion() void
    }
    class GatewaySQLite {
        +persistirLectura() void
        +sincronizarUbidots() void
        +orquestarGeminiIA() void
    }

    ModuloAdquisicion --> ModuloCalculo
    ModuloCalculo --> ModuloControlAlarmas
    ModuloControlAlarmas --> InterfazUsuario
    ModuloControlAlarmas --> ComunicacionMQTT
    ComunicacionMQTT --> GatewaySQLite
```

---

## 3. Firmware del nodo de borde (`ESP32_Sensores.ino`)

### 3.1 Planificador cooperativo concurrente (Superloop con `millis()`)

Para garantizar la integridad de las comunicaciones de red y la interfaz de usuario, el firmware descarta cualquier llamada bloqueante (`delay()`, `pulseIn()` sin timeout). La temporización se gestiona mediante marcas temporales diferenciales:

```cpp
void loop() {
  unsigned long ahora = millis();

  // 1. Muestreo de alta frecuencia (250 ms): Nivel ultrasónico, BMP180 y luz LDR
  if (ahora - ultimaLecturaSensores >= INTERVALO_SENSORES_MS) {
    ultimaLecturaSensores = ahora;
    distanciaActual = medirDistancia();
    presionActual = bmp.readPressure() / 100.0f;
    adcLuz = leerADCPromedio();
    float luzSinFiltrar = convertirLuzAPorcentaje(adcLuz);
    if (!luzInicializada) {
      luzPct = luzSinFiltrar;
      luzInicializada = true;
    } else {
      luzPct = luzPct + FACTOR_SUAVIZADO_LUZ * (luzSinFiltrar - luzPct);
    }
    actualizarNivelCritico();
  }

  // 2. Muestreo de baja frecuencia (2000 ms): DHT11 e índice de evaporación
  if (ahora - ultimaLecturaDHT >= INTERVALO_DHT_MS) {
    ultimaLecturaDHT = ahora;
    humedad = dht.readHumidity();
    temperatura = dht.readTemperature();
    dhtValido = !isnan(humedad) && !isnan(temperatura);
    indiceEvaporacion = calcularIndiceEvaporacionRelativo();
    imprimirLecturasSerie();
  }

  // 3. Evaluación de estados de riesgo y control de actuadores (continuo)
  actualizarEstadoFusion();
  actualizarActuadores();
  revisarBoton();

  // 4. Refresco de pantalla LCD 16x2 (200 ms)
  if (ahora - ultimaActualizacionLCD >= INTERVALO_LCD_MS) {
    ultimaActualizacionLCD = ahora;
    mostrarPantalla();
  }

  // 5. Gestión del cliente MQTT (procesamiento de tramas y escucha de ACK)
  clienteMQTT.loop();
}
```

### 3.2 Temporización y tratamiento digital de señales

* **Filtrado exponencial de luz (`FACTOR_SUAVIZADO_LUZ = 0.15f`):** Atenúa variaciones lumínicas repentinas (sombras transitorias o paso de nubes) aplicando un filtro paso-bajas recursivo sobre un promedio de 20 muestras analógicas.
* **Timeout ultrasónico estricto (30 000 µs):** La función `medirDistancia()` acota el tiempo máximo de espera a 30 ms. Si la superficie se encuentra fuera de rango o el eco se disipa, retorna `-1.0f` sin congelar el flujo de ejecución.
* **Anti-rebote por software (`BLOQUEO_BOTON_MS = 250UL`):** Garantiza que la interacción mecánica sobre el pulsador físico de ACK (`GPIO 14`) se registre una única vez por pulsación.
* **Carrusel alfanumérico rotativo (`NUM_PANTALLAS = 4`):** Multiplexa las variables en la pantalla LCD 16×2 en cuatro vistas sin bloquear el procesador:
  1. Distancia de nivel y presión barométrica.
  2. Temperatura ambiente y humedad relativa.
  3. Porcentaje de luz relativa e índice de evaporación calculado.
  4. Estado general de alarma y condición del buzzer.

---

## 4. Gateway local perimetral (Raspberry Pi 5)

El gateway corre bajo Raspberry Pi OS de 64 bits ejecutando dos procesos esenciales:
1. **Broker Mosquitto:** Servicio en segundo plano escuchando en el puerto TCP `1883` con control de acceso por tópicos.
2. **Servicio demonizado `wms-bridge.service`:** Demonio Python que gestiona la persistencia local y la retransmisión tolerante a desconexiones (*Offline-First*).

### 4.1 Esquema de base de datos relacional (SQLite)

```sql
CREATE TABLE IF NOT EXISTS lecturas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nodo TEXT NOT NULL,
    dist_cm REAL NOT NULL,
    nivel_pct REAL NOT NULL,
    riesgo REAL NOT NULL,
    luz_pct REAL,
    temp_c REAL,
    hum_pct REAL,
    presion_hpa REAL,
    estado TEXT NOT NULL,
    ts INTEGER NOT NULL,
    synced INTEGER DEFAULT 0
);

CREATE INDEX IF NOT EXISTS idx_lecturas_ts ON lecturas(ts);
CREATE INDEX IF NOT EXISTS idx_lecturas_synced ON lecturas(synced);
```

### 4.2 Servicio en systemd (`/etc/systemd/system/wms-bridge.service`)

```ini
[Unit]
Description=WMS Gateway MQTT SQLite Bridge and Cloud Forwarder
After=network.target mosquitto.service
Requires=mosquitto.service

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/wms_gateway
ExecStart=/usr/bin/python3 /home/pi/wms_gateway/bridge_mqtt.py
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

* **Estrategia Store-and-Forward:** Cada lectura se almacena de inmediato en `/var/lib/wms/wms_telemetry.db` con `synced = 0`. Un hilo trabajador evalúa periódicamente la conexión a Internet; cuando la WAN está disponible, remite los registros en lotes hacia Ubidots y actualiza su estado a `synced = 1`.

---

## 5. Diccionario oficial de tópicos MQTT

| Tópico | Dirección (ESP32) | QoS | Retain | Contenido y Propósito |
| :--- | :--- | :---: | :---: | :--- |
| `wms/sabana/nodo1/telemetria` | **Publish** | `0` | No | Trama JSON con las lecturas sensoriales, índice de riesgo y estado. |
| `wms/sabana/nodo1/alarmas/estado` | **Publish** | `1` | Sí | Notificación de cambio de estado de alarma y confirmación de ACK. |
| `wms/sabana/nodo1/alarmas/ack` | **Subscribe** | `1` | No | Comando de silenciado remoto (`"1"`) emitido desde Ubidots. |
| `wms/sabana/nodo1/ia` | **Publish** (Gateway) | `1` | Sí | Dictamen estructurado y pronóstico emitido por Google Gemini. |

---

## 6. Estructura del payload de telemetría (JSON)

Trama plana optimizada para enlaces de ancho de banda restringido:

```json
{
  "nodo": "nodo1",
  "dist_cm": 8.9,
  "nivel_pct": 61.0,
  "riesgo": 0.58,
  "luz_pct": 78.4,
  "temp_c": 19.8,
  "hum_pct": 64.2,
  "presion_hpa": 756.8,
  "estado": "NORMAL",
  "sensor_ok": true,
  "ts": 1794235200
}
```

| Campo | Unidad | Rango | Descripción técnica |
| :--- | :--- | :---: | :--- |
| `dist_cm` | cm | 2.0 – 400.0 | Distancia física medida por el sensor ultrasónico `HC-SR04`. |
| `nivel_pct` | % | 0.0 – 100.0 | Capacidad útil del reservorio calibrada entre 5.0 cm (100 %) y 15.0 cm (0 %). |
| `riesgo` | adimensional | 0.0 – 1.0 | Índice de riesgo compuesto [IEC/ISO 31010 + FAO-56](03-solucion-y-arquitectura). |
| `luz_pct` | % | 0.0 – 100.0 | Exposición de radiación relativa (LDR con filtro exponencial). |
| `temp_c` | °C | 0.0 – 50.0 | Temperatura del aire medida por el sensor `DHT11`. |
| `hum_pct` | % | 20.0 – 90.0 | Humedad relativa del aire medida por el sensor `DHT11`. |
| `presion_hpa` | hPa | 300.0 – 1100.0 | Presión barométrica absoluta medida por el sensor `BMP180`. |
| `estado` | enum | `NORMAL` / `AMARILLO` / `ROJO` | Estado activo en la máquina de estados del nodo. |
| `sensor_ok` | booleano | `true` / `false` | Validez e integridad de los datos sensoriales. |
| `ts` | s (epoch) | entero positivo | Marca de tiempo UTC provista por el gateway perimetral. |

---

## 7. Control bidireccional y protocolo de silenciado (ACK)

El lazo de confirmación remota resuelve la necesidad de silenciar el zumbador acústico en campo sin requerir desplazamiento físico del personal técnico:

1. **Condición de disparo:** El nodo ingresa a `ESTADO_ROJO` cuando el nivel de agua alcanza la distancia crítica ($15.0\ \text{cm}$).
2. **Emisión de la orden:** El operador institucional activa el switch de control en el dashboard de Ubidots, el cual publica la carga `"1"` en el tópico `wms/sabana/nodo1/alarmas/ack`.
3. **Ejecución perimetral:** El gateway enruta el mensaje MQTT hacia el ESP32 a través de Mosquitto.
4. **Respuesta del firmware:** La función de retrollamada MQTT del ESP32 desactiva la señal PWM del buzzer (`digitalWrite(PIN_BUZZER, HIGH)` en lógica negativa), preserva el encendido del LED rojo y publica `"ACK_CONFIRMADO"` en `wms/sabana/nodo1/alarmas/estado`.
5. **Restablecimiento:** El indicador lumínico rojo se mantiene activo hasta que el nivel de agua supere la histéresis de seguridad ($d \le 14.5\ \text{cm}$).

---

## 8. Seguridad y buenas prácticas operativas

| Dominio | Directriz implementada |
| :--- | :--- |
| **Control de Acceso en Broker** | Mosquitto configurado con directiva `allow_anonymous false` y archivo de contraseñas cifrado con `mosquitto_passwd`. Listas de control de acceso (ACL) restringidas por prefijo `wms/sabana/nodo1/#`. |
| **Aislamiento Criptográfico TLS** | El cifrado TLS 1.3 con certificados de Ubidots se confina al gateway (Raspberry Pi 5). El ESP32 opera en red local protegida (WPA2-PSK), evitando sobrecarga de memoria flash y caídas de pila TLS. |
| **Gestión de Credenciales** | Tokens de Ubidots y claves API de Google Gemini inyectadas exclusivamente como variables de entorno del sistema operativo (`EnvironmentFile` en systemd), nunca expuestas en el código fuente. |
| **Tolerancia a Caídas de Red** | Cola persistente *store-and-forward* en SQLite con índices optimizados sobre marcas de tiempo y bandera de sincronización. |

---
**Navegación:** [← 04 · Hardware y Esquemáticos](04-hardware) · [Inicio](Home) · [06 · Módulo de IA →](06-modulo-ia)
