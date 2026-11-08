# 01 · Contexto y Requisitos

**Del prototipo aislado al ecosistema IoT de cuatro niveles.** Este módulo diagnostica la crisis hídrica de la Sabana Centro, formaliza la pregunta guía oficial del reto y documenta la matriz de requisitos y restricciones que gobierna el diseño del Water Monitoring System (WMS).

---

## Contexto Ambiental: La Crisis Hídrica en Sabana Centro (2026)

El Fenómeno de El Niño 2026 ha tensionado de forma severa el balance hídrico de la Sabana Centro de Cundinamarca. Situada entre **2 476 y 2 600 m s. n. m.**, con presiones atmosféricas típicas de **740–761 hPa** e índices UV extremos superiores a **11**, estas condiciones de altiplano aceleran el déficit de presión de vapor y la **evaporación potencial** en los cuerpos de agua superficiales. Según el IDEAM [1] y la Corporación Autónoma Regional (CAR) [2], **20 municipios de la región se encuentran en riesgo extremo** de desabastecimiento.

El problema de fondo no es únicamente la escasez, sino la **ausencia de instrumentación densa y asequible** que permita observar el recurso en tiempo real. Las autoridades han tipificado **16 escenarios de riesgo crítico** agravados por la sobredemanda agroindustrial [3], lo que exige un monitoreo hidrometeorológico distribuido y continuo como ordena el Plan de Contingencia regional (UAEGRD) [4].

> **Nota técnica:** Un descenso del nivel puede deberse a consumo programado o a una anomalía hidrometeorológica real. Solo la **fusión multivariable** de las señales clave (nivel hídrico, radiación solar relativa, temperatura, humedad relativa y presión atmosférica) junto con la estimación de evaporación potencial permite discriminar ambos escenarios y evitar falsas alarmas.

### Impactos Críticos Territoriales

| Categoría | Indicador / Magnitud | Fuente / Justificación |
|---|---|---|
| **Municipios en riesgo extremo** | 20 municipios con desabastecimiento proyectado | CAR Cundinamarca [2] |
| **Escenarios críticos** | 16 escenarios de riesgo hídrico severo + sobredemanda agroindustrial en Sabana Centro | CAR / Infobae [3] |
| **Déficit de precipitación** | Reducción de recarga en cuencas altas | Minambiente / IDEAM [1] |
| **Altitud y presión** | 2 476–2 600 m s. n. m. · 740–761.1 hPa | Incremento del déficit de presión de vapor. Datos: NASA POWER [4] |
| **Radiación solar** | 12.4–24.3 MJ/m²/día (UV > 11) | Acelera pérdida hídrica en reservorios abiertos (proxy: sensor LDR). |
| **Brecha de instrumentación** | Mediciones manuales y datos rezagados | Impide la gestión preventiva. Plan de Contingencia [4] |

---

## Pregunta Guía del Reto (Texto Oficial)

> **¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local y global a las autoridades locales de manera efectiva?**

Para responder a este requerimiento, el diseño de WMS descompone la pregunta en tres ejes funcionales verificables:

| Eje de la Pregunta Guía | Requerimiento Derivado en WMS |
|---|---|
| **1. Adquisición continua** | Medición no bloqueante en tiempo real de nivel (`HC-SR04`), clima (`DHT11`, `BMP180`), radiación relativa (`LDR`) y cálculo de **evaporación potencial**. |
| **2. Fusión y persistencia** | Combinación multivariable para alertas sin falsos positivos, respaldada localmente en **SQLite** vía **MQTT**. |
| **3. Alerta e inteligencia** | Notificación *in situ* (LCD, RGB, buzzer), doble tablero autenticado (WLAN local + Ubidots) y orquestación hacia **Gemini API**. |

---

## Matriz de Requisitos del Sistema

### Requisitos Funcionales (RF)
| ID | Nombre | Descripción Técnica Verificable |
|---|---|---|
| **RF-01** | Adquisición por ISR | Lectura concurrente de HC-SR04 (ISR de flanco `CHANGE` + `millis()`), clima y radiación. Criterio: CPU no bloqueada. |
| **RF-02** | Fusión sensorial y ETP | Estimación de evaporación potencial (modelo Rohwer/Dalton) y cálculo de índice de riesgo (80% nivel + 20% ambiente). |
| **RF-03** | Alarma física *in situ* | Activación local de `LCD`, `LED RGB` y `buzzer` ante umbrales críticos, independiente de conexión WAN. |
| **RF-04** | Servidor web embebido | Tablero HTTP servido por ESP32 en modo STA (conectado a WLAN autorizada) con respaldo AP. |
| **RF-05** | Ingesta MQTT local | Publicación de telemetría hacia broker Mosquitto en Gateway RPi. |
| **RF-06** | Persistencia perimetral | Almacenamiento local obligatorio en base de datos SQLite en el Gateway. |
| **RF-07** | Telemetría MQTT a nube | Retransmisión hacia plataforma Ubidots para consulta remota global. |
| **RF-08** | Silenciado remoto (ACK) | Desactivación de alarmas desde tablero local HTTP y global MQTT (`wms/cmd/actuator/ack`) con confirmación. |
| **RF-09** | Módulo de IA | Orquestación desde Gateway hacia Gemini API para pronóstico y detección de anomalías. |

