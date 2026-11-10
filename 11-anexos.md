# 11 · Anexos y Referencias

![Módulo 11/11](https://img.shields.io/badge/Módulo%20Wiki-11%2F11-0ea5e9?style=for-the-badge)
![Dominio: Anexos & Referencias](https://img.shields.io/badge/Dominio-Anexos%20%26%20Referencias-6366f1?style=for-the-badge)

**Propósito:** centralizar el código fuente, los esquemáticos, los datasheets, la bibliografía IEEE, el glosario y la licencia que respaldan el proyecto.

> **📍 Ubicación en la guía:** Enunciado §5 *Referencias* y §6 *Anexos: código documentado, esquemáticos y material complementario*.

> **⚠️ Estado actual:** el repositorio solo contiene `README.md`; el código, los esquemáticos y el cuaderno aún deben publicarse. Esta página es la **plantilla de anexos** para completarlos.

---

## 1. Repositorio y código fuente

| Recurso | Estado | Enlace |
| :--- | :---: | :--- |
| **Repositorio del proyecto** | 🟡 | <https://github.com/MarshallGomez1103/IoT_Challenge3> |
| **Firmware ESP32** | ⬜ | *pendiente de subir* |
| **Gateway (Raspberry Pi)** | ⬜ | *pendiente de subir* |
| **Módulo de IA** | ⬜ | *pendiente de subir* |
| **Dashboard Ubidots** | ⬜ | *pendiente de enlace público* |

### 1.1 Estructura de carpetas propuesta

```text
IoT_Challenge3/
├── firmware/
│   └── esp32_wms/
│       └── esp32_wms.ino
├── gateway/
│   ├── bridge_mqtt.py
│   ├── ia_analyst.py
│   ├── requirements.txt
│   └── systemd/
│       └── wms-bridge.service
├── docs/
│   ├── esquematico.pdf
│   ├── pinout.png
│   └── cuaderno_acp.ipynb
├── data/
│   └── muestra_telemetria.csv
└── README.md
```

> **📝 TODO — Código**
> Subir cada archivo con comentarios de cabecera (autor, fecha, propósito) y enlazarlo en la tabla. El código debe compilar/ejecutarse tal como se publica.

---

## 2. Esquemáticos y material de hardware

| Material | Formato | Ubicación |
| :--- | :--- | :--- |
| Esquemático eléctrico | PDF / PNG | *pendiente* |
| Archivo fuente (KiCad/Fritzing) | `.kicad_sch` / `.fzz` | *pendiente* |
| Pinout del nodo | PNG | *pendiente* |
| Modelo 3D / encapsulado | Enlace | [Visor externo](https://fancy-faloodeh-f69a43.netlify.app) |
| Fotografías del montaje | JPG/PNG | *pendiente* |

---

## 3. Cuaderno de análisis (ACP)

El estudio de componentes principales sobre el Embalse del Neusa y NASA POWER (31 días, agosto 2024) sustenta el contraste entre la regla 80/20 y el análisis regional.

| Recurso | Estado | Enlace |
| :--- | :---: | :--- |
| Cuaderno `.ipynb` | ⬜ | *pendiente* |
| Dataset de entrada | ⬜ | *pendiente* |
| Gráficas exportadas | ⬜ | *pendiente* |

> **📝 TODO — Cuaderno**
> Publicar el notebook con celdas ejecutadas y una nota de reproducibilidad (versión de Python y librerías).

---

## 4. Datasheets y documentación técnica

| Componente | Documento | Enlace |
| :--- | :--- | :--- |
| **ESP32** | Datasheet del microcontrolador | *pendiente* |
| **HC-SR04** | Sensor ultrasónico de distancia | *pendiente* |
| **DHT11** | Sensor de temperatura y humedad | *pendiente* |
| **BMP180** | Sensor barométrico de presión (I²C) | *pendiente* |
| **LCD 16×2 I²C** | Módulo con expansor PCF8574 | *pendiente* |
| **Mosquitto** | Documentación del broker MQTT | <https://mosquitto.org/documentation/> |
| **Ubidots** | Documentación de la plataforma IoT | <https://help.ubidots.com/> |
| **Gemini API** | Documentación de Google AI | <https://ai.google.dev/gemini-api/docs> |

---

## 5. Bibliografía (formato IEEE)

[1] Ministerio de Ambiente y Desarrollo Sostenible, “Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance,” Minambiente, Bogotá, Colombia, jun. 2026. [En línea]. Disponible: <https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/>

[2] Caracol Radio, “Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua,” Caracol Radio Bogotá, Sección Nacional, jun. 16, 2026. [En línea]. Disponible: <https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/>

[3] Infobae, “Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá,” Infobae Colombia, Sección Medio Ambiente, jul. 08, 2026. [En línea]. Disponible: <https://www.infobae.com/colombia/2026/07/08/fenomeno-de-el-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/>

[4] Gobernación de Cundinamarca, “Plan de Contingencia para el Fenómeno de El Niño,” Unidad Administrativa Especial para la Gestión del Riesgo de Desastres (UAEGRD), Bogotá, Colombia, Inf. Técnico, 2026. [En línea]. Disponible: <https://www.cundinamarca.gov.co/wcm/connect/107cf680-7a33-47d6-8f65-0d534e1de1e2/PLAN+DE+CONTINGENCIA+FEN%C3%93MENO+EL+NI%C3%91O.pdf?MOD=AJPERES&CONVERT_TO=url&CACHEID=ROOTWORKSPACE-107cf680-7a33-47d6-8f65-0d534e1de1e2-pV1Ji5v>

> **📝 TODO — Referencias adicionales**
> Añadir en formato IEEE: datasheet del ESP32, especificación MQTT 3.1.1 (OASIS), NASA POWER y cualquier fuente usada en el ACP. Numerar en orden de aparición.

---

## 6. Glosario técnico

| Término | Definición |
| :--- | :--- |
| **Edge Computing** | Procesamiento en el nodo de borde, cerca de la fuente, en lugar de la nube. |
| **ISR** | Rutina de servicio de interrupción; ejecuta código ante un evento de hardware sin bloquear el flujo principal. |
| **Broker MQTT** | Servidor que enruta mensajes entre publicadores y suscriptores (Mosquitto). |
| **QoS** | Calidad de servicio: nivel de garantía de entrega de un mensaje MQTT. |
| **WLAN** | Red local inalámbrica que sirve el tablero *in situ* del ESP32. |
| **Persistencia SQLite** | Almacenamiento local de la telemetría en el gateway para tolerancia a fallos. |
| **ACK (Acknowledge)** | Confirmación de recepción; aquí, orden de silenciado remoto de la alarma. |
| **Offline-First** | Filosofía de diseño que garantiza operación continua aun sin Internet. |
| **Índice de riesgo (fusión)** | Métrica ponderada 80/20 que combina nivel físico y variables ambientales. |
| **ETP** | Evaporación potencial; estimación de la pérdida hídrica por demanda atmosférica. |
| **Store-and-forward** | Retener datos localmente y reenviarlos cuando se restablece la conexión. |

---

## 7. Licencia y uso académico

> Proyecto académico desarrollado para el **Challenge #3 — Internet de las Cosas**, Facultad de Ingeniería, **Universidad de La Sabana (2026-2)**.

> **📝 TODO — Licencia**
> Definir una licencia (por ejemplo, MIT para el código y CC BY-NC 4.0 para la documentación) y añadir el archivo `LICENSE` al repositorio.

---

## ✅ Checklist de cierre

- [ ] Código del firmware, gateway e IA publicado y enlazado.
- [ ] Esquemático y archivo fuente adjuntos.
- [ ] Cuaderno ACP reproducible.
- [ ] Datasheets enlazados.
- [ ] Bibliografía IEEE completa y numerada.
- [ ] Licencia definida.

---
**Navegación:** [← 10 · Declaración de IA](10-declaracion-ia) · [Inicio](Home) · [12 · Modelo de Negocio →](12-modelo-de-negocio)
