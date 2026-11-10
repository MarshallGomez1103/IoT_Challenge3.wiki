# 02 · Equipo y Roles

![Módulo 02/12](https://img.shields.io/badge/Módulo%20Wiki-02%2F12-0ea5e9?style=for-the-badge)
![Dominio: Equipo y Contribuciones](https://img.shields.io/badge/Dominio-Equipo%20y%20Contribuciones-6366f1?style=for-the-badge)

**Propósito:** documentar de forma clara el rol, las actividades y las contribuciones de cada integrante, tal como exige el enunciado, y demostrar que la arquitectura de cuatro capas tiene un propietario técnico y soporte cruzado.

---

## 1. Perfiles del equipo

| Perfil | Ingeniero | Rol principal | Tareas asignadas |
| :---: | :--- | :--- | :--- |
| <img src="https://github.com/Jasub-Sastre.png?size=100" width="80" style="border-radius:50%"> | **David Jasub Sastre Arias** | Líder de proyecto · Arquitectura y Cloud | • Define la arquitectura general de las cuatro capas.<br>• Configura la telemetría MQTT hacia Ubidots y el tablero global.<br>• Lidera la planeación, los hitos y la integración final. |
| <img src="https://github.com/MarshallGomez1103.png?size=100" width="80" style="border-radius:50%"> | **Elioth Thomas Gomez Morales** | Ingeniero de Hardware, Firmware, Gateway e IA | • Desarrolla el firmware ESP32 (ISR de captura ultrasónica y planificador `millis()`).<br>• Integra la sensórica física (`HC-SR04`, `DHT11`, `BMP180`, `LDR`) y acondicionamiento eléctrico.<br>• Configura el gateway en Raspberry Pi 5, broker Mosquitto y base de datos SQLite (*Offline-First*).<br>• Implementa el módulo de IA para predicción y detección de anomalías. |
| <img src="https://github.com/andresfelipevillas10.png?size=100" width="80" style="border-radius:50%"> | **Andrés Felipe Suárez Banoy** | Jefe de Documentación, Diagramación y Asistencia Técnica | • Lidera la estructuración, redacción y publicación de la wiki técnica y entregables.<br>• Diseña la diagramación arquitectónica, esquemas conceptuales y el gemelo digital 3D.<br>• Asistencia técnica transversal en la integración, recopilación de evidencias y control de versiones. |

---

## 2. Matriz de responsabilidades (RACI)

| Fase / componente | Propietario (*Accountable*) | Soporte (*Consulted / Informed*) |
| :--- | :--- | :--- |
| **1. Arquitectura y nube (Ubidots / MQTT)** | David Jasub Sastre | Andrés Suárez |
| **2. Hardware, sensórica y firmware de borde (ESP32)** | Elioth Thomas Gomez | David Jasub Sastre |
| **3. Gateway local y persistencia (Raspberry Pi 5 / SQLite)** | Elioth Thomas Gomez | David Jasub Sastre |
| **4. Inteligencia Artificial y calibración** | Elioth Thomas Gomez | David Jasub Sastre |
| **5. Documentación técnica, diagramación y gemelo digital (Wiki)** | Andrés Suárez | Elioth Thomas Gomez |
| **6. Asistencia técnica transversal y control de calidad** | Andrés Suárez | Equipo completo |

---

## 3. Contribuciones por módulo de la wiki

Esta tabla permite verificar que **todos los integrantes aportaron** activamente a la solución y a su documentación técnica, destacando el liderazgo de documentación y diagramación junto con la autoría técnica especializada:

| Módulo | Autor principal | Revisor / Soporte técnico | Evidencia del aporte |
| :--- | :--- | :--- | :--- |
| 01 · Contexto y requisitos | Andrés Suárez | David Sastre | Formalización de problemática regional, RF/RNF y restricciones |
| 02 · Equipo y roles | Andrés Suárez | Equipo completo | Perfiles, matriz RACI y gobernanza de la bitácora |
| 03 · Solución y arquitectura | David Sastre | Andrés Suárez | Arquitectura de 4 capas, diagramas de bloques y flujo de datos |
| 04 · Hardware y esquemáticos | Andrés Suárez | Elioth Gomez | Esquemáticos, pinout, BOM y especificaciones de ensamble |
| 05 · Software y red | Andrés Suárez | Elioth Gomez | Firmware no bloqueante, tópicos MQTT y persistencia SQLite |
| 06 · Módulo de IA | Elioth Gomez | Andrés Suárez | Pipeline de IA, orquestación Gemini y casos de uso |
| 07 · Pruebas y validación | Andrés Suárez | Elioth Gomez | Matriz de pruebas QA-01 a QA-06 y banco de validación |
| 08 · Resultados y análisis | David Sastre | Andrés Suárez | Análisis de métricas, gráficas de telemetría y consolidación |
| 09 · Modelo de negocio | Andrés Suárez | David Sastre | Estudio de viabilidad B2G, CAPEX/OPEX, Business Model Canvas y TRL |
| 10 · Conclusiones y retos | Andrés Suárez | David Sastre | Síntesis técnica, lecciones aprendidas y hoja de ruta futura |
| 11 · Declaración de IA | Andrés Suárez | Elioth Gomez | Auditoría de herramientas de IA, prompts y ética de ingeniería |
| 12 · Anexos y referencias | Andrés Suárez | David Sastre | Integración del gemelo digital 3D, repositorios y bibliografía IEEE |

---

## 4. Bitácora de trabajo

El enunciado exige trazabilidad de las actividades. La bitácora se mantiene en **Airtable**, donde el equipo registra en tiempo real la fecha, el integrante, la actividad, la evidencia y el estado de cada avance.

> **Bitácora en tiempo real:** [Abrir en Airtable](https://airtable.com/app8d8vPCEn8xKzxy/pagjSZa25J5xyV1IK?share=show)

Adicionalmente, el control de versiones y la auditoría de contribuciones técnicas (firmware, configuración de servidor y análisis de datos) se gestionan mediante el **historial de commits del repositorio**, lo que garantiza trazabilidad transparente.

---
**Navegación:** [← 01 · Contexto y Requisitos](01-contexto-y-requisitos) · [Inicio](Home) · [03 · Solución y Arquitectura →](03-solucion-y-arquitectura)
