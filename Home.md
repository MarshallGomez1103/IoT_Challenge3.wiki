# WMS · Water Monitoring System (V3.0)
> **Sistema IoT de telemetría distribuida para la seguridad hídrica de Sabana Centro (Cundinamarca)**

![Borde: ESP32](https://img.shields.io/badge/Borde-ESP32-blue?style=for-the-badge&logo=espressif)
![Gateway: Raspberry Pi 5](https://img.shields.io/badge/Gateway-Raspberry_Pi_4-C51A4A?style=for-the-badge&logo=raspberry-pi)
![Red: MQTT & WLAN](https://img.shields.io/badge/Red-MQTT_%26_WLAN-6366f1?style=for-the-badge)
![Nube: Ubidots](https://img.shields.io/badge/Cloud-Ubidots-eab308?style=for-the-badge)
![IA: Gemini API](https://img.shields.io/badge/IA-Gemini_API-ec4899?style=for-the-badge&logo=google)
![Estado: prototipo funcional](https://img.shields.io/badge/Estado-Prototipo_funcional-success?style=for-the-badge)

---

## 1. Resumen general

La confirmación oficial del **Fenómeno de El Niño 2026** por el IDEAM [1](https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/) tensionó el balance hídrico de la **Sabana Centro de Cundinamarca**. La CAR reporta **20 municipios en riesgo extremo** de desabastecimiento e incendios [2](https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/), y las autoridades distritales tipificaron **16 escenarios de riesgo crítico** agravados por la sobredemanda agroindustrial [3](https://www.infobae.com/colombia/2026/07/08/fenomeno-del-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/). El Plan de Contingencia de Cundinamarca (UAEGRD) ordena, en consecuencia, monitoreo hidrometeorológico continuo [4](https://www.cundinamarca.gov.co/wcm/connect/107cf680-7a33-47d6-8f65-0d534e1de1e2/PLAN+DE+CONTINGENCIA+FEN%C3%93MENO+EL+NI%C3%91O.pdf?MOD=AJPERES&CONVERT_TO=url&CACHEID=ROOTWORKSPACE-107cf680-7a33-47d6-8f65-0d534e1de1e2-pV1Ji5v).

**WMS** responde con un prototipo funcional de cuatro capas cooperativas que mide, fusiona y transmite variables en tiempo real para anticipar el estrés hídrico y emitir alertas **in situ**, **locales (WLAN)** y **globales (nube)**:

| Capa | Componente | Función principal |
| :---: | :--- | :--- |
| **01 · Borde** | ESP32 + 4 sensores + LCD/buzzer/LED | Adquisición por ISR, fusión multivariable, alarma autónoma y tablero web local. |
| **02 · Gateway** | Raspberry Pi 5 + Mosquitto + SQLite | Concentración MQTT, persistencia *Offline-First* y puente hacia la nube. |
| **03 · Nube** | Ubidots (MQTT/TLS) | Tablero global, históricos y silenciado remoto con ACK. |
| **04 · IA** | Google Gemini API | Predicción, detección de anomalías y recomendación a autoridades. |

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
| Fusión de señales y alertas válidas | Combinación ponderada de las señales de nivel y ambientales para decidir la alerta (la lógica se detalla en la arquitectura) | [03 · Arquitectura](03-solucion-y-arquitectura) |
| Alerta *in situ* | LCD 16×2, LED RGB y buzzer con máquina de estados autónoma | [04](04-hardware) · [05](05-software-y-red) |
| Tablero local embebido (WLAN) | Servidor HTTP en ESP32 con `HTTP Basic Auth` y `POST /actuator/ack` | [05 · Software y Red](05-software-y-red) |
| Tablero global en la nube | Ubidots vía MQTT/TLS, históricos y ACK remoto | [05 · Software y Red](05-software-y-red) |
| Gateway con base de datos local | Raspberry Pi 5 + Mosquitto + SQLite (`synced = 0/1`) | [05 · Software y Red](05-software-y-red) |
| Módulo de Inteligencia Artificial | Gemini API con salida JSON estricta y *fallback* determinista | [06 · Módulo de IA](06-modulo-ia) |
| Documentación, video y declaración de IA | Wiki de 12 módulos + video ≤ 5 min + auditoría ética | [08](08-resultados-y-analisis) · [11](11-declaracion-ia) |

---

## 4. Estructura de la documentación

La wiki sigue el orden de los entregables del enunciado: **(1)** resumen y motivación, **(2)** solución propuesta, **(3)** configuración experimental y resultados, **(4)** autoevaluación, **(5)** conclusiones y referencias, **(6)** anexos y **(7)** video.

| # | Módulo | Sección del enunciado | Qué encontrará |
| :---: | :--- | :--- | :--- |
| **00** | **[Inicio](Home)** | §1 Resumen, motivación y estructura | Esta página: contexto, motivación y mapa de la wiki. |
| **01** | **[Contexto y Requisitos](01-contexto-y-requisitos)** | §1 Motivación · §2 Restricciones | Crisis hídrica, pregunta guía, RF/RNF y restricciones de diseño. |
| **02** | **[Equipo y Roles](02-equipo-y-roles)** | §2 Roles y contribuciones | Perfiles, matriz RACI y trazabilidad de aportes. |
| **03** | **[Solución y Arquitectura](03-solucion-y-arquitectura)** | §2 Arquitectura y diseño | Topología 4 capas, bloques HW/SW, UML, estándares y modelo de negocio. |
| **04** | **[Hardware y Esquemáticos](04-hardware)** | §2 Esquemático de hardware | BOM, pinout, protección eléctrica, calibración y gemelo digital 3D. |
| **05** | **[Software y Red](05-software-y-red)** | §2 UML por módulo | Firmware no bloqueante, MQTT, SQLite, Ubidots y dashboards. |
| **06** | **[Módulo de IA](06-modulo-ia)** | §2 Módulo de IA | Pipeline, prompts, código y validación de salidas. |
| **07** | **[Pruebas y Validación](07-pruebas-y-validacion)** | §3 Config. experimental · §4 Autoevaluación | Banco de pruebas, matriz QA y criterios de aceptación. |
| **08** | **[Resultados y Análisis](08-resultados-y-analisis)** | §3 Resultados · §7 Video | Telemetría, KPIs, discusión y guion del video. |
| **09** | **[Modelo de Negocio](09-modelo-de-negocio)** | §5 Escalabilidad y negocio | Modelo B2G, CAPEX/OPEX, Business Model Canvas y proyección Sabana Centro. |
| **10** | **[Conclusiones y Retos](10-conclusiones)** | §5 Conclusiones y trabajo futuro | Cierre técnico, retos, lecciones y hoja de ruta. |
| **11** | **[Declaración de IA](11-declaracion-ia)** | §2 Declaración obligatoria | Herramientas, prompts, auditoría ética y validación humana. |
| **12** | **[Anexos y Referencias](12-anexos)** | §5 Referencias · §6 Anexos | Código, esquemáticos, datasheets, bibliografía IEEE y glosario. |

---

## 5. Accesos de demostración para evaluación (@juanmalk)

| Recurso | Acceso | Credenciales | Estado |
| :--- | :--- | :--- | :---: |
| **Tablero local embebido (WLAN)** | `http://wms-esp32.local` · alternativa `http://192.168.4.1` | Usuario: `admin` · Contraseña: pendiente | Parcial |
| **Tablero global (Ubidots)** | pendiente de enlace público | Token de solo lectura: pendiente | Pendiente |
| **Video demostrativo** | pendiente de enlace YouTube/Drive | — | Pendiente |
| **Repositorio** | <https://github.com/MarshallGomez1103/IoT_Challenge3> | — | Parcial |

---

<p align="center">
  <img width="80" height="80" alt="Unisabana" src="https://github.com/user-attachments/assets/3c6d9a65-70ca-4f21-83c9-ff085adb5ca8" />
</p>
<p align="center"><i>Universidad de La Sabana · Facultad de Ingeniería · Internet de las Cosas (2026-2) · Challenge #3 — Entrega: 9/Nov/2026</i></p>

---
**Navegación:** [01 · Contexto y Requisitos →](01-contexto-y-requisitos)
