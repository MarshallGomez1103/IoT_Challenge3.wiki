# 03 · Solución y Arquitectura

**Una topología distribuida que piensa en el borde y decide en la nube.** El sistema reparte la carga entre cuatro capas cooperativas, desde la adquisición sensorial hasta el soporte a la decisión por IA, garantizando operación continua incluso sin conectividad externa.

---

## Arquitectura General del Sistema (Topología de 4 Capas)

*A continuación, se detalla el diagrama de componentes y el flujo bidireccional de telemetría y control:*
![Diagrama de Arquitectura WMS](https://github.com/user-attachments/assets/fb5f4272-89c4-4230-a571-d0b2ac6069cc)


1. **Percepción y Borde (ESP32):**
   Adquisición sensorial (`HC-SR04`, `DHT11`, `BMP180`, `LDR`), interfaz local (LCD, buzzer, LED), lógica de fusión y servidor web sobre **WLAN local**.
2. **Gateway Local (Raspberry Pi):**
   Recepción de datos vía **MQTT** con broker **Mosquitto** y persistencia relacional en base de datos local **SQLite** (estrategia *Offline-First*).
3. **Telemetría Global (Nube):**
   Transmisión MQTT a **Ubidots**, dashboards remotos y control bidireccional mediante el tópico `wms/cmd/actuator/ack` para silenciado remoto de alarmas.
4. **Inteligencia Artificial:**
   Análisis de tendencias, pronóstico hídrico y soporte a la decisión orquestando la API de **Google Gemini** desde el Gateway.

**Flujo de comunicación:** El nodo ESP32 publica un payload JSON liviano por MQTT hacia la Raspberry Pi sobre la red local; el gateway persiste en SQLite y reenruta por MQTT a Ubidots; la capa de IA consume los históricos para generar tendencias y recomendaciones. El tablero local se sirve por HTTP sobre WLAN, independiente de la nube.

---

## División de Carga Computacional y Edge Computing

El ESP32 opera bajo un principio estricto de **no bloqueo**, delegando la carga pesada al Gateway:

*   **Captura ultrasónica por ISR:** El pulso ECHO del `HC-SR04` se mide con una interrupción por flanco `CHANGE` en memoria `IRAM_ATTR` marcando el tiempo con `micros()`, sin congelar la CPU.
*   **Cálculo de fusión:** Con las lecturas de los sensores (adquiridas por planificador `millis()`), el nodo computa el índice de riesgo fusionado fuera de la interrupción.
*   **Atención del dashboard WLAN local:** `server.handleClient()` atiende a los clientes HTTP de la red local en paralelo.
*   **Publicación MQTT:** Un payload JSON se envía por `mqttClient.loop()` a la Raspberry Pi.

> **Nota técnica:** El almacenamiento a largo plazo (SQLite) y el ruteo TLS hacia Internet (Ubidots / Gemini API) ocurren **exclusivamente en la Raspberry Pi**, liberando al microcontrolador ESP32 de tareas bloqueantes de I/O y red.

---

## Lógica de Fusión de Sensores: Índice de Riesgo (80/20) vs Estudio ACP

El sistema evalúa el riesgo combinando el nivel físico del tanque con la severidad ambiental. Para validar esta relación, se ejecutó un **Análisis de Componentes Principales (ACP)** sobre 31 días (Agosto 2024) cruzando el volumen del **Embalse del Neusa (CAR)** con variables climáticas de **NASA POWER** (Ver [Cuaderno ACP en Anexos](11-Anexos-y-Referencias)).

*   **Estudio Descriptivo (ACP Regional):** La componente principal `PC1` explica el **$45.27\%$** de la variación total. Su descomposición L1 arroja una participación absoluta de **$17.34\%$ distancia simulada vs. $82.66\%$ bloque ambiente ($A$)**. 
    $A = +0.111 z_{\text{rad}} - 0.301 z_{\text{temp}} - 0.293 z_{\text{hum}} + 0.294 z_{\text{pres}}$

*   **Regla Operativa del Firmware (ESP32):** Aunque estadísticamente la varianza climática domina a escala regional mensual, una **alarma local temprana** de tanque no puede depender exclusivamente del clima. Por ello, la regla operativa del ESP32 invierte los pesos para priorizar el estado físico inmediato, operando bajo el modelo **$80\%$ Nivel / $20\%$ Ambiente** (normalizado $[0, 1]$), con un **umbral de disparo del $70\%$** e histéresis del $65\%$.

---

## Clasificación de Alarmas y Control Bidireccional

Las alarmas operan de forma autónoma en el borde, garantizando la alerta física sin dependencia de WAN:

| Tipo de Alerta | Condición Lógica | Actuadores Físicos (*In-Situ*) | Severidad |
| :--- | :--- | :--- | :--- |
| **Alarma Tipo 2** | Riesgo $\ge 70\%$ | LED Amarillo · Buzzer Intermitente | Preventiva |
| **Alarma Tipo 1** | Riesgo $> 85\%$ | LED Rojo · Buzzer Continuo | Crítica (desabastecimiento inminente) |

**Control Remoto con ACK:** El sistema cierra el lazo de control permitiendo el silenciado de la alarma de dos formas:
1. **In situ:** Desde el Dashboard Web WLAN local (endpoint `/actuator/ack`).
2. **Remotamente:** Vía MQTT desde el tablero de Ubidots enviando un comando al tópico `wms/cmd/actuator/ack`.

---

## Modelo de Negocio (B2G) y Escalabilidad Industrial

WMS está concebido bajo un modelo **Business-to-Government (B2G)**, dirigido a alcaldías de Sabana Centro, la CAR y acueductos veredales que requieran vigilancia hídrica de muy bajo costo y fácil despliegue, justificando el uso de componentes COTS (ESP32, HC-SR04).

Para migrar del prototipo actual (Challenge #3) a un producto comercial robusto y desplegable en campo, se plantea la siguiente ruta de escalabilidad tecnológica:

| Subsistema | Prototipo Actual (Universitario) | Versión Industrial Escalada |
| :--- | :--- | :--- |
| **Microcontrolador** | NodeMCU ESP32 | ESP32 Industrial / STM32 |
| **Conectividad WAN** | WLAN / WiFi (Gateway RPi) | LoRaWAN o Celular (NB-IoT) |
| **Sensor de Nivel** | HC-SR04 (Ultrasonido estándar) | JSN-SR04T (Estanco IP67) / Radar microondas |
| **Energía** | Adaptador de pared 5V DC | Panel Solar 5W + Baterías Litio (18650) |
| **Envolvente (Chasis)**| Carcasa Genérica / Impresión 3D | Gabinete ABS ignífugo con certificación IP67 |

---
**Navegación:** [← 02 · Equipo y Roles](02-Equipo-y-Roles) | [04 · Hardware y Sensores →](04-Hardware-y-Sensores)