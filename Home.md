# Water Monitoring System

> [!IMPORTANT]
> La arquitectura y las características descritas son propuestas pendientes de comprobación mediante implementación y evidencia reproducible.


Plataforma de monitoreo hidrometeorológico de bajo costo para la Sabana Centro de Cundinamarca: telemetría distribuida, fusión sensorial y soporte de decisiones por IA ante la crisis hídrica de 2026.

🔎 Estado: diseño y funcionamiento pendientes de verificación
🔧 Hardware: ESP32 & RPi 4
📡 Red: MQTT & WLAN

☁️ Nube: Ubidots

🗄️ Persistencia: SQLite
🧠 IA: Gemini API
🎓 Universidad: Sabana 2026-2

**El Fenómeno de El Niño 2026 amenaza el suministro hídrico de la Sabana Centro.** WMS responde con telemetría distribuida, fusión sensorial e inteligencia artificial para anticipar el estrés hídrico antes de que sea irreversible.

***

## Autoría de la documentación

Autor: [Andrés Felipe Suárez Banoy](https://github.com/andresfelipevillas10). Coautor: [Elioth Thomas Gomez Morales](https://github.com/MarshallGomez1103).

## ⬡ ¿Qué es WMS?

El [Fenómeno de El Niño 2026](https://www.ideam.gov.co) ha intensificado la presión sobre las fuentes hídricas de la **Sabana Centro de Cundinamarca**. Según el IDEAM \[1] y la CAR Cundinamarca \[2], **20 municipios de la región se encuentran en riesgo extremo** de desabastecimiento hídrico, con **16 escenarios críticos** identificados en el más reciente plan de contingencia regional \[3]\[4]. El suministro de más de 400 000 habitantes depende de reservorios superficiales con escasa instrumentación, y esta brecha de observación es el principal obstáculo para la gestión preventiva del recurso.

WMS propone una red de nodos de bajo costo para adquirir y transmitir variables hidrometeorológicas.

La arquitectura prevista combina un ESP32 con sensores, tablero local y comunicación MQTT; un gateway Raspberry Pi con [Mosquitto](https://mosquitto.org) y SQLite; y [Ubidots](https://ubidots.com) como plataforma en la nube. También contempla alarmas locales y consultas a una API de IA. La implementación y el funcionamiento integrado están pendientes de comprobación.

***

## ⚡ System Snapshot

> [!NOTE]
>
> Ficha técnica de la propuesta. Ver especificación completa en [Hardware y Sensores](04-hardware) y [Software y Red](05-software-y-red).

> **Sensórica**
>
> | Variable | Sensor | Bus / Interfaz |
> | - | - | - |
> | Nivel de agua | HC-SR04 (ultrasónico) | GPIO — trigger/echo + ISR de eco |
> | Temperatura / Humedad | DHT11 | Single-bus (OneWire) |
> | Presión atmosférica | BMP180 | I²C (SDA/SCL) |
> | Radiación solar relativa | LDR (fotorresistencia) | ADC 12 bits (GPIO34) |
> | Evaporación potencial | Variable derivada — calculada en gateway | Método Hargreaves (T + Rad\_LDR) |

> **Cómputo y Red**
>
> | Componente | Detalle |
> | - | - |
> | Nodo embebido | ESP32 · Superloop no bloqueante + ISRs · servidor HTTP local |
> | Gateway local | Raspberry Pi 4 · Mosquitto broker · SQLite |
> | Protocolo campo → gateway | MQTT bidireccional (TCP/IP · WLAN) |
> | Protocolo gateway → nube | MQTT → [Ubidots](https://ubidots.com) (token auth) |
> | Meta de latencia borde → gateway | Menos de 2 s; pendiente de medición |
> | Meta de latencia gateway → nube | Menos de 10 s; pendiente de medición |
> | Redundancia | SQLite local + reenvío automático en reconexión |

> **Seguridad**
>
> | Capa | Mecanismo |
> | - | - |
> | Tablero local (ESP32) | HTTP Basic Auth sobre servidor embebido |
> | Gateway (Mosquitto) | Usuario + contraseña · ACL por tópico |
> | Tablero global (Ubidots) | API Token + RBAC por dashboard |
> | Actuadores remotos | Comando ACK autenticado vía tópico MQTT restringido |

> **IA y Actuación**
>
> | Función | Implementación |
> | - | - |
> | Modelo de IA | [Gemini API](https://ai.google.dev) — inferencia en nube |
> | Orquestación | Gateway RPi · Python · prompts auditables |
> | Análisis | Detección de anomalías · soporte de racionamiento |
> | Actuadores in situ | LCD · LED RGB · buzzer |
> | Control remoto | ACK/SILENCE autenticado vía tópico MQTT restringido |

***

## ◈ Centro de Control & Demostración en Video

> [!WARNING]
>
> El video de demostración está pendiente de incorporación.

Video de validación pendiente de incorporación.

> **[Tablero Local (WLAN)](http://wms-esp32.local)**
>
> La propuesta contempla un tablero servido por el ESP32 en la red local. Su disponibilidad está pendiente de verificación.
>
> * Dirección: `http://wms-esp32.local` (o la IP asignada por DHCP)
> * Credenciales: no publicadas
>
> Se propone el silenciado de alarmas mediante el endpoint `/actuator/ack`; está pendiente de verificación.

> **Tablero Global (Ubidots Cloud): pendiente de incorporar**
>
> Panel de telemetría en la nube con históricos, alertas y control remoto de actuadores vía tópico MQTT `wms/cmd/actuator/ack`.
>
> **Acceso de invitado (docente):**
>
> * Enlace de dashboard: Pendiente de incorporar
> * Token de lectura: Pendiente de incorporar
>
> El tópico definitivo y la autorización para el apagado remoto están pendientes de definición y verificación.

***

## ⬡ Mapa de Navegación de la Wiki

> **[01 · Contexto y Requisitos](01-contexto-y-requisitos)**
>
> Diagnóstico de la crisis hídrica, pregunta guía y justificación del proyecto.

> **[02 · Equipo y Roles](02-equipo-y-roles)**
>
> Perfiles técnicos, matriz RACI y metodología de trabajo del equipo.

> **[03 · Solución y Arquitectura](03-solucion-y-arquitectura)**
>
> Topología Edge-to-Cloud, restricciones de diseño, estándares de ingeniería y modelo de negocio.

> **[04 · Hardware y Sensores](04-hardware)**
>
> BOM, ruteo de pines, protección eléctrica y calibración del nodo.

> **[05 · Software y Red (MQTT)](05-software-y-red)**
>
> Firmware ESP32, servidor web embebido, tópicos MQTT, gateway RPi, SQLite y Ubidots.

> **[06 · Módulo de IA](06-modulo-ia)**
>
> Pipeline de datos, prompts auditables, detección de anomalías y soporte a la decisión vía Gemini API.

> **[07 · Pruebas y Validación](07-pruebas-y-validacion)**
>
> Banco de pruebas, suite QA y autoevaluación crítica del protocolo.

> **[08 · Resultados y Video](08-resultados-y-analisis)**
>
> Análisis de telemetría, KPIs y video demostrativo de validación.

> **[09 · Conclusiones y Retos](09-conclusiones)**
>
> Conclusiones, troubleshooting y roadmap de escalabilidad industrial.

> **[10 · Declaración de IA](10-declaracion-ia)**
>
> Declaración ética y metodológica del uso de IA con prompts auditables (requerido por pliego).

> **[11 · Anexos y Referencias](11-anexos)**
>
> Repositorio, datasheets, bibliografía, glosario y licencia.

***

## ▸ Metadatos del Proyecto

> **Ficha del proyecto (equipo, fechas, docente)**
>
> | Campo | Detalle |
> | - | - |
> | **Fecha de entrega (wiki + ZIP en Teams)** | `9 de noviembre de 2026` |
> | **Fecha de sustentación** | `10 de noviembre de 2026 · 1:00 pm / 1:30 pm (presencial)` |
> | **Equipo de desarrollo** | `Andrés Suárez, Jasub Sastre, Thomas Gomez` |
> | **Docente** | `@juanmalk` |
> | **Programa** | Universidad de La Sabana · Periodo 2026-2 |
> | **Wiki en GitHub** | [IoT Challenge 3](https://github.com/MarshallGomez1103/IoT_Challenge3/wiki) |
