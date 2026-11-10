# 12 · Anexos y Referencias

![Módulo 12/12](https://img.shields.io/badge/Módulo%20Wiki-12%2F12-0ea5e9?style=for-the-badge)
![Dominio: Anexos & Referencias](https://img.shields.io/badge/Dominio-Anexos%20%26%20Referencias-6366f1?style=for-the-badge)

**Propósito:** centralizar el inventario de recursos técnicos, repositorios de código fuente, esquemáticos electrónicos, hojas de datos de componentes (*datasheets*), análisis agroclimático de soporte, bibliografía en formato IEEE, glosario técnico y licencias del proyecto WMS.

---

## 1. Repositorio y código fuente

El código del proyecto se encuentra versionado y estructurado en el repositorio oficial de GitHub:

| Recurso / Componente | Descripción del Artefacto | Enlace Directo |
| :--- | :--- | :--- |
| **Repositorio principal** | Código fuente completo, esquemáticos y documentación | [GitHub · MarshallGomez1103/IoT_Challenge3](https://github.com/MarshallGomez1103/IoT_Challenge3) |
| **Firmware de borde (ESP32)** | Código C++ con superloop cooperativo `millis()` e ISR | `/firmware/esp32_wms/esp32_wms.ino` |
| **Gateway local (Raspberry Pi 5)** | Demonio Python con Paho-MQTT, SQLite y Gemini API | `/gateway/bridge_mqtt.py` |
| **Servicio de persistencia** | Unidad `systemd` para arranque autónomo en Linux | `/gateway/systemd/wms-bridge.service` |
| **Gemelo digital 3D** | Visor tridimensional interactivo en Three.js | [GitHub Pages · WMS 3D Twin](https://marshallgomez1103.github.io/IoT_Challenge3/) |
| **Tablero de nube (Ubidots)** | Panel telemétrico con series de tiempo y actuador ACK | [Ubidots Dashboard](https://industrial.ubidots.com) |

### 1.1 Estructura del repositorio en producción

```text
IoT_Challenge3/
├── firmware/
│   └── esp32_wms/
│       └── esp32_wms.ino             # Firmware no bloqueante C++ (ESP32)
├── gateway/
│   ├── bridge_mqtt.py                # Broker local -> SQLite -> Ubidots
│   ├── ia_analyst.py                 # Orquestador Google Gemini 2.5 Flash
│   ├── requirements.txt              # Dependencias Python (paho-mqtt, google-genai)
│   └── systemd/
│       └── wms-bridge.service        # Servicio de autoarranque en Linux
├── analysis/
│   ├── fao56_penman_monteith.py      # Modelo agroclimático NASA POWER Chía
│   └── data/
│       └── nasa_power_chia_2000_2025.csv
├── prompts_ai/                       # Auditoría y registro de prompts de IA
│   ├── README.md
│   ├── 01_esquema_gemini_json.md
│   ├── 02_fao56_penman_monteith.md
│   ├── 03_histeresis_esp32.md
│   └── 04_threejs_gemelo_digital.md
├── docs/
│   ├── esquematico_wms.pdf           # Esquemático eléctrico detallado
│   ├── pinout_esp32_wms.png          # Mapa de terminales y divisores resistivos
│   └── gemelo_digital_3d.html        # Render Three.js interactivo
├── index.html                        # Gemelo digital publicado en GitHub Pages
├── LICENSE                           # Licencia MIT (código) y CC BY-NC 4.0 (docs)
└── README.md                         # Resumen del proyecto y guía de inicio rápido
```

---

## 2. Esquemáticos y material de hardware

| Recurso | Formato | Descripción | Ubicación |
| :--- | :---: | :--- | :--- |
| **Esquemático eléctrico de conexión** | Vectorial / SVG | Conexión completa de sensores, actuadores y divisores de tensión | [04 · Hardware](04-hardware) |
| **Divisor resistivo de nivel lógico** | Esquema | Adaptación de señal Echo (5 V a 3.33 V) con $R_1=1\text{ k}\Omega$ y $R_2=2\text{ k}\Omega$ | [04 · Hardware](04-hardware) |
| **Pinout del microcontrolador** | Tabla técnica | Asignación GPIO, funciones de periféricos y buses I²C | [04 · Hardware](04-hardware) |
| **Gemelo digital 3D interactivo** | WebGL / Three.js | Simulación visual del nivel del reservorio con iluminación física | [Visor GitHub Pages](https://marshallgomez1103.github.io/IoT_Challenge3/) |

---

## 3. Cuaderno y modelo agroclimático (FAO-56 Penman-Monteith)

Para fundamentar la ponderación de las variables ambientales en el cálculo de riesgo, el proyecto implementó el modelo de evapotranspiración de referencia según el estándar internacional **FAO-56 Penman-Monteith**, alimentado con 25 años de registros climáticos diarios (2000–2025) de la estación Chía (NASA POWER):

| Parámetro Agroclimático | Ecuación / Definición | Sensibilidad Derivada | Ponderación en $F_{\text{clima}}$ |
| :--- | :--- | :---: | :---: |
| **Radiación Solar Neta ($R_n$)** | Estimada mediante fotoresistencia LDR calibrada | $74.74\ \%$ | **$0.40$** |
| **Temperatura Ambiental ($T$)** | Medida vía sensor DHT11 en celda abierta | $14.79\ \%$ | **$0.25$** |
| **Déficit de Presión de Vapor ($e_s - e_a$)** | Calculado a partir de humedad relativa (DHT11) | $10.26\ \%$ | **$0.25$** |
| **Presión Atmosférica ($P$)** | Monitoreada vía sensor barométrico BMP180 | $0.21\ \%$ | **$0.10$** |

---

## 4. Hojas de datos técnicas de fabricantes (*Datasheets*)

| Componente | Fabricante / Estándar | Función en WMS | Enlace al Datasheet Oficial |
| :--- | :--- | :--- | :---: |
| **ESP32-WROOM-32** | Espressif Systems | Microcontrolador de borde WiFi + BLE dual-core 240 MHz | [Datasheet PDF](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf) |
| **HC-SR04** | Cytron / SparkFun | Transductor ultrasónico de distancia (tiempo de vuelo 40 kHz) | [Datasheet PDF](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf) |
| **DHT11** | Aosong Electronics | Sensor de temperatura resistivo y humedad capacitivo | [Datasheet PDF](https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf) |
| **BMP180** | Bosch Sensortec | Sensor piezorresistivo de presión atmosférica (bus I²C) | [Datasheet PDF](https://cdn-shop.adafruit.com/datasheets/BST-BMP180-DS000-09.pdf) |
| **PCF8574** | NXP / Texas Instruments | Expansor I/O de 8 bits para interfaz I²C de pantalla LCD 16×2 | [Datasheet PDF](https://www.ti.com/lit/ds/symlink/pcf8574.pdf) |
| **Eclipse Mosquitto** | Eclipse Foundation | Broker MQTT de código abierto compatible con OASIS v3.1.1/v5.0 | [Documentación](https://mosquitto.org/documentation/) |
| **Google Gemini API** | Google DeepMind | API REST / SDK de modelos fundacionales con modo JSON estricto | [Documentación](https://ai.google.dev/gemini-api/docs) |
| **Ubidots** | Ubidots Inc. | Plataforma en la nube para telemetría industrial y dashboards | [Documentación](https://help.ubidots.com/) |

---

## 5. Bibliografía (formato IEEE)

[1] Organización Mundial de la Salud (OMS), *Water Safety Plan Manual: Step-by-step risk management for drinking-water suppliers*, 2da ed. Ginebra, Suiza: World Health Organization, 2023.

[2] International Electrotechnical Commission (IEC) e International Organization for Standardization (ISO), *Risk management — Risk assessment techniques*, IEC/ISO 31010:2019, jul. 2019.

[3] R. G. Allen, L. S. Pereira, D. Raes, y M. Smith, *Crop evapotranspiration - Guidelines for computing crop water requirements*, FAO Irrigation and Drainage Paper 56. Roma, Italia: Food and Agriculture Organization of the United Nations (FAO), 1998.

[4] Ministerio de Ambiente y Desarrollo Sostenible, “Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance,” Minambiente, Bogotá, Colombia, Comunicado Oficial, 2026. [En línea]. Disponible: <https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/>

[5] Gobernación de Cundinamarca, “Plan de Contingencia Departamental para el Fenómeno de El Niño,” Unidad Administrativa Especial para la Gestión del Riesgo de Desastres (UAEGRD), Bogotá, Colombia, Inf. Técnico, 2026.

[6] OASIS Standard, *MQTT Version 3.1.1 Plus Errata 01*, OASIS Standard, oct. 2015. [En línea]. Disponible: <http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/mqtt-v3.1.1.html>

[7] Espressif Systems, *ESP32 Technical Reference Manual*, Versión 4.9, Espressif Systems, Shanghái, China, 2024. [En línea]. Disponible: <https://www.espressif.com/sites/default/files/documentation/esp32_technical_reference_manual_en.pdf>

[8] Bosch Sensortec, *BMP180 Digital Barometric Pressure Sensor Data Sheet*, Rev. 2.5, Bosch Sensortec GmbH, Reutlingen, Alemania, 2013.

[9] Caracol Radio, “Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua,” Caracol Radio Bogotá, Sección Nacional, jun. 16, 2026.

[10] Infobae Colombia, “Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá y Cundinamarca,” Infobae, Sección Medio Ambiente, jul. 08, 2026.

[11] NASA Langley Research Center, “POWER: Prediction of Worldwide Energy Resources - Agroclimatology Methodology,” NASA Earth Science Division, Hampton, VA, EE. UU., 2024. [En línea]. Disponible: <https://power.larc.nasa.gov/>

---

## 6. Glosario técnico institucional

| Término / Acrónimo | Definición de Ingeniería |
| :--- | :--- |
| **Edge Computing (Computación de Borde)** | Paradigma de arquitectura distribuida donde el procesamiento sensorial, el filtrado y las decisiones de seguridad se ejecutan directamente en el microcontrolador de campo (ESP32). |
| **Offline-First** | Filosofía de diseño de software y firmware que prioriza la operación autónoma y el almacenamiento local ininterrumpido ante la degradación o desconexión total de las redes exteriores (WAN/Internet). |
| **Modelo de Riesgo Multiplicativo** | Estructura cuantitativa basada en la norma IEC/ISO 31010 y los PSA de la OMS donde el riesgo total es el producto de la severidad intrínseca de nivel ($S_{\text{nivel}}$) y los factores agravantes climáticos ($F_{\text{clima}}$). |
| **ISR (Interrupt Service Routine)** | Rutina de servicio de interrupción que atiende eventos asíncronos de hardware (como el flanco de subida y bajada de pulsos de eco ultrasónico) con prioridad de CPU y sin bloquear el bucle de ejecución. |
| **Superloop Cooperativo `millis()`** | Patrón de diseño temporal que reemplaza rutinas bloqueantes `delay()` por comprobación no bloqueante del contador de milisegundos de la CPU, habilitando multitarea cooperativa determinista. |
| **Histéresis Anti-rebote** | Margen de seguridad simétrico o asimétrico introducido alrededor de un umbral de decisión para evitar oscilaciones rápidas o disparos intermitentes de actuadores provocados por ruido u oleaje superficial. |
| **Broker MQTT** | Servidor de mensajería asíncrona basado en el patrón publicación/suscripción (Mosquitto) que enruta eventos de telemetría y comandos de actuación entre nodos de borde, gateways y plataformas en la nube. |
| **Store-and-Forward (Almacenar y Reenviar)** | Mecanismo de persistencia local en base de datos (SQLite) que retiene registros con bandera `synced = 0` durante caídas de enlace, liberándolos hacia el broker remoto tan pronto se reanuda la conectividad. |
| **TRL (Technology Readiness Level)** | Escala estandarizada de 1 a 9 que cuantifica el nivel de madurez tecnológica de un desarrollo ingenieril desde la validación conceptual básica hasta el despliegue comercial probado. |

---

## 7. Licencia y atribución académica

El proyecto WMS ha sido desarrollado como entregable del **Challenge #3 — Internet de las Cosas**, Facultad de Ingeniería, **Universidad de La Sabana (2026-2)**:

* **Código fuente y firmware:** Distribuido bajo los términos de la **Licencia MIT**, permitiendo su uso, modificación, estudio e integración académica e industrial citando la autoría original.
* **Documentación técnica y wiki:** Publicada bajo la licencia **Creative Commons Atribución-NoComercial 4.0 Internacional (CC BY-NC 4.0)**. Queda autorizada la reproducción y adaptación del material documental con fines educativos y de investigación, prohibiendo su explotación comercial directa sin consentimiento de los autores.

---
**Navegación:** [← 11 · Declaración de IA](11-declaracion-ia) · [Inicio](Home)
