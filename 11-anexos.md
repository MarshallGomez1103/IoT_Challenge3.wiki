# 11 ◈ Anexos y Referencias

> [!IMPORTANT]
> La arquitectura y las características descritas son propuestas pendientes de comprobación mediante implementación y evidencia reproducible.


Repositorio y código fuente, datasheets, bibliografía técnica, glosario y licencia del proyecto Water Monitoring System (WMS).

![Módulo Wiki 11/11](https://img.shields.io/badge/Módulo%20Wiki-11%2F11-0ea5e9?style=for-the-badge)

![Dominio: Anexos & Referencias](https://img.shields.io/badge/Dominio-Anexos%20%26%20Referencias-6366f1?style=for-the-badge)


# Anexos y Referencias

**Material de soporte, fuentes técnicas y recursos del proyecto.** Esta sección centraliza el código, las hojas de datos, la bibliografía y el glosario que respaldan el desarrollo del WMS.

***

## ◈ Repositorio y Código Fuente

> **Repositorio del Proyecto: pendiente de incorporar**
>
> Código fuente completo del firmware ESP32, scripts del gateway y configuración.

> **Firmware ESP32: pendiente de incorporar**
>
> Sketch del nodo de borde: adquisición por ISR, fusión 80/20 y cliente MQTT.

> **Gateway (Raspberry Pi): pendiente de incorporar**
>
> Scripts de suscripción MQTT, persistencia SQLite y bridge hacia Ubidots.

> **Dashboard Ubidots: pendiente de incorporar**
>
> Tablero global de telemetría y control remoto de alarmas.

***

## ⬡ Datasheets y Referencias Técnicas

| Componente | Documento | Enlace |
| - | - | - |
| **ESP32** | Datasheet del microcontrolador | Pendiente de incorporar |
| **HC-SR04** | Sensor ultrasónico de distancia | Pendiente de incorporar |
| **DHT11 / DHT22** | Sensor de temperatura y humedad | Pendiente de incorporar |
| **BMP180** | Sensor barométrico de presión (I2C) | Pendiente de incorporar |
| **Mosquitto** | Documentación del broker MQTT | Pendiente de incorporar |
| **Ubidots** | Documentación de la plataforma IoT | Pendiente de incorporar |

***

## ▸ Bibliografía y Fuentes

> [!NOTE]
>
> Las citas completas en formato IEEE están pendientes de incorporación.

* **CAR (Corporación Autónoma Regional):** reporte de municipios en riesgo hídrico. Pendiente de incorporar
* **IDEAM:** pronósticos climáticos y Fenómeno de El Niño 2026. Pendiente de incorporar
* **Documentación técnica de FreeRTOS / ESP-IDF:** referencia pendiente.
* **Especificación del protocolo MQTT (OASIS):** referencia pendiente.
***

## ⚡ Glosario Técnico

| Término | Definición |
| - | - |
| **Edge Computing** | Procesamiento de datos en el nodo de borde, cerca de la fuente, en lugar de en la nube. |
| **ISR** | Rutina de servicio de interrupción; ejecuta código ante un evento de hardware sin bloquear el flujo principal. |
| **Broker MQTT** | Servidor intermediario que enruta mensajes entre publicadores y suscriptores (Mosquitto). |
| **QoS** | Calidad de servicio: nivel de garantía de entrega de un mensaje MQTT. |
| **WLAN Hotspot** | Red local inalámbrica que sirve el tablero in situ del ESP32. |
| **Persistencia SQLite** | Almacenamiento local de la telemetría en el gateway para tolerancia a fallos. |
| **ACK (Acknowledge)** | Confirmación de recepción; aquí, orden de silenciado remoto de la alarma. |
| **Offline First** | Filosofía de diseño que garantiza operación continua aun sin conectividad a Internet. |
| **Índice de Riesgo (Fusión)** | Métrica ponderada 80/20 que combina nivel físico y variables ambientales. |

***

## ◈ Licencia

> [!NOTE]
>
> Proyecto académico desarrollado para el **Challenge #3 - Internet de las Cosas**, Facultad de Ingeniería, **Universidad de La Sabana (2026-2)**. Licencia: Pendiente de incorporar

***

[← 10. Declaración de IA](10-declaracion-ia)
[00. Inicio →](Home)
