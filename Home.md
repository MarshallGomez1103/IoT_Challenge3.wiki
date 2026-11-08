# Water Monitoring System (WMS)

**Plataforma de monitoreo hidrometeorológico de bajo costo para la Sabana Centro de Cundinamarca: telemetría distribuida, fusión sensorial y soporte de decisiones por IA ante la crisis hídrica de 2026.**

**Estado:** Prototipo Funcional | **Hardware:** ESP32 & Raspberry Pi 4 | **Red:** MQTT & WLAN local
**Nube:** Ubidots | **Persistencia:** SQLite | **IA:** Gemini API | **Periodo:** Sabana 2026-2

**El Fenómeno de El Niño 2026 amenaza el suministro hídrico de la Sabana Centro.** WMS responde con telemetría distribuida, fusión sensorial e inteligencia artificial para anticipar el estrés hídrico y apoyar decisiones de racionamiento antes de que sea irreversible.

---

## ¿Qué es WMS?

El **Fenómeno de El Niño 2026** ha intensificado la presión sobre las fuentes hídricas de la **Sabana Centro de Cundinamarca**. Según el IDEAM [1] y la CAR Cundinamarca [2], **20 municipios de la región se encuentran en riesgo extremo** de desabastecimiento, con **16 escenarios críticos** identificados en el plan de contingencia regional [3, 4]. El suministro de más de 400 000 habitantes depende de reservorios con escasa instrumentación, y esta brecha de observación es el principal obstáculo para la gestión preventiva.

WMS cierra esa brecha con un ecosistema IoT de cuatro capas cooperativas (Borde, Gateway, Nube e Inteligencia Artificial). La arquitectura combina un **ESP32** (adquisición por ISR, tablero WLAN y alertas físicas) y un Gateway **Raspberry Pi** con broker **Mosquitto**, persistencia **SQLite** y orquestación hacia la **API de Gemini** y **Ubidots** para visibilidad y control global.

---

## System Snapshot

> **Sensórica e Interfaces**
> | Variable / Componente | Sensor | Bus / Interfaz |
> |---|---|---|
> | Nivel de agua | HC-SR04 | GPIO (`TRIG` 18 / `ECHO` 19 con ISR y divisor 3.3 V) |
> | Temperatura y Humedad | DHT11 | Single-bus (`GPIO 27`) |
> | Presión atmosférica | BMP180 | I²C (`SDA 21` / `SCL 22`) |
> | Radiación solar relativa | LDR | ADC 12 bits (`GPIO 34`) |
> | Evaporación potencial | Modelo físico Rohwer/Dalton | Cálculo embebido virtual (fusión T + HR + P + luz) |

> **Cómputo y Conectividad**
> | Capa | Detalle Técnico |
> |---|---|
> | Nodo embebido | ESP32 · Superloop no bloqueante + ISRs · Servidor HTTP local |
> | Gateway local | Raspberry Pi 4 · Broker Mosquitto · Persistencia SQLite |
> | Telemetría | MQTT bidireccional sobre TCP/IP (Local y Cloud) |
> | Redundancia | Cola SQLite + reenvío automático tras reconexión |

> **Seguridad y Control Remoto**
> | Capa | Mecanismo Implementado |
> |---|---|
> | Tablero local (ESP32) | HTTP Basic Auth sobre servidor web embebido |
> | Gateway (Mosquitto) | Autenticación usuario/contraseña + ACL estricta por tópico |
> | Tablero global (Ubidots) | API Token + RBAC por dashboard |
> | Actuadores | Comando ACK autenticado vía tópico restringido (`wms/cmd/actuator/ack`) |

---

## Centro de Control y Demostración en Video

*Video demostrativo funcional del Challenge #3, grabado por el equipo y reproducible sin descarga:*
[Insertar URL/Video de YouTube aquí]

### Accesos de Demostración para Evaluación (@juanmalk)

**1. Tablero Local Embebido (WLAN)**
Servido directamente por el ESP32 en la red local del laboratorio. Permite visualización y silenciado físico de la alarma vía endpoint `/actuator/ack`.
* **URL:** `http://wms-esp32.local` (o IP de la subred)
* **Usuario:** `admin` | **Contraseña:** `[Insertar Pass Local]`

**2. Tablero Global en la Nube (Ubidots)**
Panel de telemetría con históricos, alertas y control remoto vía MQTT (`wms/cmd/actuator/ack`).
* **Enlace Público:** `[Insertar URL del Dashboard Ubidots]`
* **Token de Lectura:** `[Insertar Token]`

---

## Mapa de Navegación de la Wiki

El detalle completo de esta arquitectura se desarrolla en los siguientes módulos (accesibles desde el menú lateral `_Sidebar`):

1. **[01 · Contexto y Requisitos](01-Contexto-y-Requisitos):** Crisis hídrica, pregunta guía y tablas RF/RNF.
2. **[02 · Equipo y Roles](02-Equipo-y-Roles):** Matriz RACI y contribuciones.
3. **[03 · Solución y Arquitectura](03-Solucion-y-Arquitectura):** Topología 4 capas, Estudio ACP y modelo 80/20.
4. **[04 · Hardware y Sensores](04-Hardware-y-Sensores):** BOM, esquemáticos y ruteo GPIO.
5. **[05 · Software y Red](05-Software-y-Red):** Firmware ESP32, Mosquitto, SQLite y Ubidots.
6. **[06 · Módulo de IA](06-Modulo-de-IA):** Pipeline y orquestación con Gemini API.
7. **[07 · Pruebas y Validación](07-Pruebas-y-Validacion):** Suite QA y autoevaluación del protocolo.
8. **[08 · Resultados y Video](08-Resultados-y-Video):** KPIs de latencia y telemetría.
9. **[09 · Conclusiones y Retos](09-Conclusiones-y-Retos):** Trabajo futuro y escalabilidad.
10. **[10 · Declaración de IA](10-Declaracion-de-IA):** Prompts auditables y validación técnica.
11. **[11 · Anexos y Referencias](11-Anexos-y-Referencias):** Código, datasheets y cuaderno Jupyter.

---

## Metadatos del Proyecto

| Campo | Detalle |
|---|---|
| **Fecha de entrega** | 9 de noviembre de 2026 (Wiki + ZIP Teams) |
| **Fecha de sustentación** | 10 de noviembre de 2026 · 1:00 pm (presencial) |
| **Equipo** | Andrés Suárez, Jasub Sastre, Thomas Gomez |
| **Docente Evaluador** | @juanmalk |
| **Programa** | Universidad de La Sabana (2026-2) |