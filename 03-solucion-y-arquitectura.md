# 03 · Solución y Arquitectura

![Módulo 03/11](https://img.shields.io/badge/Módulo%20Wiki-03%2F11-0ea5e9?style=for-the-badge)
![Dominio: Arquitectura y Diseño](https://img.shields.io/badge/Dominio-Arquitectura%20y%20Dise%C3%B1o-6366f1?style=for-the-badge)

**Propósito:** presentar la solución completa —arquitectura de cuatro capas, diagramas de bloques de hardware y software, criterios de diseño, estándares de ingeniería y modelo de negocio— antes de entrar al detalle de cada módulo.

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

![Diagrama de Arquitectura WMS](https://github.com/user-attachments/assets/3be1ab1f-d885-46de-b236-e4b8c0865fe8)
*Imagen generada con asistencia de inteligencia artificial (Gemini AI).*

1. **Percepción y borde (ESP32):** adquisición sensorial (`HC-SR04`, `DHT11`, `BMP180`, `LDR`), interfaz local (LCD, buzzer, LED), lógica de fusión y servidor web sobre **WLAN local**.
2. **Gateway local (Raspberry Pi 5):** recepción vía **MQTT** con broker **Mosquitto** y persistencia relacional en **SQLite** (*Offline-First*).
3. **Telemetría global (nube):** transmisión MQTT/TLS a **Ubidots**, dashboards remotos y control bidireccional mediante `wms/sabana/nodo1/alarmas/ack`.
4. **Inteligencia artificial:** análisis de tendencias, pronóstico y recomendación orquestando **Google Gemini** desde el gateway.

**Flujo de comunicación:** el ESP32 publica un payload JSON liviano por MQTT hacia la Raspberry Pi; el gateway persiste en SQLite y reenvía a Ubidots; la capa de IA consume los históricos para generar tendencias y recomendaciones. El tablero local se sirve por HTTP sobre WLAN, independiente de la nube.

---

## 3. Diagrama de bloques de hardware

```mermaid
flowchart LR
    US_LOC["Usuario Local<br>(WLAN / In situ)"]
    US_CLD["Usuario Cloud<br>(Monitoreo remoto)"]

    subgraph SENS ["Sensores"]
        direction TB
        S1["HC-SR04<br>Nivel ultrasónico"]
        S2["DHT11 / BMP180<br>Temp, Humedad, Presión"]
        S3["LDR<br>Radiación solar"]
    end

    subgraph BORDE ["ESP32"]
        direction TB
        ESP["ESP32 SoC<br>Servidor Web y Firmware"]
        LCD["Pantalla LCD 16x2"]
        BUZZ["Buzzer activo"]
        LED["LED RGB"]
        ESP --> LCD
        ESP --> BUZZ
        ESP --> LED
    end

    subgraph GW ["Raspberry Pi"]
        direction TB
        MOSQ["Mosquitto<br>Broker MQTT"]
        SQL[("SQLite<br>Base de datos local")]
        MOSQ <-->|Registro y Consulta| SQL
    end

    subgraph UB_BOX ["Ubidots"]
        UBI["Ubidots Cloud<br>Broker y Motor IoT"]
    end

    subgraph DASH_BOX ["Dashboard Global (Ubidots Cloud)"]
        DASH["Paneles, Métricas<br>y Control Remoto"]
    end

    %% Flujos de interconexión
    SENS -->|Adquisición sensorial| ESP
    US_LOC <-->|HTTP WLAN y Observación| ESP
    ESP -- "MQTT telemetría" --> MOSQ
    GW -.->|"MQTT (ACK / Control)"| ESP
    GW -- "MQTT telemetría" --> UBI
    UBI <--> DASH_BOX
    US_CLD <-->|Supervisión remota| DASH_BOX
```

*Topología de hardware y flujo de datos basada en la arquitectura de borde, gateway perimetral y nube global.*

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

---

## 5. División de carga computacional y *edge computing*

El ESP32 opera bajo un principio estricto de **no bloqueo** y delega la carga pesada al gateway:

- **Captura ultrasónica por ISR:** el pulso `ECHO` se mide con una interrupción por flanco `CHANGE` en memoria `IRAM_ATTR`, marcando el tiempo con `micros()` sin congelar la CPU.
- **Cálculo de fusión:** con las lecturas adquiridas por el planificador `millis()`, el nodo computa el índice de riesgo fuera de la interrupción.
- **Dashboard WLAN local:** `server.handleClient()` atiende a los clientes HTTP en paralelo.
- **Publicación MQTT:** un payload JSON se envía con `mqttClient.loop()` a la Raspberry Pi.

El almacenamiento a largo plazo (SQLite) y el ruteo TLS hacia Internet (Ubidots / Gemini API) ocurren exclusivamente en la Raspberry Pi, liberando al ESP32 de tareas bloqueantes de I/O y red.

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

### 6.2 Derivación de los pesos del bloque ambiental (NASA POWER + FAO-56 Penman-Monteith)

Los pesos internos del bloque ambiental no son arbitrarios. Se derivaron de un análisis de sensibilidad local sobre **26 años de datos diarios de NASA POWER** para **Chía, Cundinamarca** (agosto, 2000–2025), usando la evapotranspiración de referencia **FAO-56 Penman-Monteith**.

**Fuente de datos.** Serie diaria histórica de NASA POWER para las coordenadas de Chía (`Lat 4.86, Lon -74.06`, elevación reportada `2 476 m s. n. m.`) durante el mes de agosto entre 2000 y 2025 ($n = 806$ días).

**Modelo físico base.** Con esos 806 días se calculó la evapotranspiración de referencia $ET_0$ diaria en mm/día con la ecuación estándar FAO-56 Penman-Monteith:

$$
ET_0 = \frac{0.408\\,\Delta\\,(R_n - G) + \gamma\\,\frac{900}{T + 273}\\,u_2\\,(e_s - e_a)}{\Delta + \gamma\\,(1 + 0.34\\,u_2)}
$$

Donde $\Delta$ es la pendiente de la curva de presión de vapor, $R_n$ la radiación neta, $G$ el flujo de calor del suelo, $\gamma$ la constante psicrométrica, $T$ la temperatura media del aire, $u_2$ la velocidad del viento a 2 m, $e_s$ la presión de vapor de saturación y $e_a$ la presión de vapor actual.
**Cálculo de variación típica local ($IQR$).** Para no usar umbrales arbitrarios de otra ciudad, se calculó el rango intercuartílico ($IQR = Q_{75} - Q_{25}$) de cada variable en Chía durante agosto.

**Análisis de sensibilidad perturbada ($\Delta ET_0$).** Se perturbó una variable a la vez en $\pm IQR$ sobre los 806 días, manteniendo las demás fijas, y se midió cuánto cambiaba en promedio la $ET_0$:

$$
\text{Sensibilidad}_i = \text{Promedio}\left(\frac{\left|ET_0(x_i + IQR_i) - ET_0(x_i - IQR_i)\right|}{2}\right)
$$

**Normalización a suma 1.0 (100 %).** Al dividir cada sensibilidad entre la suma total de sensibilidades ($0.41098 + 0.08131 + 0.05644 + 0.00116 = 0.54989$ mm/día), nacen los pesos del firmware:

| Variable en el `.ino` | Variable física (NASA POWER) | Cuartiles en Chía ($Q_{25}$ – $Q_{75}$) | Variación local ($IQR$) | Impacto medio en $ET_0$ (mm/día) | Peso final |
| :--- | :--- | :--- | :--- | :---: | :---: |
| `factorLuz` (`LDR`) | Radiación solar | ADC 3500 a 600 (proxy) | $3.52\ \text{MJ/m}^2\text{/d}$ | $0.41098$ | **$0.7474$ (74.74 %)** |
| `factorTemperatura` (`DHT11`) | Temperatura del aire | $12.38$ – $13.43\ ^\circ\text{C}$ | $1.05\ ^\circ\text{C}$ | $0.08131$ | **$0.1479$ (14.79 %)** |
| `factorAireSeco` (`DHT11`) | Humedad relativa (invertida) | $83.89$ – $87.34\ \%$ | $3.45$ pts % | $0.05644$ | **$0.1026$ (10.26 %)** |
| `factorPresionBaja` (`BMP180`) | Presión barométrica | $758.8$ – $759.8\ \text{hPa}$ | $1.0\ \text{hPa}$ ($0.10\ \text{kPa}$) | $0.00116$ | **$0.0021$ (0.21 %)** |

**Normalización por factor (escala adimensional $[0, 1]$).** En `calcularIndiceEvaporacionRelativo()` cada sensor se lleva a $[0, 1]$ con `constrain(..., 0.0f, 1.0f)` usando los cuartiles de Chía:

- **Luz relativa (`factorLuz`, 74.74 %):** el `LDR` promedia 20 muestras ADC con filtro exponencial (`FACTOR_SUAVIZADO_LUZ = 0.15`). Como a mayor luz el ADC baja, se interpola entre `ADC_LUZ_OSCURO = 3500` (0 %) y `ADC_LUZ_CLARA = 600` (100 %):

$$
\text{factorLuz} = \text{constrain}\left(\frac{\text{adc} - 3500}{600 - 3500},\ 0,\ 1\right)
$$

El `LDR` no es un piranómetro en W/m²; es un *proxy* de exposición luminosa relativa al que se le asigna el peso de sensibilidad radiativa de Chía.

- **Temperatura (`factorTemperatura`, 14.79 %):** se normaliza entre el percentil 25 y el 75 de Chía:

$$
\text{factorTemperatura} = \text{constrain}\left(\frac{T - 12.38}{13.43 - 12.38},\ 0,\ 1\right)
$$

- **Aire seco (`factorAireSeco`, 10.26 %):** la humedad alta frena la evaporación y el aire seco la acelera, por lo que la fórmula invierte el sentido restando desde $Q_{75}$ (87.34 %) hacia $Q_{25}$ (83.89 %):

$$
\text{factorAireSeco} = \text{constrain}\left(\frac{87.34 - HR}{87.34 - 83.89},\ 0,\ 1\right)
$$

- **Presión baja (`factorPresionBaja`, 0.21 %):** se incluye porque el enunciado exige el barómetro `BMP180` y porque interviene en la constante psicrométrica ($\gamma$) de Penman-Monteith, pero con peso casi nulo para no distorsionar la alerta:

$$
\text{factorPresionBaja} = \text{constrain}\left(\frac{759.8 - P}{759.8 - 758.8},\ 0,\ 1\right)
$$

**Índice ambiental final (escala 0–100 %):**

$$
\text{Indice Ambiental} = 100 \times (0.7474 \cdot F_{\text{luz}} + 0.1479 \cdot F_{\text{temp}} + 0.1026 \cdot F_{\text{seco}} + 0.0021 \cdot F_{\text{pres}})
$$

### 6.3 Prioridad de nivel y dos cortes de firmware

El proyecto evolucionó entre dos arquitecturas de decisión que conviene distinguir:

| Característica | Corte 1 (firmware `.ino` adjunto) | Corte 2/3 (diseño de fusión 80/20) |
| :--- | :--- | :--- |
| **Evaluación del nivel (`HC-SR04`)** | Prioridad booleana: si `Dist ≥ 15.0 cm` (histéresis `0.5 cm`, rearme en `14.5 cm`) → `ESTADO_ROJO` | Continuo 0–100 %: $R_{\text{nivel}} = 100 \cdot (Dist - 5.0)/(15.0 - 5.0)$; pondera el 80 % |
| **Evaluación del ambiente** | Si el nivel no es crítico y `indiceEvaporacion ≥ 70 %` → `ESTADO_AMARILLO` (amarillo/naranja, sin buzzer) | Pondera el 20 % restante: $\text{Riesgo} = 0.80 \cdot R_{\text{nivel}} + 0.20 \cdot \text{Indice Ambiental}$; alarma en ≥ 70 %, histéresis en 65 % |
| **Justificación del 80/20** | No aplica (jerarquía directa: nivel crítico mata a alerta ambiental) | Criterio de diseño ingenieril: la cantidad real de agua pesa 4:1 frente a la demanda evaporativa del aire |

La regla operativa del firmware combina el bloque ambiental con el nivel del tanque en la proporción 80/20: 80 % nivel y 20 % ambiente. El detalle de la implementación se desarrolla en [05 · Software y Red](05-software-y-red).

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

| Estándar / buena práctica | Qué gobierna en WMS | Evidencia |
| :--- | :--- | :--- |
| **IEEE 29148** (ingeniería de requisitos) | Formalización de RF/RNF con identificador y criterio verificable, trazabilidad requisito → prueba → evidencia. | [01 · Contexto y Requisitos](01-contexto-y-requisitos) |
| **IEEE 1016** (descripción de diseño de software) | Estructura de esta wiki: arquitectura, módulos, interfaces y datos. | Toda la wiki |
| **MQTT 3.1.1 (OASIS)** | Contrato de telemetría y control entre las cuatro capas; tópicos jerárquicos `wms/<zona>/<nodo>/#`. | [05 · Software y Red](05-software-y-red) |
| **JSON (RFC 8259)** | Payload de telemetría y salida estructurada del módulo de IA. | [05](05-software-y-red) · [06](06-modulo-ia) |
| **HTTP/1.1 + Basic Auth (RFC 7617)** | Tablero local embebido con acceso restringido. | [05 · Software y Red](05-software-y-red) |
| **SQL (SQLite)** | Persistencia relacional y cola *store-and-forward*. | [05 · Software y Red](05-software-y-red) |
| **SemVer + Git** | Versionado del firmware y trazabilidad de cambios. | Repositorio del proyecto |
| **Principio de mínima exposición** | Credenciales fuera del código; tokens restringidos por rol (RBAC). | [05 · Software y Red](05-software-y-red) |
| **FAO-56 Penman-Monteith** | Cálculo de $ET_0$ para derivar los pesos ambientales. | Sección 6.2 de esta página |
| **NASA POWER** | Serie climática 2000–2025 para Chía, base del análisis de sensibilidad. | Sección 6.2 de esta página |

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

**Sostenibilidad:** venta/arriendo del nodo, soporte y calibración, y panel de analítica para la autoridad. El modelo debe validarse con costos reales.

Para el detalle económico (costo unitario del prototipo, precio objetivo, clientes piloto y modelo de ingresos por suscripción vs. venta) se recomienda crear una página dedicada, por ejemplo `12-modelo-de-negocio.md`, manteniendo aquí el resumen B2G.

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

**Navegación:** [← 02 · Equipo y Roles](02-equipo-y-roles) · [Inicio](Home) · [04 · Hardware y Esquemáticos →](04-hardware)