# 01 · Contexto y Requisitos

> [!IMPORTANT]
> La arquitectura y las características descritas son propuestas pendientes de comprobación mediante implementación y evidencia reproducible.


Diagnóstico de la crisis hídrica en Sabana Centro, pregunta guía del reto y matriz de requisitos para la vigilancia hidrometeorológica distribuida.

📄 Módulo Wiki 01/11
🗂️ Problemática & Requisitos
📌 Especificación propuesta
🔖 v2.0 — Challenge 3

**Del prototipo aislado al ecosistema IoT de cuatro niveles.** Este módulo diagnostica la crisis hídrica de la Sabana Centro, formaliza la pregunta guía oficial del reto y documenta la matriz de requisitos y restricciones que gobierna el diseño del Water Monitoring System.

***

## Contexto Ambiental: La Crisis Hídrica en Sabana Centro (2026)

El Fenómeno de El Niño 2026 ha tensionado de forma severa el balance hídrico de la Sabana Centro de Cundinamarca, situada a aproximadamente **2 600 m s. n. m.**, con presiones atmosféricas típicas de **740–755 hPa** e índices UV extremos superiores a **11**. Estas condiciones de altiplano aceleran la tasa de evaporación potencial: la irradiancia de altiplano y las temperaturas elevadas incrementan la pérdida hídrica en reservorios abiertos, un efecto que el sistema cuantifica mediante temperatura, humedad relativa y radiación solar relativa (LDR). La [Corporación Autónoma Regional (CAR)](https://www.car.gov.co) reporta **20 municipios en riesgo extremo** de desabastecimiento \[1], en línea con los pronósticos climáticos del [IDEAM](https://www.ideam.gov.co) \[2].

El problema de fondo no es únicamente la escasez, sino la **ausencia de instrumentación densa y asequible** que permita observar el recurso en tiempo real. Sin telemetría distribuida, las autoridades locales toman decisiones de racionamiento sobre datos rezagados y agregados, incapaces de capturar la dinámica diaria de evaporación y nivel.

**Nota técnica:** Un descenso del nivel puede deberse a consumo programado o a una anomalía hidrometeorológica real. La combinación de variables podría aportar contexto, pero distinguir las causas y evitar falsas alarmas requiere validación.

### Impactos Críticos Territoriales

| Categoría | Indicador | Fuente |
| - | - | - |
| **Municipios en riesgo extremo** | 20 municipios con desabastecimiento proyectado | CAR Cundinamarca \[2] |
| **Escenarios críticos identificados** | 16 escenarios de riesgo hídrico severo + sobredemanda de distritos de riego sobre caudales de Sabana Centro | CAR / Infobae \[3] |
| **Déficit de precipitación** | Reducción de recarga en cuencas altas; descenso progresivo de niveles útiles | Minambiente / IDEAM \[1] |
| **Altitud y presión** | 2 476–2 600 m s. n. m. · 740–761.1 hPa; evaporación potencial elevada respecto al nivel del mar | Caracterización física + NASA POWER \[4] |
| **Radiación solar** | 12.4–24.3 MJ/m²/día (altiplano); acelera la pérdida hídrica en reservorios abiertos | NASA POWER — cuaderno ACP \[4] |
| **Brecha de instrumentación** | Mediciones manuales y dispersas; latencia alta en detección de eventos críticos | Pliego Challenge 3 \[3] |

<sub>Referencias: \[1] Minambiente / IDEAM — Pronóstico El Niño 2025–2026. \[2] CAR Cundinamarca — Boletín de riesgo hídrico 2026. \[3] CAR / Infobae — 16 escenarios críticos y sobredemanda Sabana Centro, 2026. \[4] NASA POWER + cuaderno ACP del equipo — Caracterización físico-climática Sabana Centro.</sub>

***

## Pregunta Guía del Reto (Texto Oficial)

**¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro (Cundinamarca), que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas "in situ" y en un "tablero de control" local y global a las autoridades locales de manera efectiva?**

La pregunta descompone cinco ejes funcionales que articulan directamente la matriz de requisitos:

| Eje | Exigencia del pliego | Requisito asociado |
| - | - | - |
| **Adquisición** | Nivel, evaporación potencial y variables meteorológicas en tiempo real | RF-01 |
| **Fusión de señales** | Lógica de fusión multivariable para alertas válidas | RF-02 |
| **Alerta in situ** | Notificación local inmediata, independiente de red | RF-03 |
| **Tablero local** | Dashboard embebido en la WLAN del nodo | RF-04 |
| **Tablero global + control remoto** | Plataforma cloud con apagado de alarma autenticado | RF-07, RF-08 |

***

## Matriz de Requisitos del Sistema

> **Requisitos Funcionales**
>
> | Código | Nombre | Descripción y criterio |
> | - | - | - |
> | **RF-01** | Adquisición por ISR | HC-SR04 con ISR de flanco CHANGE + millis(). Criterio: CPU y servidor web responsivos durante medición continua. |
> | **RF-02** | Fusión y evaporación potencial | Cálculo de ETP y fusión multivariable (nivel 80% + ambiente 20%) antes de disparar alertas. Criterio: alerta solo cuando el índice fusionado supera el umbral. |
> | **RF-03** | Alarma física in situ | Activación de LCD, LED RGB y buzzer ante umbral crítico, independiente de red. Criterio: alarma activa sin conectividad WAN/LAN. |
> | **RF-04** | Servidor web local embebido | Tablero HTTP servido por el ESP32 en modo STA (conectado a la WLAN autorizada), con respaldo AP de configuración. Criterio: accesible desde navegador en la misma red. |
> | **RF-05** | Ingesta MQTT local | Telemetría publicada al broker Mosquitto en la RPi con QoS definido. Criterio: mensajes recibidos en el broker. |
> | **RF-06** | Almacenamiento perimetral | Lecturas persistidas en SQLite en el gateway. Criterio: registros disponibles tras reinicios y cortes de red. |
> | **RF-07** | Telemetría MQTT a nube | Reenvío a Ubidots vía MQTT bidireccional. Criterio: variables visibles en el dashboard global. |
> | **RF-08** | Control remoto de alarmas (ACK) | Silenciado desde tablero local (HTTP) o global (tópico wms/cmd/actuator/ack). Criterio: alarma apagada y estado confirmado en ambos canales. |
> | **RF-09** | Módulo de IA | Consultas a Gemini API desde el gateway para detección de anomalías y soporte de racionamiento. Criterio: pronósticos accionables entregados. |

> **Requisitos No Funcionales**
>
> | Código | Atributo | Descripción y métrica |
> | - | - | - |
> | **RNF-01** | Rendimiento | Adquisición no bloqueante. Latencia borde → gateway \< 2 s. |
> | **RNF-02** | Offline First | Operación in situ continua ante caída de WAN. 0 pérdida de datos durante desconexión. |
> | **RNF-03** | Seguridad | Acceso autenticado a dashboards y control de alarmas. Autenticación obligatoria en todos los puntos de acceso. |
> | **RNF-04** | Costo | Despliegue con componentes COTS de bajo costo y reutilización de hardware previo. |
> | **RNF-05** | Mantenibilidad | Arquitectura modular por niveles; módulos reemplazables de forma independiente. |
> | **RNF-06** | Escalabilidad | Tópicos MQTT jerárquicos (wms/nodo/+/variable) permiten añadir nodos sin rediseño del broker ni del gateway. |

***

## Restricciones de Diseño Identificadas

> **Técnicas**
>
> * Recursos limitados de cómputo y memoria RAM/Flash del ESP32.
> * Incompatibilidad de niveles lógicos (5 V del HC-SR04 vs. 3.3 V del ESP32); requiere divisor resistivo o buffer.
> * Ancho de banda WLAN limitado y cobertura variable en campo.
> * Intermitencia de Internet en zonas rurales; justifica persistencia local en SQLite con reenvío automático.

> **Económicas**
>
> * Presupuesto universitario acotado; prioridad al uso de componentes COTS de bajo costo.
> * Reutilización del hardware del Challenge 2 (ESP32, sensores, protoboard) sin compras adicionales.

> **Ambientales / Espaciales**
>
> * Operación en intemperie, expuesto a humedad, radiación solar y variaciones térmicas junto a reservorios de agua.
> * Huella compacta obligatoria; el nodo debe caber en un encapsulado estanco para proteger la electrónica del contacto con agua.

> **Temporales**
>
> * Cronograma fijo del Challenge 3: entrega wiki + ZIP el 9 de noviembre, sustentación presencial el 10 de noviembre.
> * Sin margen para rediseños de hardware o reemplazo de sensores tras la fecha de congelación.

> **Escalabilidad**
>
> * La arquitectura debe soportar múltiples nodos sin rediseño del broker ni del gateway (tópicos MQTT jerárquicos `wms/nodo/+/variable`).
> * El gateway SQLite debe permitir ingesta de N nodos concurrentes sin cambios en el esquema.

> **Regulatorias**
>
> * Operación en banda libre ISM 2.4 GHz (WiFi 802.11 b/g/n); sin licencia de radiofrecuencia requerida.
> * Acceso a datos y control de actuadores restringido exclusivamente a autoridades autorizadas (HTTP Basic Auth + MQTT ACL + Ubidots RBAC).

***

## Principios de Ingeniería y Adquisición No Bloqueante

El ESP32 opera con Wi-Fi activo, un servidor HTTP y publicación MQTT en paralelo. En este contexto, cualquier llamada bloqueante — `pulseIn()`, `delay()` o una lectura I2C sin timeout — congela el bucle principal y puede dejar el servidor sin respuesta o corromper una transmisión en curso.

WMS resuelve esto con un **planificador cooperativo basado en `millis()`** y **captura por ISR** para el HC-SR04:

| Mecanismo | Tarea cubierta | Período / Condición |
| - | - | - |
| ISR `IRAM_ATTR` en pin ECHO (flanco CHANGE) | Marca `micros()` en subida y bajada del pulso ultrasónico | Disparo por hardware; cálculo de distancia fuera de la ISR |
| Timeout de eco perdido | Abortar medición si no llega el flanco de bajada | 35 ms ≈ 6 m de alcance máximo del HC-SR04 |
| `millis()` — DHT11 | Lectura de temperatura y humedad | Cada 2 000 ms |
| `millis()` — BMP180 / LDR | Lectura de presión y radiación relativa | Cada 1 000 ms |
| `millis()` — LCD (I2C) | Refresco de pantalla | Cada 250 ms |
| `server.handleClient()` | Atiende peticiones HTTP del tablero local | Cada iteración del loop |
| `mqttClient.loop()` | Mantiene la conexión MQTT y procesa mensajes entrantes (ACK) | Cada iteración del loop |

En el ESP32, toda ISR que comparte datos con el bucle principal debe declararse con `IRAM_ATTR` (ejecución desde RAM interna) y las variables compartidas deben ser `volatile`. Sin esto, una escritura concurrente en Flash durante una operación Wi-Fi provoca un **Guru Meditation Error (Cache disabled)** y reinicia la placa. Ver implementación detallada en [Módulo 05 · Software y Red](05-software-y-red). La ISR solo almacena marcas de tiempo; el cálculo de distancia y la fusión sensorial ocurren fuera de la interrupción.

### Respaldo Estadístico: Estudio ACP Exploratorio vs. Regla Operativa de Firmware

Es fundamental distinguir el **estudio exploratorio regional** de la **regla operativa propuesta**, cuya implementación está pendiente de verificar. Son dos cosas distintas y no deben confundirse. Notebooks, bases de datos y ejecuciones completas: [MarshallGomez1103/IoT\_ACP\_Analitica](https://github.com/MarshallGomez1103/IoT_ACP_Analitica).

| Concepto | Detalle |
| - | - |
| **Estudio ACP regional** (Neusa CAR + NASA POWER, ago. 2024, n = 31) | Descomposición L1 sobre datos históricos de la cuenca: **17.34 % nivel simulado / 82.66 % ambiente**. PC1 explica el **45.27 %** de la varianza total. Fuente: cuaderno ACP del equipo. |
| **Regla operativa propuesta** | Ponderación propuesta: **80 % nivel / 20 % ambiente**, umbral de alerta en **70 %**, histéresis en **65 %**. Prioriza la señal de nivel por su mayor relevancia operacional en el reservorio local. |
| **Por qué difieren** | El ACP es descriptivo y regional (variabilidad explicada a escala de cuenca); la regla operativa es prescriptiva y local (decisión de diseño para el nodo instalado). La regla propuesta requiere validación independiente. |

### Justificación de la Redundancia

Ante una caída de red, el gateway mantiene la **persistencia en SQLite** y el nodo preserva su **operación in situ ininterrumpida**: sigue midiendo, mostrando en el tablero local y activando la alarma física. Al restablecerse la conectividad, la telemetría acumulada puede reenviarse a Ubidots, garantizando continuidad operativa bajo una filosofía Offline First.

***

[← 00. Inicio](Home)
[02. Equipo y Roles →](02-equipo-y-roles)
