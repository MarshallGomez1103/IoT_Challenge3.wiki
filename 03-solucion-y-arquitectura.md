# 03 · Solución y Arquitectura

![Módulo 03/11](https://img.shields.io/badge/Módulo%20Wiki-03%2F11-0ea5e9?style=for-the-badge)
![Dominio: Arquitectura y Diseño](https://img.shields.io/badge/Dominio-Arquitectura%20y%20Dise%C3%B1o-6366f1?style=for-the-badge)

**Propósito:** presentar la solución completa —arquitectura de cuatro capas, diagramas de bloques de hardware y software, criterios de diseño, estándares de ingeniería y modelo de negocio— antes de entrar al detalle de cada módulo.

> **📍 Ubicación en la guía:** Enunciado §2 *Solución propuesta → arquitectura, diagramas de bloques, desarrollo teórico modular, estándares y modelo de negocio*.

---

## 1. Visión general y principios de diseño

WMS reparte la carga entre cuatro capas cooperativas, desde la adquisición sensorial hasta el soporte a la decisión por IA, garantizando operación continua incluso sin conectividad externa.

| Principio | Implicación concreta |
| :--- | :--- |
| **Edge-first** | El ESP32 decide y alerta localmente; la nube no es requisito para la seguridad. |
| **Offline-First** | SQLite retiene la telemetría y la sincroniza cuando vuelve la WAN. |
| **No bloqueo** | ISR para el ultrasónico y planificador `millis()`; prohibido `delay()`/`pulseIn()`. |
| **Desacoplamiento** | MQTT como contrato entre borde, gateway y nube. |
| **Bajo costo** | Componentes COTS y software libre. |
| **Trazabilidad** | Cada requisito tiene prueba y evidencia documentada. |

---

## 2. Arquitectura general (topología de cuatro capas)

*Diagrama de componentes y flujo bidireccional de telemetría y control:*

![Diagrama de Arquitectura WMS](https://github.com/user-attachments/assets/2c81f822-8a69-4e78-967a-256a412ee3fb)

1. **Percepción y borde (ESP32):** adquisición sensorial (`HC-SR04`, `DHT11`, `BMP180`, `LDR`), interfaz local (LCD, buzzer, LED), lógica de fusión y servidor web sobre **WLAN local**.
2. **Gateway local (Raspberry Pi 4):** recepción vía **MQTT** con broker **Mosquitto** y persistencia relacional en **SQLite** (*Offline-First*).
3. **Telemetría global (nube):** transmisión MQTT/TLS a **Ubidots**, dashboards remotos y control bidireccional mediante `wms/sabana/nodo1/alarmas/ack`.
4. **Inteligencia artificial:** análisis de tendencias, pronóstico y recomendación orquestando **Google Gemini** desde el gateway.

**Flujo de comunicación:** el ESP32 publica un payload JSON liviano por MQTT hacia la Raspberry Pi; el gateway persiste en SQLite y reenvía a Ubidots; la capa de IA consume los históricos para generar tendencias y recomendaciones. El tablero local se sirve por HTTP sobre WLAN, independiente de la nube.

---

## 3. Diagrama de bloques de hardware

```mermaid
flowchart LR
    subgraph BORDE["01 · Borde (ESP32)"]
        S1["HC-SR04\nNivel"]
        S2["DHT11\nT / HR"]
        S3["BMP180\nPresión I²C"]
        S4["LDR\nRadiación"]
        BTN["Pulsador ACK\nGPIO14"]
        ESP["ESP32\nISR + millis()"]
        LCD["LCD 16x2 I²C"]
        AL["LED RGB + Buzzer"]
        S1 --> ESP
        S2 --> ESP
        S3 --> ESP
        S4 --> ESP
        BTN --> ESP
        ESP --> LCD
        ESP --> AL
    end

    subgraph GW["02 · Gateway (Raspberry Pi 4)"]
        MQ["Mosquitto\n:1883"]
        BR["Bridge Python\npaho-mqtt"]
        DB[("SQLite\nwms_telemetry.db")]
        MQ --> BR --> DB
    end

    subgraph CLOUD["03 · Nube"]
        UB["Ubidots\nMQTT/TLS"]
        DASH["Dashboard\nglobal"]
        UB --> DASH
    end

    subgraph IA["04 · IA"]
        AGG["Agregador\n24 h"]
        GEM["Gemini API"]
        AGG --> GEM
    end

    ESP -- "MQTT telemetría" --> MQ
    BR -- "Store & Forward" --> UB
    DB --> AGG
    GEM -- "wms/sabana/nodo1/ia" --> MQ
    DASH -- "ACK remoto" --> MQ
    MQ -- "ACK" --> ESP
```

---

## 4. Diagrama de bloques de software

```mermaid
flowchart TB
    subgraph FW["Firmware ESP32 (Arduino C++)"]
        A1["Adquisición ISR\nHC-SR04"]
        A2["Lectura ambiental\nDHT11 / BMP180 / LDR"]
        A3["Fusión 80/20\n+ ETP"]
        A4["Máquina de estados\nde alarmas"]
        A5["Servidor HTTP\nBasic Auth"]
        A6["Cliente MQTT\nPubSubClient"]
        A1 --> A3
        A2 --> A3
        A3 --> A4
        A4 --> A5
        A4 --> A6
    end

    subgraph GWS["Gateway (Python)"]
        B1["Suscriptor MQTT"]
        B2["Validador JSON"]
        B3["Repositorio SQLite"]
        B4["Worker de sincronización"]
        B5["Servicio IA"]
        B1 --> B2 --> B3 --> B4
        B3 --> B5
    end

    A6 -- "wms/sabana/nodo1/telemetria" --> B1
    B4 -- "MQTT/TLS" --> C1["Ubidots"]
    B5 -- "JSON estricto" --> C2["Dashboard institucional"]
    C1 -- "ACK" --> B1
```

> **📝 TODO — Diagramas**
> Exportar ambos diagramas a imagen (PNG/SVG) y subirlos como adjuntos para que se rendericen también en la vista imprimible. Mantener el bloque Mermaid como fuente editable.

---

## 5. División de carga computacional y *edge computing*

El ESP32 opera bajo un principio estricto de **no bloqueo** y delega la carga pesada al gateway:

- **Captura ultrasónica por ISR:** el pulso `ECHO` se mide con una interrupción por flanco `CHANGE` en memoria `IRAM_ATTR`, marcando el tiempo con `micros()` sin congelar la CPU.
- **Cálculo de fusión:** con las lecturas adquiridas por el planificador `millis()`, el nodo computa el índice de riesgo fuera de la interrupción.
- **Dashboard WLAN local:** `server.handleClient()` atiende a los clientes HTTP en paralelo.
- **Publicación MQTT:** un payload JSON se envía con `mqttClient.loop()` a la Raspberry Pi.

> **Nota técnica:** el almacenamiento a largo plazo (SQLite) y el ruteo TLS hacia Internet (Ubidots / Gemini API) ocurren **exclusivamente en la Raspberry Pi**, liberando al ESP32 de tareas bloqueantes de I/O y red.

---

## 6. Criterios de diseño y lógica de fusión

### 6.1 Índice de riesgo operativo (80/20)

La regla del firmware combina el estado físico del tanque con la severidad ambiental:

$$
\text{Riesgo} = 0.80 \cdot R_{\text{nivel}} + 0.20 \cdot R_{\text{ambiente}}
$$

- $R_{\text{nivel}}$ se deriva de la calibración del sensor ultrasónico (ver [04 · Hardware](04-hardware)).
- $R_{\text{ambiente}}$ normaliza radiación, temperatura, humedad y presión.
- **Umbral de disparo:** 70 % · **Histéresis de rearme:** 65 % · **Alarma crítica:** > 85 %.

### 6.2 Estudio ACP regional (justificación teórica)

Se ejecutó un **Análisis de Componentes Principales (ACP)** sobre 31 días (agosto 2024) cruzando el volumen del **Embalse del Neusa (CAR)** con variables climáticas de **NASA POWER** (ver [11 · Anexos](11-anexos)).

- **Estudio descriptivo (ACP regional):** la componente principal `PC1` explica el **45.27 %** de la variación total. Su descomposición L1 arroja **17.34 %** de distancia simulada frente a **82.66 %** del bloque ambiente ($A$):

$$
A = +0.111\,z_{\text{rad}} - 0.301\,z_{\text{temp}} - 0.293\,z_{\text{hum}} + 0.294\,z_{\text{pres}}
$$

- **Regla operativa del firmware:** aunque estadísticamente la varianza climática domina a escala regional mensual, una alarma local temprana no puede depender solo del clima. Por eso el ESP32 invierte los pesos y prioriza el estado físico inmediato (80/20).

> **Justificación de la discrepancia:** el ACP describe tendencia hídrica regional; la regla operativa responde a extracciones bruscas del tanque local. Ambas se documentan porque cumplen funciones distintas.

---

## 7. Clasificación de alarmas y control bidireccional

| Tipo de alerta | Condición lógica | Actuadores *in situ* | Severidad |
| :--- | :--- | :--- | :--- |
| **Alarma Tipo 2** | Riesgo ≥ 70 % | LED amarillo · buzzer intermitente | Preventiva |
| **Alarma Tipo 1** | Riesgo > 85 % | LED rojo · buzzer continuo | Crítica (desabastecimiento inminente) |

**Control remoto con ACK.** El lazo se cierra de dos formas:

1. **In situ:** desde el dashboard WLAN (`POST /actuator/ack`) o el pulsador físico.
2. **Remoto:** desde Ubidots publicando `"1"` en `wms/sabana/nodo1/alarmas/ack`.

El ACK silencia **solo el buzzer**; el LED rojo permanece encendido hasta que el riesgo baje de la histéresis (< 65 %).

---

## 8. Estándares de ingeniería aplicados

| Estándar / buena práctica | Aplicación en WMS |
| :--- | :--- |
| **IEEE 29148** (ingeniería de requisitos) | RF/RNF con identificador y criterio verificable (ver 01). |
| **IEEE 1016** (descripción de diseño) | Estructura de esta wiki: arquitectura, módulos, interfaces y datos. |
| **MQTT 3.1.1 (OASIS)** | Contrato de telemetría y control entre las cuatro capas. |
| **JSON (RFC 8259)** | Payload de telemetría y salida estructurada de la IA. |
| **HTTP/1.1 + Basic Auth (RFC 7617)** | Tablero local embebido con acceso restringido. |
| **SQL (SQLite)** | Persistencia relacional y cola *store-and-forward*. |
| **SemVer + Git** | Versionado del firmware y trazabilidad de cambios. |
| **Principio de mínima exposición** | Credenciales fuera del código; tokens restringidos por rol. |

---

## 9. Modelo de negocio (B2G) y escalabilidad

WMS se concibe bajo un modelo **Business-to-Government (B2G)**, dirigido a alcaldías de Sabana Centro, la CAR y acueductos veredales que requieran vigilancia hídrica de bajo costo y fácil despliegue.

| Subsistema | Prototipo actual (universitario) | Versión industrial escalada |
| :--- | :--- | :--- |
| **Microcontrolador** | NodeMCU ESP32 | ESP32 industrial / STM32 |
| **Conectividad WAN** | WLAN / Wi-Fi (gateway RPi) | LoRaWAN o celular (NB-IoT) |
| **Sensor de nivel** | HC-SR04 (ultrasonido estándar) | JSN-SR04T (IP67) / radar de microondas |
| **Energía** | Adaptador de pared 5 V DC | Panel solar 5 W + baterías 18650 |
| **Envolvente** | Carcasa genérica / impresión 3D | Gabinete ABS ignífugo con certificación IP67 |

**Propuesta de valor:** nodo de bajo costo + gateway local + tablero institucional + IA, sin dependencia de conectividad permanente.

**Sostenibilidad:** venta/arriendo del nodo, soporte y calibración, y panel de analítica para la autoridad. El modelo debe validarse con costos reales (ver TODO).

> **📝 TODO — Modelo de negocio**
> Añadir costo unitario del prototipo, precio objetivo, clientes piloto y modelo de ingresos (suscripción vs. venta).

---

## 10. Riesgos de arquitectura y mitigaciones

| Riesgo | Impacto | Mitigación |
| :--- | :--- | :--- |
| Caída de WAN | Pérdida de visibilidad global | SQLite + *store-and-forward*; alarma local autónoma. |
| Falsa lectura ultrasónica | Alarma falsa o perdida | Timeout de eco, promediado y validación de rango. |
| Saturación del ESP32 | Reinicios o bloqueo | ISR + `millis()`; sin `delay()`; TLS solo en el gateway. |
| Credenciales expuestas | Acceso no autorizado | Secretos fuera del repo, ACL MQTT, tokens con RBAC. |
| Dependencia de la API de IA | Sin recomendaciones | *Fallback* determinista y alarmas de borde. |

---

## ✅ Checklist de cierre

- [ ] Diagrama de arquitectura y ambos diagramas de bloques exportados como imagen.
- [ ] Cada capa tiene responsable identificado (ver 02).
- [ ] Los umbrales 70/85/65 % coinciden en 03, 05, 07 y 08.
- [ ] El tópico ACK es idéntico en todas las páginas.
- [ ] El modelo de negocio incluye cifras de costo.

---
**Navegación:** [← 02 · Equipo y Roles](02-equipo-y-roles) · [Inicio](Home) · [04 · Hardware y Esquemáticos →](04-hardware)
