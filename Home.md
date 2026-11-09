# 🌊 WMS · Water Monitoring System (V3.0)
> **Sistema IoT de telemetría distribuida para la seguridad hídrica de Sabana Centro (Cundinamarca)**

![Borde: ESP32](https://img.shields.io/badge/Borde-ESP32-blue?style=for-the-badge&logo=espressif)
![Gateway: Raspberry Pi 4](https://img.shields.io/badge/Gateway-Raspberry_Pi_4-C51A4A?style=for-the-badge&logo=raspberry-pi)
![Red: MQTT & WLAN](https://img.shields.io/badge/Red-MQTT_%26_WLAN-6366f1?style=for-the-badge)
![Nube: Ubidots](https://img.shields.io/badge/Cloud-Ubidots-eab308?style=for-the-badge)
![IA: Gemini API](https://img.shields.io/badge/IA-Gemini_API-ec4899?style=for-the-badge&logo=google)
![Estado: prototipo funcional](https://img.shields.io/badge/Estado-Prototipo_funcional-success?style=for-the-badge)

---

## 1. Resumen general

La confirmación oficial del **Fenómeno de El Niño 2026** por el IDEAM [1] tensionó el balance hídrico de la **Sabana Centro de Cundinamarca**. La CAR reporta **20 municipios en riesgo extremo** de desabastecimiento e incendios [2], y las autoridades distritales tipificaron **16 escenarios de riesgo crítico** agravados por la sobredemanda agroindustrial [3]. El Plan de Contingencia de Cundinamarca (UAEGRD) ordena, en consecuencia, monitoreo hidrometeorológico continuo [4].

**WMS** responde con un prototipo funcional de cuatro capas cooperativas que mide, fusiona y transmite variables en tiempo real para anticipar el estrés hídrico y emitir alertas **in situ**, **locales (WLAN)** y **globales (nube)**:

| Capa | Componente | Función principal |
| :---: | :--- | :--- |
| **01 · Borde** | ESP32 + 4 sensores + LCD/buzzer/LED | Adquisición por ISR, fusión 80/20, alarma autónoma y tablero web local. |
| **02 · Gateway** | Raspberry Pi 4 + Mosquitto + SQLite | Concentración MQTT, persistencia *Offline-First* y puente hacia la nube. |
| **03 · Nube** | Ubidots (MQTT/TLS) | Tablero global, históricos y silenciado remoto con ACK. |
| **04 · IA** | Google Gemini API | Predicción, detección de anomalías y recomendación a autoridades. |

> **Alcance:** prototipo académico de laboratorio. No sustituye redes institucionales de monitoreo; las fronteras de escalamiento se documentan en [07 · Pruebas](07-pruebas-y-validacion) y [09 · Conclusiones](09-conclusiones).

### 1.1 Abstract (English)

> WMS (Water Monitoring System) is a low-cost IoT prototype for real-time water availability monitoring in Sabana Centro, Cundinamarca. An ESP32 edge node acquires water level (HC-SR04), air temperature and humidity (DHT11), atmospheric pressure (BMP180) and relative solar radiation (LDR), and fuses them into an 80/20 risk index with autonomous in-situ alarms. Telemetry is published over MQTT to a Raspberry Pi 4 gateway running Mosquitto and SQLite under an offline-first store-and-forward strategy, and then forwarded to Ubidots for a global dashboard and remote acknowledgement. A Google Gemini-based module analyzes 24-hour windows to detect anomalies and issue operational recommendations. The prototype demonstrates local resilience, bidirectional alarm control and a documented validation protocol, while outlining the roadmap toward IP67, solar-powered and multi-node deployment.

---

## 2. Motivación y justificación

El problema de fondo no es únicamente la escasez, sino la **ausencia de instrumentación densa y asequible** que permita observar el recurso en tiempo real. Las mediciones manuales y los datos rezagados impiden la gestión preventiva.

WMS justifica su diseño en tres decisiones:

1. **Fusión multivariable en el borde:** un descenso de nivel puede deberse a consumo programado o a una anomalía hidrometeorológica real. Cruzar nivel, radiación, temperatura, humedad y presión permite discriminar ambos escenarios y reducir falsas alarmas.
2. **Arquitectura *Offline-First*:** la alerta física y la persistencia local deben seguir operando aunque se caiga la WAN, porque la emergencia hídrica no espera a la conectividad.
3. **Bajo costo y replicabilidad:** componentes COTS (ESP32, HC-SR04, DHT11, BMP180, LDR) y software libre (Mosquitto, SQLite, Python) permiten desplegar nodos a escala veredal.

El detalle del contexto, la pregunta guía y los requisitos se desarrollan en **[01 · Contexto y Requisitos](01-contexto-y-requisitos)**.

---

## 3. Cómo responde el prototipo a los requerimientos mínimos

| Requerimiento del enunciado | Implementación WMS | Evidencia |
| :--- | :--- | :--- |
| Medición de nivel y/o caudal + variables meteorológicas | HC-SR04 (nivel), DHT11 (T/HR), BMP180 (presión), LDR (radiación proxy) y ETP calculada | [04 · Hardware](04-hardware) |
| Fusión de señales y alertas válidas | Índice de riesgo 80 % nivel / 20 % ambiente, umbral 70 % e histéresis 65 % | [03 · Arquitectura](03-solucion-y-arquitectura) |
| Alerta *in situ* | LCD 16×2, LED RGB y buzzer con máquina de estados autónoma | [04](04-hardware) · [05](05-software-y-red) |
| Tablero local embebido (WLAN) | Servidor HTTP en ESP32 con `HTTP Basic Auth` y `POST /actuator/ack` | [05 · Software y Red](05-software-y-red) |
| Tablero global en la nube | Ubidots vía MQTT/TLS, históricos y ACK remoto | [05 · Software y Red](05-software-y-red) |
| Gateway con base de datos local | Raspberry Pi 4 + Mosquitto + SQLite (`synced = 0/1`) | [05 · Software y Red](05-software-y-red) |
| Módulo de Inteligencia Artificial | Gemini API con salida JSON estricta y *fallback* determinista | [06 · Módulo de IA](06-modulo-ia) |
| Documentación, video y declaración de IA | Wiki de 11 módulos + video ≤ 5 min + auditoría ética | [08](08-resultados-y-analisis) · [10](10-declaracion-ia) |

---

## 4. Estructura de la documentación

La wiki sigue el orden de los entregables del enunciado: **(1)** resumen y motivación, **(2)** solución propuesta, **(3)** configuración experimental y resultados, **(4)** autoevaluación, **(5)** conclusiones y referencias, **(6)** anexos y **(7)** video.

| # | Módulo | Sección del enunciado | Qué encontrará |
| :---: | :--- | :--- | :--- |
| **00** | **[Inicio](Home)** | §1 Resumen, motivación y estructura | Esta página: contexto, alcance y mapa de la wiki. |
| **01** | **[Contexto y Requisitos](01-contexto-y-requisitos)** | §1 Motivación · §2 Restricciones | Crisis hídrica, pregunta guía, RF/RNF y restricciones de diseño. |
| **02** | **[Equipo y Roles](02-equipo-y-roles)** | §2 Roles y contribuciones | Perfiles, matriz RACI y trazabilidad de aportes. |
| **03** | **[Solución y Arquitectura](03-solucion-y-arquitectura)** | §2 Arquitectura y diseño | Topología 4 capas, bloques HW/SW, UML, estándares y modelo de negocio. |
| **04** | **[Hardware y Esquemáticos](04-hardware)** | §2 Esquemático de hardware | BOM, pinout, protección eléctrica, calibración y gemelo digital 3D. |
| **05** | **[Software y Red](05-software-y-red)** | §2 UML por módulo | Firmware no bloqueante, MQTT, SQLite, Ubidots y dashboards. |
| **06** | **[Módulo de IA](06-modulo-ia)** | §2 Módulo de IA | Pipeline, prompts, código y validación de salidas. |
| **07** | **[Pruebas y Validación](07-pruebas-y-validacion)** | §3 Config. experimental · §4 Autoevaluación | Banco de pruebas, matriz QA y criterios de aceptación. |
| **08** | **[Resultados y Análisis](08-resultados-y-analisis)** | §3 Resultados · §7 Video | Telemetría, KPIs, discusión y guion del video. |
| **09** | **[Conclusiones y Retos](09-conclusiones)** | §5 Conclusiones y trabajo futuro | Cierre técnico, retos, lecciones y escalabilidad. |
| **10** | **[Declaración de IA](10-declaracion-ia)** | §2 Declaración obligatoria | Herramientas, prompts y validación humana. |
| **11** | **[Anexos y Referencias](11-anexos)** | §5 Referencias · §6 Anexos | Código, esquemáticos, datasheets, bibliografía IEEE y glosario. |

---

## 5. Matriz de cumplimiento del enunciado

| Entregable exigido | Dónde está | Estado |
| :--- | :--- | :---: |
| Resumen, motivación, justificación y estructura | Home + 01 | ✅ |
| Restricciones de diseño (técnicas, económicas, regulatorias, espacio, escalabilidad, temporales) | 01 | ✅ |
| Arquitectura y diagramas de bloques (hardware y software) | 03 | ✅ |
| Desarrollo teórico modular, UML de la solución y de cada módulo | 03 + 05 | 🟡 |
| Esquemático de hardware | 04 | 🟡 |
| Estándares de ingeniería aplicados | 03 | ✅ |
| Modelo de negocio | 03 | ✅ |
| Configuración experimental, resultados y análisis | 07 + 08 | 🟡 |
| Autoevaluación del protocolo de pruebas | 07 | ✅ |
| Conclusiones, retos, trabajo futuro y referencias | 09 + 11 | 🟡 |
| Anexos: código documentado, esquemáticos y material complementario | 11 | ⬜ |
| Video demostrativo ≤ 5 min con todo el equipo | 08 | ⬜ |
| Roles, actividades y contribuciones por integrante | 02 | ✅ |
| Declaración de uso de IA (3 puntos obligatorios) | 10 | ⬜ |

**Leyenda:** ✅ completo · 🟡 parcial o por verificar · ⬜ pendiente de redactar.

> **📝 Cómo usar esta wiki como plantilla:** cada página termina con una lista **“Checklist de cierre”**. Los bloques `📝 TODO` indican exactamente qué falta escribir o qué evidencia adjuntar. Al completar un bloque, elimínelo y actualice la matriz de esta Home.

---

## 6. Accesos de demostración para evaluación (@juanmalk)

| Recurso | Acceso | Credenciales | Estado |
| :--- | :--- | :--- | :---: |
| **Tablero local embebido (WLAN)** | `http://wms-esp32.local` · alternativa `http://192.168.4.1` | Usuario: `admin` · Contraseña: *pendiente* | 🟡 |
| **Tablero global (Ubidots)** | *pendiente de enlace público* | Token de solo lectura: *pendiente* | ⬜ |
| **Video demostrativo** | *pendiente de enlace YouTube/Drive* | — | ⬜ |
| **Repositorio** | <https://github.com/MarshallGomez1103/IoT_Challenge3> | — | 🟡 |

> **📝 TODO — Accesos**
> 1. Definir y probar la contraseña del tablero local (no publicar credenciales reales de administración).
> 2. Crear un enlace público de solo lectura en Ubidots y un token restringido.
> 3. Subir el video a YouTube (no listado) o Google Drive con reproducción directa.
> 4. Confirmar que la wiki está compartida con `@juanmalk`.

---

## 7. Cómo leer esta wiki

| Si usted es… | Ruta recomendada |
| :--- | :--- |
| **Docente evaluador** | Home → 01 → 03 → 07 → 08 → 09 → 10 |
| **Ingeniero que quiere reproducirlo** | 04 → 05 → 11 → 07 |
| **Autoridad / público no técnico** | Home → 03 (modelo de negocio) → 08 (resultados) |

---

## 8. Estado de la documentación

- **Redactado y verificable:** contexto, requisitos, roles, arquitectura, hardware, software, IA y protocolo de pruebas.
- **Por verificar con evidencia:** cifras de QA, KPIs y capturas de telemetría.
- **Por redactar:** conclusiones (09), declaración de IA (10) y anexos/código (11).

> **📌 Nota de entrega:** según el enunciado, una vez realizada la entrega en Teams la wiki **no podrá modificarse**. Cualquier cambio posterior no será tenido en cuenta para la evaluación.

---

<p align="center">
  <img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/3c6d9a65-70ca-4f21-83c9-ff085adb5ca8" />
</p>
<p align="center"><i>Universidad de La Sabana · Facultad de Ingeniería · Internet de las Cosas (2026-2) · Challenge #3 — Entrega: 9/Nov/2026</i></p>

---
**Navegación:** [01 · Contexto y Requisitos →](01-contexto-y-requisitos)
