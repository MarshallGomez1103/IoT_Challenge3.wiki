# 02 ◈ Equipo y Roles

> [!IMPORTANT]
> La arquitectura y las características descritas son propuestas pendientes de comprobación mediante implementación y evidencia reproducible.


Perfiles técnicos, matriz RACI y metodología de trabajo del equipo WMS a través de las cuatro capas de la arquitectura IoT.

![Módulo Wiki 02/11](https://img.shields.io/badge/Módulo%20Wiki-02%2F11-0ea5e9?style=for-the-badge)

![Dominio: Organización & Gestión](https://img.shields.io/badge/Dominio-Organización%20%26%20Gestión-6366f1?style=for-the-badge)


# Equipo y Roles ⬡ Sinergia e Ingeniería Distribuida

**Tres ingenieros, cuatro capas.** La arquitectura del Challenge #3 reparte el borde, el gateway, la nube y la IA en responsabilidades claras y complementarias, de modo que cada nivel del sistema tenga un dueño técnico y un soporte definido.

***

## ◈ Perfiles del Equipo y Roles Técnicos

> **David Jasub Sastre Arias**
>
> Foto - David Jasub Sastre Arias: pendiente de incorporar
>
> David Jasub Sastre Arias
>
> **Líder de Proyecto · Arquitectura e Integración Cloud/MQTT**
>
> ▸ Define la arquitectura general de las cuatro capas y la coordinación entre módulos.
>
> ▸ Configura la telemetría MQTT bidireccional hacia Ubidots y el dashboard global.
>
> ▸ Lidera la planeación, los hitos del cronograma y la integración final del sistema.

> **Elioth Thomas Gomez Morales**
>
> Foto - Elioth Thomas Gomez Morales: pendiente de incorporar
>
> Elioth Thomas Gomez Morales
>
> **Ingeniero de Hardware · Firmware Embebido e IA**
>
> ▸ Desarrolla el firmware del ESP32, incluidas las rutinas de interrupción (ISR) no bloqueantes.
>
> ▸ Integra y ensambla la sensórica física (HC-SR04, DHT11/DHT22, BMP180 y LDR/BH1750 (alternativas por definir)).
>
> ▸ Implementa el módulo de IA para predicción hídrica y detección de anomalías.

> **Andrés Felipe Suárez Banoy**
>
> Foto - Andrés Felipe Suárez Banoy: pendiente de incorporar
>
> Andrés Felipe Suárez Banoy
>
> **Ingeniero de Red Local · Operaciones y Technical Writer**
>
> ▸ Configura la Raspberry Pi, el broker Mosquitto MQTT y la persistencia en SQLite.
>
> ▸ Opera el gateway de borde y asegura la estrategia Offline First.
>
> ▸ Redacta y mantiene la documentación oficial de la Wiki.

> [!NOTE]
>
> Los perfiles se actualizaron para cubrir la nueva infraestructura distribuida del Challenge #3: Borde (ESP32), Gateway (Raspberry Pi + SQLite), Nube (Ubidots vía MQTT) y Módulo de IA.

***

## ⚡ Matriz de Responsabilidades (RACI)

| Fase / Componente del proyecto | Líder Principal | Soporte Técnico |
| - | - | - |
| **1. Arquitectura y Nube (Ubidots / MQTT)** | David Sastre | Andrés Suárez |
| **2. Hardware y Firmware de Borde (ESP32)** | Elioth Gomez | David Sastre |
| **3. Gateway y Base de Datos (Raspberry Pi / SQLite)** | Andrés Suárez | Elioth Gomez |
| **4. Pruebas Físicas y Calibración** | Elioth Gomez | Andrés Suárez |
| **5. Documentación y Gestión (Wiki)** | Andrés Suárez | David Sastre |

***

## ▸ Bitácora de Trabajo y Trazabilidad

La bitácora y los registros de las actividades del equipo están pendientes de incorporación.

***

## ◈ Declaración sobre Uso de Inteligencia Artificial

> [!NOTE]
>
> Los usos de IA y su evidencia se documentarán en [10. Declaración de IA](10-declaracion-ia).

***

[← 01. Contexto y Requisitos](01-contexto-y-requisitos)
[03. Solución y Arquitectura →](03-solucion-y-arquitectura)
