# Water Monitoring System (WMS — V3.0)
> **Solución IoT de Telemetría Distribuida para el Monitoreo Hídrico ante la Crisis de Sabana Centro**

---

<p align="center">
  <img src="https://img.shields.io/badge/Borde-ESP32-blue?style=for-the-badge&logo=espressif" alt="ESP32">
  <img src="https://img.shields.io/badge/Gateway-Raspberry_Pi_4-C51A4A?style=for-the-badge&logo=raspberry-pi" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/Red-MQTT_%26_WLAN-6366f1?style=for-the-badge" alt="MQTT">
  <img src="https://img.shields.io/badge/Cloud-Ubidots-eab308?style=for-the-badge" alt="Ubidots">
  <img src="https://img.shields.io/badge/IA-Gemini_API-ec4899?style=for-the-badge&logo=google" alt="Gemini IA">
  <img src="https://img.shields.io/badge/Status-Functional_Prototype-success?style=for-the-badge" alt="Estado">
</p>

---

## Introducción y Contextualización del Problema

La confirmación oficial del **Fenómeno de El Niño 2026** por el IDEAM [1] ha tensionado severamente el balance hídrico de la **Sabana Centro de Cundinamarca**. La Corporación Autónoma Regional (CAR) reporta **20 municipios en riesgo extremo** de desabastecimiento hídrico e incendios [2]. Paralelamente, se han tipificado **16 escenarios de riesgo crítico** agravados por la sobredemanda agroindustrial sobre los caudales ecológicos [3], lo que impulsó el Plan de Contingencia de Cundinamarca (UAEGRD) a exigir monitoreo hidrometeorológico continuo [4].

WMS responde a esta crisis evolucionando desde un prototipo aislado hacia un **ecosistema IoT de cuatro capas cooperativas**. El sistema mide, fusiona y transmite variables en tiempo real para anticipar el estrés hídrico y emitir alertas locales y globales antes de que el desabastecimiento sea irreversible.

---

## Desglose Técnico de Arquitectura y Fusión Sensorial

Para responder al reto, el prototipo descarta las lecturas aisladas e implementa una **fusión multivariable** respaldada por 4 sensores físicos que miden 5 magnitudes primarias:

*   **Nivel del Agua:** HC-SR04 (Adquisición no bloqueante vía ISR).
*   **Radiación Solar (Proxy):** Fotorresistencia (LDR).
*   **Meteorología Local:** DHT11 (Temperatura y Humedad) y BMP180 (Presión Atmosférica).
*   **Evaporación Potencial (ETP):** Cálculo virtual embebido (Modelo Rohwer/Dalton) basado en T, HR, P y Luz.
*   **Alerta *In-Situ*:** Buzzer, LED RGB y visualización en LCD 16x2.

---

## Topología Edge-to-Cloud y Orquestación IA

A diferencia de la versión anterior (V2), WMS (V3) despliega una arquitectura distribuida tolerante a fallos (*Offline-First*):

1.  **Borde (ESP32):** Ejecuta un `superloop` no bloqueante y expone un **Tablero Web Local (WLAN)** protegido por HTTP Basic Auth para visualización y control (silenciado) *in situ*.
2.  **Gateway Local (Raspberry Pi):** Actúa como concentrador concentrando la telemetría en un broker **Mosquitto MQTT** y respaldando los datos en **SQLite** ante caídas de WAN.
3.  **Nube (Ubidots):** El Gateway retransmite hacia el **Tablero Global** de Ubidots, permitiendo a las autoridades monitorear la cuenca y apagar alarmas vía MQTT (`wms/cmd/actuator/ack`) desde cualquier lugar.
4.  **Inteligencia Artificial (Gemini):** El Gateway orquesta llamadas hacia la API de Google Gemini para detectar anomalías hídricas complejas sobre la data histórica persistida.

---

## Accesos de Demostración para Evaluación (@juanmalk)

> **1. Tablero Local Embebido (WLAN)**
> Operativo en red local (laboratorio) · **URL:** `http://wms-esp32.local` · **User:** `admin` | **Pass:** `[Pendiente]`

> **2. Tablero Global en la Nube (Ubidots Cloud)**
> Panel público de telemetría y control remoto MQTT · **URL:** `[Insertar Link]` · **Token:** `[Insertar Token]`

> **3. Demostración de Validación (Video)**
> Operación integral del Challenge #3: `[Insertar Link YouTube/Teams]`

---

## Centro de Control de la Wiki (Navegación)

*Utilice los siguientes enlaces (o la barra `_Sidebar` nativa) para explorar detalladamente cada módulo:*

| # | Módulo de Documentación | Alcance y Contenido Clave |
| :---: | :--- | :--- |
| **01** | **[Contexto y Requisitos](01-Contexto-y-Requisitos)** | Diagnóstico El Niño 2026, pregunta guía oficial y tablas RF/RNF. |
| **02** | **[Equipo y Roles](02-Equipo-y-Roles)** | Perfiles técnicos, matriz RACI y contribuciones del equipo. |
| **03** | **[Solución y Arquitectura](03-Solucion-y-Arquitectura)** | Topología 4 capas, Estudio estadístico ACP y restricciones de diseño. |
| **04** | **[Hardware y Sensores](04-Hardware-y-Sensores)** | BOM, ruteo de pines GPIO, divisores 3.3V y protección eléctrica. |
| **05** | **[Software y Red](05-Software-y-Red)** | Firmware no bloqueante, MQTT Mosquitto, SQLite y Ubidots. |
| **06** | **[Módulo de IA](06-Modulo-de-IA)** | Orquestación en RPi, prompts de Gemini API y detección de anomalías. |
| **07** | **[Pruebas y Validación](07-Pruebas-y-Validacion)** | Banco de pruebas, suite de QA y protocolo de autoevaluación. |
| **08** | **[Resultados y Video](08-Resultados-y-Video)** | Análisis de telemetría, métricas de red y video demostrativo. |
| **09** | **[Conclusiones y Retos](09-Conclusiones-y-Retos)** | Solución de problemas (Troubleshooting) y modelo de negocio/escalabilidad. |
| **10** | **[Declaración de IA](10-Declaracion-de-IA)** | Auditoría ética obligatoria, transcripción de prompts y verificación. |
| **11** | **[Anexos y Referencias](11-Anexos-y-Referencias)** | Cuaderno de análisis `.ipynb`, repositorios y fuentes bibliográficas [1]–[4]. |

---

<p align="center">
  <img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/3c6d9a65-70ca-4f21-83c9-ff085adb5ca8" />
</p>
<p align="center"><i>Universidad de La Sabana - Facultad de Ingeniería - Internet de las Cosas (2026-2) - Entrega: 9/Nov/2026</i></p>