### Requisitos No Funcionales (RNF)
| ID | Atributo | Criterio de Calidad e Implementación |
|---|---|---|
| **RNF-01** | Rendimiento | Ejecución libre de `delay()` bloqueantes. Latencia de borde a gateway $< 2\text{ s}$. |
| **RNF-02** | Resiliencia (*Offline-First*) | Operación local, alarma y persistencia en cola SQLite ininterrumpidas ante caída de red. |
| **RNF-03** | Seguridad | `HTTP Basic Auth` en ESP32, credenciales y ACL en Mosquitto, API Tokens y RBAC en Ubidots. |
| **RNF-04** | Costo | Uso de sensores COTS acoplados al ESP32 para maximizar accesibilidad económica. |
| **RNF-05** | Escalabilidad | Árbol de tópicos MQTT jerárquico (`wms/<nodo_id>/#`) para soportar despliegue multi-nodo sin rediseño. |
| **RNF-06** | Mantenibilidad | Arquitectura modular desacoplada en 4 capas (Borde, Gateway, Nube, IA). |

---

## Restricciones de Diseño Identificadas

| Tipo | Restricción Oficial Identificada | Decisión de Diseño en WMS |
|---|---|---|
| **Técnicas** | Límite de cómputo en ESP32, niveles 5 V vs 3.3 V y WAN intermitente. | Planificador por `millis()`, adaptador de nivel / divisor de tensión y persistencia SQLite. |
| **Económicas** | Presupuesto universitario acotado. | Reutilización de hardware base (Corte 2) y modelos virtuales de ETP en lugar de sensores caros. |
| **Ambientales** | Intemperie, humedad y variaciones térmicas. | Encapsulado compacto estanco protegiendo la electrónica del contacto directo con el agua. |
| **Temporales** | Fechas fijas del Challenge #3 (9–10 nov 2026). | Desarrollo concurrente modular separando Borde, Broker y Cloud. |
| **Escalabilidad** | Adición de nuevos sensores/nodos. | Tópicos MQTT dinámicos y BD relacional. |
| **Regulatorias** | Banda libre y control de acceso estricto. | Operación ISM 2.4 GHz y autenticación multicapa (Basic Auth, ACL, Token). |

---

## Principios de Ingeniería y Adquisición No Bloqueante

Cualquier llamada bloqueante como `pulseIn()`, `delay()` o lectura sincrónica sin timeout congela el bucle principal del ESP32, arriesgando la estabilidad del servidor HTTP y la pila Wi-Fi. WMS previene esto mediante **concurrencia determinista**:

1. **Captura por Interrupción de Hardware (`ISR` en `IRAM`):** Interrupción por flanco `CHANGE` sobre el pin `ECHO` del ultrasónico. Declarada con atributo `IRAM_ATTR` para ejecutar desde RAM interna (evita el *Guru Meditation Error* durante el uso de Wi-Fi/Flash). Usa variables compartidas `volatile` y la función `micros()`, delegando el cálculo de distancia y el timeout de eco perdido (35 ms) al hilo principal.
2. **Planificador Cooperativo por `millis()`:** Segmenta la atención de subsistemas en ventanas temporales:
   - Clima (DHT11/BMP180/LDR): Cada 1 000 – 2 000 ms.
   - Refresco UI (LCD/Botón): Cada 250 ms (incluye *debounce*).
   - Red y Conectividad: `server.handleClient()` continuo y `mqttClient.loop()` no bloqueante.

### Respaldo Estadístico: Estudio ACP Exploratorio vs. Regla Operativa de Firmware

Es crucial distinguir el estudio estadístico regional de variabilidad hidrometeorológica frente a la regla operativa programada en el firmware (ESP32) para disparo de alarmas locales. Ambas perspectivas están documentadas numéricamente:

| Concepto | Fundamento Técnico |
|---|---|
| **Estudio ACP Regional** (Neusa + NASA POWER, n=31) | Descomposición L1 de PC1 sobre datos históricos: **17.34 % nivel simulado / 82.66 % ambiente**. PC1 explica el **45.27 %** de la varianza total a escala mensual y regional (alta covarianza climática). |
| **Regla Operativa de Firmware (ESP32)** | Ponderación de estado local: **80 % nivel / 20 % ambiente** (Umbral 70 %, Histéresis 65 %). |
| **Justificación de la Discrepancia** | El ACP es un índice descriptivo de tendencia hídrica regional. La regla operativa del ESP32 prioriza intencionalmente el nivel del tanque local para garantizar alertas inmediatas ante extracciones bruscas, independientemente de la estacionalidad climática. |

---
**Navegación:** [← Inicio (Home)](Home) | [02 · Equipo y Roles →](02-Equipo-y-Roles)