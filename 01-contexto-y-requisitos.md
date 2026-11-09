# 01 · Contexto y Requisitos

![Módulo 01/11](https://img.shields.io/badge/Módulo%20Wiki-01%2F11-0ea5e9?style=for-the-badge)
![Dominio: Contexto y Requisitos](https://img.shields.io/badge/Dominio-Contexto%20y%20Requisitos-6366f1?style=for-the-badge)

**Propósito:** justificar el problema, formalizar la pregunta guía y convertirla en requisitos verificables y restricciones de diseño que gobiernan todo el proyecto.

---

## 1. Contexto ambiental: la crisis hídrica de Sabana Centro (2026)

El Fenómeno de El Niño 2026 tensionó de forma severa el balance hídrico de la Sabana Centro de Cundinamarca. Situada entre **2 476 y 2 600 m s. n. m.**, con presiones atmosféricas típicas de **740–761 hPa** e índices UV extremos superiores a **11**, estas condiciones de altiplano aceleran el déficit de presión de vapor y la **evaporación potencial** de los cuerpos de agua superficiales. Según el IDEAM [1](https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/) y la CAR [2](https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/), **20 municipios de la región se encuentran en riesgo extremo** de desabastecimiento.

El problema de fondo no es únicamente la escasez, sino la **ausencia de instrumentación densa y asequible** que permita observar el recurso en tiempo real. Las autoridades tipificaron **16 escenarios de riesgo crítico** agravados por la sobredemanda agroindustrial [3](https://www.infobae.com/colombia/2026/07/08/fenomeno-del-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/), lo que exige monitoreo hidrometeorológico distribuido y continuo como ordena el Plan de Contingencia regional (UAEGRD) [4](https://www.cundinamarca.gov.co/wcm/connect/107cf680-7a33-47d6-8f65-0d534e1de1e2/PLAN+DE+CONTINGENCIA+FEN%C3%93MENO+EL+NI%C3%91O.pdf?MOD=AJPERES&CONVERT_TO=url&CACHEID=ROOTWORKSPACE-107cf680-7a33-47d6-8f65-0d534e1de1e2-pV1Ji5v).

Un descenso del nivel puede deberse a consumo programado o a una anomalía hidrometeorológica real. La **fusión multivariable** de nivel, radiación solar relativa, temperatura, humedad y presión, junto con la estimación de evaporación potencial, permite discriminar ambos escenarios y reducir falsas alarmas.

### Impactos críticos territoriales

| Categoría | Indicador / magnitud | Fuente / justificación |
| :--- | :--- | :--- |
| **Municipios en riesgo extremo** | 20 municipios con desabastecimiento proyectado | CAR Cundinamarca [2](https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/) |
| **Escenarios críticos** | 16 escenarios de riesgo hídrico severo + sobredemanda agroindustrial | CAR / Infobae [3](https://www.infobae.com/colombia/2026/07/08/fenomeno-del-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/) |
| **Déficit de precipitación** | Reducción de recarga en cuencas altas | Minambiente / IDEAM [1](https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/) |
| **Altitud y presión** | 2 476–2 600 m s. n. m. · 740–761 hPa | Incremento del déficit de presión de vapor ([NASA POWER](https://power.larc.nasa.gov/)) |
| **Radiación solar** | 12.4–24.3 MJ/m²/día (UV > 11) | Acelera la pérdida hídrica (proxy: LDR) |
| **Brecha de instrumentación** | Mediciones manuales y datos rezagados | Impide la gestión preventiva ([Plan de Contingencia](https://www.cundinamarca.gov.co/wcm/connect/107cf680-7a33-47d6-8f65-0d534e1de1e2/PLAN+DE+CONTINGENCIA+FEN%C3%93MENO+EL+NI%C3%91O.pdf?MOD=AJPERES&CONVERT_TO=url&CACHEID=ROOTWORKSPACE-107cf680-7a33-47d6-8f65-0d534e1de1e2-pV1Ji5v)) |

---

## 2. Problema y pregunta guía

**Problema:** las autoridades de Sabana Centro no cuentan con observación continua, distribuida y de bajo costo que relacione el estado del agua con el forzamiento atmosférico, por lo que las decisiones de racionamiento y protección llegan tarde.

**Pregunta guía:**

> ¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas “in situ” y en un “tablero de control” local y global a las autoridades locales de manera efectiva?

### Descomposición de la pregunta guía

| Eje | Requerimiento derivado en WMS |
| :--- | :--- |
| **1. Adquisición continua** | Medición no bloqueante de nivel (`HC-SR04`), clima (`DHT11`, `BMP180`), radiación relativa (`LDR`) y cálculo de **evaporación potencial**. |
| **2. Fusión y persistencia** | Combinación multivariable para alertas sin falsos positivos, respaldada en **SQLite** vía **MQTT**. |
| **3. Alerta e inteligencia** | Notificación *in situ* (LCD, RGB, buzzer), doble tablero autenticado (WLAN + Ubidots) y orquestación hacia **Gemini API**. |

---

## 3. Objetivos

**Objetivo general.** Desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento de Sabana Centro (Cundinamarca), y alertar a la comunidad y a las autoridades ante niveles peligrosos de desabastecimiento o sequía.

**Objetivos específicos.**

1. Diseñar e implementar un nodo de borde (ESP32) con adquisición de nivel, variables meteorológicas y radiación, y alarmas autónomas *in situ*.
2. Configurar un gateway local (Raspberry Pi 4) con broker Mosquitto y persistencia SQLite bajo estrategia *Offline-First*.
3. Desarrollar un tablero local embebido y un tablero global en Ubidots con control bidireccional de alarmas.
4. Integrar un módulo de inteligencia artificial sobre los históricos del gateway para predicción, detección de anomalías y recomendación.
5. Documentar el diseño, la implementación y la validación en la wiki, el video y la declaración de uso de IA.

---

## 4. Requisitos funcionales (RF)

| ID | Nombre | Descripción técnica verificable |
| :--- | :--- | :--- |
| **RF-01** | Adquisición por ISR | Lectura concurrente de `HC-SR04` (ISR de flanco `CHANGE` + `micros()`), clima y radiación. Criterio: CPU no bloqueada. |
| **RF-02** | Fusión sensorial y ETP | Estimación de evaporación potencial (Rohwer/Dalton) e índice de riesgo (80 % nivel + 20 % ambiente). |
| **RF-03** | Alarma física *in situ* | Activación de `LCD`, `LED RGB` y `buzzer` ante umbrales críticos, independiente de la WAN. |
| **RF-04** | Servidor web embebido | Tablero HTTP servido por el ESP32 en modo STA (con respaldo AP) con autenticación. |
| **RF-05** | Ingesta MQTT local | Publicación de telemetría hacia el broker Mosquitto del gateway. |
| **RF-06** | Persistencia perimetral | Almacenamiento local obligatorio en SQLite antes de transmitir a la nube. |
| **RF-07** | Telemetría MQTT a la nube | Retransmisión hacia Ubidots para consulta remota global. |
| **RF-08** | Silenciado remoto (ACK) | Desactivación del buzzer desde el tablero local y desde MQTT (`wms/sabana/nodo1/alarmas/ack`) con confirmación. |
| **RF-09** | Módulo de IA | Orquestación desde el gateway hacia Gemini API para predicción, detección de anomalías y recomendación. |

---

## 5. Requisitos no funcionales (RNF)

| ID | Atributo | Criterio de calidad e implementación |
| :--- | :--- | :--- |
| **RNF-01** | Rendimiento | Ejecución libre de `delay()` bloqueantes. Latencia de borde a gateway < 2 s. |
| **RNF-02** | Resiliencia (*Offline-First*) | Operación local, alarma y persistencia en cola SQLite ininterrumpidas ante caída de red. |
| **RNF-03** | Seguridad | `HTTP Basic Auth` en el ESP32, ACL en Mosquitto, tokens y RBAC en Ubidots. |
| **RNF-04** | Costo | Sensores COTS acoplados al ESP32 para maximizar accesibilidad económica. |
| **RNF-05** | Escalabilidad | Árbol MQTT jerárquico (`wms/<zona>/<nodo>/#`) para soportar múltiples nodos sin rediseño. |
| **RNF-06** | Mantenibilidad | Arquitectura modular desacoplada en cuatro capas (Borde, Gateway, Nube, IA). |
| **RNF-07** | Usabilidad | Tablero legible en computador y teléfono, con estado actual, histórico reciente y alertas. |

---

## 6. Restricciones de diseño identificadas

| Tipo | Restricción | Decisión de diseño en WMS |
| :--- | :--- | :--- |
| **Técnicas** | Cómputo limitado en ESP32, niveles 5 V vs 3.3 V y WAN intermitente. | Planificador por `millis()`, divisor de tensión y persistencia SQLite. |
| **Económicas** | Presupuesto universitario acotado. | Reutilización de hardware base y modelos virtuales de ETP en lugar de sensores costosos. |
| **Regulatorias** | Banda libre y control de acceso estricto. | Operación ISM 2.4 GHz y autenticación multicapa (Basic Auth, ACL, token). |
| **De espacio** | Encapsulado compacto para un nodo junto al reservorio. | Carcasa compacta con electrónica separada del contacto directo con el agua. |
| **De escalabilidad** | Adición de nuevos sensores y nodos. | Tópicos MQTT dinámicos y base de datos relacional. |
| **Temporales** | Fechas fijas del Challenge #3 (9–10 nov 2026). | Desarrollo concurrente por módulos (Borde, Broker, Cloud). |
| **Ambientales** | Intemperie, humedad y variaciones térmicas. | Encapsulado estanco; migración futura a IP65/IP67. |

---

## 7. Trazabilidad requisito → prueba → evidencia

| Requisito | Caso de prueba | Evidencia documental |
| :--- | :--- | :--- |
| RF-01, RF-03 | QA-01, QA-03 | [07 · Pruebas](07-pruebas-y-validacion) |
| RF-02, RF-03 | QA-02 | [07](07-pruebas-y-validacion) · [08](08-resultados-y-analisis) |
| RF-06, RNF-02 | QA-04 | [05](05-software-y-red) · [07](07-pruebas-y-validacion) |
| RF-08, RNF-03 | QA-05 | [05](05-software-y-red) · [07](07-pruebas-y-validacion) |
| RNF-01, RNF-02 | QA-06 | [05](05-software-y-red) · [07](07-pruebas-y-validacion) |
| RF-09 | Validación del módulo IA | [06 · Módulo de IA](06-modulo-ia) |

---

## 8. Principios de ingeniería: adquisición no bloqueante

Cualquier llamada bloqueante como `pulseIn()`, `delay()` o una lectura sincrónica sin timeout congela el bucle principal del ESP32 y arriesga la estabilidad del servidor HTTP y de la pila Wi-Fi. WMS lo evita con **concurrencia determinista**:

1. **Captura por interrupción de hardware (`ISR` en `IRAM`):** interrupción por flanco `CHANGE` sobre el pin `ECHO`. Declarada con `IRAM_ATTR` para ejecutar desde RAM interna y evitar el *Guru Meditation Error* durante el uso de Wi-Fi/Flash. Usa variables `volatile` y `micros()`, delegando el cálculo y el timeout de eco perdido (35 ms) al hilo principal.
2. **Planificador cooperativo por `millis()`:** ventanas temporales para clima (1 000–2 000 ms), refresco de UI (250 ms, con *debounce*), red (`server.handleClient()` continuo) y MQTT (`mqttClient.loop()` no bloqueante).

### Cálculo de los pesos del índice ambiental

Los pesos internos del bloque ambiental no son arbitrarios. Se derivaron de un análisis de sensibilidad local sobre 26 años de datos diarios de **NASA POWER** para **Chía, Cundinamarca** (agosto, 2000–2025), usando la evapotranspiración de referencia **FAO-56 Penman-Monteith**:

1. Se calculó el rango intercuartílico ($IQR = Q_{75} - Q_{25}$) de temperatura, humedad relativa, presión y radiación solar para la zona.
2. Se perturbó cada variable en $\pm IQR$ y se midió el cambio medio en $ET_0$.
3. Se normalizaron las sensibilidades para que sumaran 100 %.

| Variable | Peso interno |
| :--- | :---: |
| Radiación solar (proxy LDR) | 74.74 % |
| Temperatura | 14.79 % |
| Aire seco (humedad relativa invertida) | 10.26 % |
| Presión baja | 0.21 % |

La regla operativa del firmware combina este bloque ambiental con el nivel del tanque en una proporción **80/20**: 80 % nivel y 20 % ambiente. El detalle de la implementación se desarrolla en [03 · Solución y Arquitectura](03-solucion-y-arquitectura).

---
**Navegación:** [← Inicio](Home) · [02 · Equipo y Roles →](02-equipo-y-roles)
