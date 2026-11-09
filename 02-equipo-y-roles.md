# 02 · Equipo y Roles

![Módulo 02/11](https://img.shields.io/badge/Módulo%20Wiki-02%2F11-0ea5e9?style=for-the-badge)
![Dominio: Equipo y Contribuciones](https://img.shields.io/badge/Dominio-Equipo%20y%20Contribuciones-6366f1?style=for-the-badge)

**Propósito:** documentar de forma clara el rol, las actividades y las contribuciones de cada integrante, tal como exige el enunciado, y demostrar que la arquitectura de cuatro capas tiene un propietario técnico y soporte cruzado.

---

## 1. Perfiles del equipo

| Perfil | Ingeniero | Rol principal | Tareas asignadas |
| :---: | :--- | :--- | :--- |
| <img src="https://github.com/Jasub-Sastre.png?size=100" width="80" style="border-radius:50%"> | **David Jasub Sastre Arias** | Líder de proyecto · Arquitectura y Cloud | • Define la arquitectura general de las cuatro capas.<br>• Configura la telemetría MQTT hacia Ubidots y el tablero global.<br>• Lidera la planeación, los hitos y la integración final. |
| <img src="https://github.com/MarshallGomez1103.png?size=100" width="80" style="border-radius:50%"> | **Elioth Thomas Gomez Morales** | Ingeniero de hardware · Firmware embebido e IA | • Desarrolla el firmware ESP32 (ISR y planificador `millis()`).<br>• Integra la sensórica física (`HC-SR04`, `DHT11`, `BMP180`, `LDR`).<br>• Implementa el módulo de IA para detección de anomalías. |
| <img src="https://github.com/andresfelipevillas10.png?size=100" width="80" style="border-radius:50%"> | **Andrés Felipe Suárez Banoy** | Ingeniero de red local · Operaciones y Gateway | • Configura Raspberry Pi, broker Mosquitto y base de datos SQLite.<br>• Asegura la operación del gateway y la estrategia *Offline-First*.<br>• Redacta, estructura y mantiene la wiki. |

---

## 2. Matriz de responsabilidades (RACI)

| Fase / componente | Propietario (*Accountable*) | Soporte (*Consulted / Informed*) |
| :--- | :--- | :--- |
| **1. Arquitectura y nube (Ubidots / MQTT)** | David Jasub Sastre | Andrés Suárez |
| **2. Hardware y firmware de borde (ESP32)** | Elioth Thomas Gomez | David Jasub Sastre |
| **3. Gateway y base de datos (RPi / SQLite)** | Andrés Suárez | Elioth Thomas Gomez |
| **4. Pruebas físicas, calibración e IA** | Elioth Thomas Gomez | Andrés Suárez |
| **5. Documentación técnica (wiki)** | Andrés Suárez | Equipo completo |

---

## 3. Contribuciones por módulo de la wiki

Esta tabla permite verificar que **todos los integrantes aportaron** a la solución y a su documentación.

| Módulo | Autor principal | Revisor | Evidencia del aporte |
| :--- | :--- | :--- | :--- |
| 01 · Contexto y requisitos | David Sastre | Andrés Suárez | Redacción de RF/RNF y restricciones |
| 02 · Equipo y roles | Andrés Suárez | Equipo | Matriz RACI y bitácora |
| 03 · Solución y arquitectura | David Sastre | Elioth Gomez | Diagramas de bloques y modelo de negocio |
| 04 · Hardware y esquemáticos | Elioth Gomez | Andrés Suárez | Pinout, BOM y calibración |
| 05 · Software y red | Elioth Gomez / Andrés Suárez | David Sastre | Firmware, MQTT y SQLite |
| 06 · Módulo de IA | Elioth Gomez | David Sastre | Pipeline y prompts |
| 07 · Pruebas y validación | Elioth Gomez | Andrés Suárez | Matriz QA y banco de pruebas |
| 08 · Resultados y análisis | David Sastre | Elioth Gomez | KPIs y video |
| 09 · Conclusiones | Equipo | — | Cierre técnico |
| 10 · Declaración de IA | Andrés Suárez | Equipo | Auditoría de herramientas |
| 11 · Anexos y referencias | Andrés Suárez | Equipo | Código y bibliografía |

---

## 4. Bitácora de trabajo

El enunciado exige trazabilidad de las actividades. La bitácora se mantiene en **Airtable**, donde el equipo registra en tiempo real la fecha, el integrante, la actividad, la evidencia y el estado de cada avance.

> **Bitácora en tiempo real:** [Abrir en Airtable](https://airtable.com/app8d8vPCEn8xKzxy/pagjSZa25J5xyV1IK?share=show)

Adicionalmente, el control de versiones y la auditoría de contribuciones técnicas (firmware, configuración de servidor y análisis de datos) se gestionan mediante el **historial de commits del repositorio**, lo que garantiza trazabilidad transparente.

---
**Navegación:** [← 01 · Contexto y Requisitos](01-contexto-y-requisitos) · [Inicio](Home) · [03 · Solución y Arquitectura →](03-solucion-y-arquitectura)
