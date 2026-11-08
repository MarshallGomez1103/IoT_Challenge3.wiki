# 02 · Equipo y Roles

**Tres ingenieros, cuatro capas.** La arquitectura del Challenge #3 distribuye el Borde, el Gateway, la Nube y la Inteligencia Artificial en responsabilidades claras y complementarias, garantizando que cada nivel del sistema tenga un propietario técnico definido y un soporte cruzado.

---

## Perfiles del Equipo y Roles Técnicos

| Perfil | Ingeniero | Rol Principal | Tareas Asignadas |
| :---: | :--- | :--- | :--- |
| <img src="https://github.com/Jasub-Sastre.png?size=100" width="80" style="border-radius:50%"> | **David Jasub Sastre Arias** | Líder de Proyecto · Arquitectura y Cloud | • Define la arquitectura general de las 4 capas.<br>• Configura la telemetría MQTT hacia Ubidots y el tablero global.<br>• Lidera la planeación, hitos del cronograma y la integración final. |
| <img src="https://github.com/MarshallGomez1103.png?size=100" width="80" style="border-radius:50%"> | **Elioth Thomas Gomez Morales** | Ing. de Hardware · Firmware Embebido e IA | • Desarrolla el firmware ESP32 (ISRs y planificador `millis()`).<br>• Integra la sensórica física (`HC-SR04`, `DHT11`, `BMP180`, `LDR`).<br>• Implementa el módulo de IA para detección de anomalías. |
| <img src="https://github.com/andresfelipevillas10.png?size=100" width="80" style="border-radius:50%"> | **Andrés Felipe Suárez Banoy** | Ing. de Red Local · Operaciones y Gateway | • Configura Raspberry Pi, broker Mosquitto y base de datos SQLite.<br>• Asegura la operación del Gateway y la estrategia *Offline-First*.<br>• Redacta, estructura y mantiene la documentación de la Wiki. |

*(Nota: Si las fotos no cargan correctamente, verifica que el nombre de usuario de GitHub en la URL de la imagen corresponda exactamente al perfil real).*

---

## Matriz de Responsabilidades (RACI)

| Fase / Componente del Sistema | Propietario (*Accountable*) | Soporte (*Consulted/Informed*) |
|---|---|---|
| **1. Arquitectura y Nube (Ubidots / MQTT)** | David Jasub Sastre | Andrés Suárez |
| **2. Hardware y Firmware de Borde (ESP32)** | Elioth Thomas Gomez | David Jasub Sastre |
| **3. Gateway y Base de Datos (RPi / SQLite)** | Andrés Suárez | Elioth Thomas Gomez |
| **4. Pruebas Físicas, Calibración e IA** | Elioth Thomas Gomez | Andrés Suárez |
| **5. Documentación Técnica (Wiki)** | Andrés Suárez | Equipo Completo |

---

## Trazabilidad y Bitácora de Trabajo

Para dar cumplimiento estricto a los criterios de evaluación, el registro detallado de reuniones, hitos, asignación de tareas y control de cambios operativos se encuentra documentado en la bitácora oficial del equipo:

> **[📘 Abrir Bitácora Oficial de Trabajo WMS — Challenge #3](INSERTAR_ENLACE_AQUÍ)**

Adicionalmente, el control de versiones de software y la auditoría de las contribuciones técnicas de cada ingeniero (firmware, configuración de servidor y análisis de datos) se gestionan de forma inmutable a través del **historial de commits del repositorio en GitHub**, garantizando una trazabilidad técnica transparente.

---
**Navegación:** [← 01 · Contexto y Requisitos](01-Contexto-y-Requisitos) | [03 · Solución y Arquitectura →](03-Solucion-y-Arquitectura)