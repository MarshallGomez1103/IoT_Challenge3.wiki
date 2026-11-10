# 03 · Solución y Arquitectura

![Módulo 03/12](https://img.shields.io/badge/Módulo%20Wiki-03%2F12-0ea5e9?style=for-the-badge)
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
        A3["Fusión multiplicativa\nIEC/ISO 31010 + FAO-56"]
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

## 6. Criterios de diseño y modelo de riesgo (OMS PSA + IEC/ISO 31010 + FAO-56)

### 6.1 Fundamento conceptual y marco normativo internacional

En las primeras etapas de análisis se evaluó un modelo aditivo lineal ($R = 0.80 \cdot R_{\text{nivel}} + 0.20 \cdot R_{\text{ambiente}}$ o esquemas $50/50$). Sin embargo, la suma lineal adolece de una inconsistencia física insalvable: **trata el estado de inventario y la tasa de pérdida como variables independientes que suman riesgo por separado.**

* **El problema del falso positivo en tanque lleno:** Si el reservorio se encuentra colmado al 100 % ($R_{\text{nivel}} = 0.0$), pero se registra un mediodía despejado con alta radiación y aire seco en Chía ($R_{\text{ambiente}} = 1.0$), una suma lineal arrojaría un $20\ \%$ (o $50\ \%$) de riesgo total. Es físicamente inadmisible activar alertas de desabastecimiento cuando la reserva está intacta y colmada.
* **El estándar de la OMS (Planes de Seguridad del Agua - PSA):** La [Organización Mundial de la Salud (OMS / WHO)](https://www.who.int/publications/i/item/9789241562638), en su *Water Safety Plan Manual*, establece que la priorización de eventos de riesgo hídrico en sistemas de agua se formula como el producto entre la gravedad intrínseca del peligro y su frecuencia o condiciones de exposición:

$$
\text{Riesgo Hídrico} = \text{Severidad (Gravedad)} \times \text{Exposición (Agravante)}
$$

* **La norma IEC/ISO 31010 y el Análisis AMFE (FMEA):** Para el diseño de sistemas de monitoreo y hardware electrónico, la norma [IEC/ISO 31010:2019 (Técnicas de evaluación del riesgo)](https://www.iso.org/standard/72140.html) respalda el Análisis de Modo de Fallo y Efectos (**AMFE / FMEA**). En este método, el Número de Prioridad de Riesgo (NPR) se compone de forma estrictamente multiplicativa ($\text{NPR} = \text{Severidad} \times \text{Ocurrencia} \times \text{Detección}$), garantizando que las condiciones operacionales o ambientales actúen como amplificadores y no como sumandos desconectados.
* **Marco de Riesgo Hidrometeorológico (UNDRR / BID WASH):** En la ingeniería de recursos hídricos y reducción de desastres ([UNDRR - Marco de Sendai](https://www.undrr.org/terminology/risk)), el riesgo ambiental se define mediante la ecuación canónica:

$$
\text{Riesgo} = \text{Amenaza} \times \text{Vulnerabilidad} \times \text{Exposición}
$$

Donde la **Amenaza** mapea a la **Severidad Base ($S_{\text{nivel}}$)** (disponibilidad física del agua medida por el sensor ultrasónico `HC-SR04`), y la **Exposición/Vulnerabilidad** mapea al **Factor Climático Agravante ($F_{\text{clima}}$)** (la demanda evaporativa de la atmósfera calculada con **FAO-56 Penman-Monteith**). El clima actúa como un acelerador cinético de la pérdida del recurso: si hay agua de sobra, el acelerador no genera riesgo; si el nivel desciende, el clima adelanta la alerta para habilitar una respuesta preventiva oportuna.

---

### 6.2 Formulación matemática del modelo multiplicativo

El modelo implementado opera en tres etapas deterministas:

#### 1. Severidad Base del Nivel ($S_{\text{nivel}}$)
Mapea la distancia $d$ medida por el sensor ultrasónico `HC-SR04` (en cm) a una escala adimensional $[0.0, 1.0]$:

$$
S_{\text{nivel}} = \text{constrain}\left(\frac{d - d_{\text{lleno}}}{d_{\text{vacío}} - d_{\text{lleno}}},\ 0.0,\ 1.0\right)
$$

Con los parámetros de calibración del prototipo ($d_{\text{lleno}} = 5.0\ \text{cm}$ y $d_{\text{vacío}} = 15.0\ \text{cm}$):
- Si $d \le 5.0\ \text{cm}$ (tanque lleno): $S_{\text{nivel}} = 0.0$ (severidad nula).
- Si $d = 10.0\ \text{cm}$ (mitad de capacidad): $S_{\text{nivel}} = 0.5$ (severidad media).
- Si $d \ge 15.0\ \text{cm}$ (tanque vacío): $S_{\text{nivel}} = 1.0$ (severidad crítica).

#### 2. Factor Climático Agravante ($F_{\text{clima}}$)
Consolida las variables meteorológicas en un índice adimensional $[0.0, 1.0]$ ponderado al 100 % por el análisis de sensibilidad de FAO-56 Penman-Monteith:

$$
F_{\text{clima}} = 0.7474 \cdot F_{\text{luz}} + 0.1479 \cdot F_{\text{temp}} + 0.1026 \cdot F_{\text{aireSeco}} + 0.0021 \cdot F_{\text{presionBaja}}
$$

#### 3. Ecuación Maestra de Fusión Multiplicativa (IEC/ISO 31010 & OMS PSA)
El riesgo total escala la severidad base según el forzamiento evaporativo:

$$
R_{\text{total}} = \min\Big(1.0,\ S_{\text{nivel}} \cdot \big(1 + \alpha \cdot F_{\text{clima}}\big)\Big)
$$

Donde $\alpha = 0.25$ representa una ganancia máxima de amplificación ambiental del $25\ \%$:
- **Clima neutro o húmedo ($F_{\text{clima}} = 0.0$):** el multiplicador es $(1 + 0.25 \cdot 0) = 1.00$. El sistema refleja exactamente la fracción de agua faltante ($R_{\text{total}} = S_{\text{nivel}}$).
- **Clima abrasador de sequía ($F_{\text{clima}} = 1.0$):** el multiplicador asciende a $1.25$. El riesgo se castiga un $25\ \%$ adicional debido a la acelerada tasa de evaporación.
- **Tanque lleno ($S_{\text{nivel}} = 0.0$):** $0.0 \times 1.25 = 0.0$. **Ausencia absoluta de falsas alarmas.**

La deducción cuantitativa del parámetro $\alpha$, la sensibilidad física según la fracción evaporativa y la justificación de ingeniería de este umbral conservativo se detallan en la [Sección 6.4](#64-deduccion-y-calculo-del-parametro-de-amplificacion-climatica-alpha).

---

### 6.3 Derivación de los pesos del bloque ambiental (NASA POWER + FAO-56 Penman-Monteith)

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

| Variable en el `.ino` | Variable física (NASA POWER) | Cuartiles en Chía ($Q_{25}$ – $Q_{75}$) | Variación local ($IQR$) | Impacto medio en $ET_0$ (mm/día) | Peso relativo ($w_i$) |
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

---

### 6.4 Deducción y cálculo del parámetro de amplificación climática ($\alpha$)

El parámetro de ganancia ambiental $\alpha$ modela la sensibilidad del riesgo frente a condiciones meteorológicas que aceleran el agotamiento hídrico. Su formulación matemática y su calibración en el sistema se derivan del análisis agroclimático de series históricas y criterios preventivos de ingeniería:

#### 1. Formulación analítica
A partir de la evapotranspiración de referencia ($ET_0$) obtenida bajo el estándar internacional [FAO-56 Penman-Monteith](https://www.fao.org/land-water/resources/tools/software/eto-calculator/en), el incremento relativo del forzamiento atmosférico entre un régimen climático típico y un régimen de estrés severo se define como:

$$
\alpha = \phi \cdot \frac{ET_{0,\text{extremo}} - ET_{0,\text{típico}}}{ET_{0,\text{típico}}}
$$

Donde:
- $ET_{0,\text{típico}}$ representa la mediana de evapotranspiración diaria en el periodo de observación.
- $ET_{0,\text{extremo}}$ corresponde al percentil 90 ($P_{90}$) de evapotranspiración diaria bajo condiciones de forzamiento radiativo y térmico elevado.
- $\phi$ es la fracción de acoplamiento físico o proporción de la tasa de pérdida del reservorio atribuible a evaporación superficial directa en comparación con otros consumos o pérdidas hidráulicas.

#### 2. Reconstrucción con serie histórica de NASA POWER (Chía, 2000–2025)
Se procesó una serie de **806 días** correspondientes al mes de agosto entre los años 2000 y 2025 para el municipio de Chía, Cundinamarca (coordenadas $4.86^\circ\text{ N}$, $-74.06^\circ\text{ W}$, elevación base de $2\,476\text{ m s. n. m.}$), a partir de registros meteorológicos diarios de la [API de NASA POWER](https://power.larc.nasa.gov/docs/services/api/temporal/daily/):

- **Mediana histórica de $ET_0$ ($ET_{0,\text{típico}}$):** $2.711\text{ mm/día}$.
- **Percentil 90 de $ET_0$ ($ET_{0,\text{extremo}}$):** $3.161\text{ mm/día}$.
- **Incremento relativo de evapotranspiración:** $+16.61\ \%$ ($\frac{3.161 - 2.711}{2.711} \approx 0.1661$).
- **Parámetros de contorno empleados:** Elevación de $2\,476\text{ m s. n. m.}$, presión de vapor real deducida mediante humedad relativa media diaria y límites físicos de transmitancia atmosférica relativa $R_s / R_{so} \in [0.3, 1.0]$.

#### 3. Análisis de sensibilidad según la fracción evaporativa ($\phi$)
Dado que la fracción $\phi$ varía según el régimen operativo y el patrón de consumo del reservorio, se evaluó la respuesta de $\alpha$ en tres escenarios de acoplamiento:

| Fracción supuesta ($\phi$) | Parámetro $\alpha$ estimado | Régimen hidrodinámico asociado |
| :---: | :---: | :--- |
| $0.6$ | $0.100$ ($10.0\ \%$) | Régimen con alta tasa de extracción o recambio dinámico continuo. |
| $0.8$ | $0.133$ ($13.3\ \%$) | Régimen balanceado de almacenamiento pasivo sin consumo intensivo continuo. |
| $1.0$ | $0.166$ ($16.6\ \%$) | Régimen estanco; el agotamiento hídrico depende exclusivamente de evaporación superficial. |

Con una suposición representativa de $\phi = 0.8$, el valor empírico derivado es $\alpha \approx 0.133$.

#### 4. Justificación de ingeniería para el valor de diseño ($\alpha = 0.25$)
El modelo FAO-56 Penman-Monteith calcula la evapotranspiración sobre una superficie vegetal viva de pasto de referencia (12 cm de altura, activamente regado y con resistencia de cubierta vegetal fija de $70\text{ s/m}$). En reservorios reales de almacenamiento agrícola en Sabana Centro (tanques cilíndricos de polietileno o reservorios abiertos de geomembrana expuestos a radiación directa), existen diferencias termodinámicas fundamentales:
1. **Convección térmica perimetral:** Las paredes plásticas oscuras absorben radiación solar y transmiten calor directamente a la columna de agua, elevando su temperatura por encima de la del pasto sombreado.
2. **Superficie libre de evaporación:** El agua libre no posee resistencia estomática; cualquier gradiente higrométrico y de viento incrementa la tasa de escape de vapor a régimen potencial.
3. **Criterio de diseño preventivo y factor de seguridad:** En sistemas de alerta temprana para protección comunitaria frente a sequías (OMS PSA e IEC/ISO 31010), subestimar la evaporación retrasaría el disparo de la alarma preventiva (Tipo 2 al $70\ \%$). Establecer $\alpha = 0.25$ ($25\ \%$) en el firmware no constituye un dato medido de pasto de referencia, sino un **criterio de diseño de ingeniería conservativo** que asegura la anticipación oportuna de la alerta ante olas de calor y días despejados en Sabana Centro.

Los archivos técnicos de soporte (`calcular_alpha.py`, `et0_chia_agosto_reconstruido.csv` y `nasa_power_chia_2000_2025.json`) se encuentran inventariados en [12 · Anexos y Referencias](12-anexos).

---

### 6.5 Matriz de validación operativa (5 casos de estudio)

Para comprobar la robustez del modelo multiplicativo frente a la histéresis y los umbrales de decisión, se presentan cinco escenarios operativos en Sabana Centro:

| Escenario | Distancia ($d$) | Severidad $S_{\text{nivel}}$ | Condición meteorológica | $F_{\text{clima}}$ | Multiplicador | $R_{\text{total}}$ | Estado de alarma y justificación |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **1. Lleno + Calor extremo** | $5.0\ \text{cm}$ | $0.00$ | Radiación solar UV > 11, calor seco | $1.00$ | $1.25$ | **$0.0\ \%$** | **Normal (Verde).** Ausencia de falsas alarmas; la reserva está completa. |
| **2. Mitad + Día frío** | $10.0\ \text{cm}$ | $0.50$ | Frío, lluvia, alta humedad relativa | $0.00$ | $1.00$ | **$50.0\ \%$** | **Normal (Verde).** Refleja exactamente la mitad de capacidad ($< 70\ \%$). |
| **3. Mitad + Ola de calor** | $10.0\ \text{cm}$ | $0.50$ | Despejado, $21\ ^\circ\text{C}$, baja humedad | $1.00$ | $1.25$ | **$62.5\ \%$** | **Atención preventiva.** Riesgo amplificado por tasa de evaporación crítica. |
| **4. Bajo + Clima moderado** | $12.0\ \text{cm}$ | $0.70$ | Día promedio de Sabana Centro | $0.50$ | $1.125$ | **$78.8\ \%$** | **Alarma Tipo 2 (Amarillo).** Cruza el umbral de disparo del $70\ \%$. |
| **5. Crítico + Sol abrasador** | $13.5\ \text{cm}$ | $0.85$ | Radiación extrema y sequía severa | $1.00$ | $1.25$ | **$100.0\ \%$** | **Alarma Tipo 1 (Rojo + Buzzer).** Emergencia crítica ($> 85\ \%$). |

**Umbrales de decisión e histéresis:**
- **Alarma Tipo 2 (Preventiva):** $R_{\text{total}} \ge 70\ \%$ (LED amarillo, notificación MQTT).
- **Alarma Tipo 1 (Crítica):** $R_{\text{total}} > 85\ \%$ (LED rojo, buzzer continuo, telemetría prioritaria).
- **Histéresis de rearme:** $R_{\text{total}} \le 65\ \%$ (evita conmutaciones espurias del buzzer ante fluctuaciones de oleaje o ruido sensorial).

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
| **IEC/ISO 31010** (evaluación del riesgo / AMFE) | Modelo cuantitativo multiplicativo: severidad base del sensor escalada por factores agravantes del entorno. | Sección 6 de esta página |
| **OMS PSA** (Planes de Seguridad del Agua) | Priorización de riesgo hídrico mediante el producto de severidad física y condiciones de exposición. | Sección 6 de esta página |
| **UNDRR** (Marco de Sendai / Riesgo Ambiental) | Formulación canónica de riesgo hidrometeorológico: $\text{Amenaza} \times \text{Vulnerabilidad/Exposición}$. | Sección 6 de esta página |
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

Para el desglose económico exhaustivo, la estructura de costos (CAPEX/OPEX), el esquema de monetización B2G y la proyección financiera, consultar [09 · Modelo de Negocio](09-modelo-de-negocio).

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