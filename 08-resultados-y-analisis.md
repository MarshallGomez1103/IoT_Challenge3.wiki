# 08 · Resultados y Análisis

**Análisis de telemetría experimental, desempeño de la arquitectura distribuida Edge-to-Cloud, indicadores clave (KPIs) y demostración audiovisual del WMS v3.0.**

![Módulo Wiki 08/11](https://img.shields.io/badge/Módulo%20Wiki-08%2F11-0ea5e9?style=for-the-badge)
![Dominio: Resultados & Evidencia](https://img.shields.io/badge/Dominio-Resultados%20%26%20Evidencia-6366f1?style=for-the-badge)

---

## Análisis de Telemetría y Respuesta Sensorial

Las pruebas experimentales sobre el nodo de borde (`ESP32`) y el gateway (`Raspberry Pi 4`) confirman la estabilidad de adquisición multisensorial bajo las condiciones atmosféricas de **Sabana Centro (~2.560 msnm)**:

1. **Estabilidad barométrica e higrométrica (`BMP180` + `DHT11`):** El bus I²C (`0x77` / `0x27`) operó sin colisiones, registrando una presión atmosférica base de **`753.9 – 754.0 hPa`**, temperatura ambiente de **`22.2 °C`** y humedad relativa del **`66%`**, coherentes con la altitud regional.
2. **Respuesta dinámica de nivel y fusión `80/20` (`HC-SR04` + `LDR`):**
   * **Régimen Normal (`Dist = 5.4 cm`):** Con el reservorio cerca de su cota superior y luz relativa controlada, el algoritmo calculó un **Índice de Riesgo del `22%`** ($< 65\%$), manteniendo el **LED Verde** encendido y el buzzer en silencio.
   * **Régimen Crítico (`Dist = 13.9 cm`, eco bruto `788 µs`):** Al descender la columna de agua hacia la cota de agotamiento con luz relativa del **`88%`**, el sistema escaló a un **Índice de Riesgo del `89%`** ($> 85\%$), disparando de forma autónoma la **Alarma Tipo 1** (**LED Rojo** + alerta sonora continua) y actualizando simultáneamente la pantalla `LCD 16x2` y el servidor web local (`192.168.4.1`).
3. **Contraste entre análisis regional (ACP) y control local (`80/20`):** El estudio multivariado sobre 31 días del **Embalse del Neusa (CAR + NASA POWER)** demostró que la primera componente principal (`PC1`) explica el **`45.27%`** de la varianza total, con una participación L1 de **`82.66%`** del bloque climático frente a **`17.34%`** del nivel simulado. Mientras este hallazgo valida la relevancia de integrar variables meteorológicas en el módulo analítico de IA, la regla operativa **`80/20`** en el firmware garantizó que el estado físico inmediato del reservorio gobernara la alarma temprana sin falsos negativos.

![Gráficas de Telemetría Ubidots y Dashboard Local](./ruta/a/tu/grafica_telemetria_ubidots.png)
*(Reemplaza la ruta anterior por la captura de series temporales en Ubidots / Dashboard local)*

---

## Indicadores de Desempeño (KPIs del Sistema)

| Métrica Evaluada | Resultado Medido | Criterio de Aceptación |
| :--- | :---: | :--- |
| **Latencia MQTT (ESP32 $\rightarrow$ Mosquitto RPi 4 en LAN)** | **`< 50 ms`** | Entrega en tiempo real dentro de la red local sin bloqueo del bucle `millis()` |
| **Latencia End-to-End (Gateway RPi 4 $\rightarrow$ Ubidots Cloud)** | **`180 – 450 ms`** | Desacoplada del borde; dependiente del enlace WAN/TLS |
| **Acierto de disparo de alarmas e histéresis (`70%` / `85%` / `65%`)** | **`100%`** | Sin falsos disparos ni oscilaciones (*chattering*) en fronteras de umbral |
| **Tiempo de persistencia transaccional en SQLite (RPi 4)** | **`< 15 ms`** | Escritura local (`INSERT`) ejecutada antes de intentar salida a Internet |
| **Continuidad operativa local ante corte de Internet (WAN)** | **`100%`** | Operación ininterrumpida de LCD, alarmas físicas, servidor `192.168.4.1` y cola `SQLite` |

---

## Validación de la Arquitectura Distribuida (*Offline-First*)

Durante las pruebas de desconexión deliberada de la salida a Internet, se verificaron tres propiedades críticas de resiliencia:

*   **Autonomía del Borde:** El `ESP32` continuó ejecutando la lectura ultrasónica por interrupción (`IRAM_ATTR`), actualizando la pantalla `LCD 16x2` y sirviendo el tablero local (`http://192.168.4.1`) sin degradación de latencia.
*   **Retención y Sincronización (*Store-and-Forward*):** El servicio Python en la `Raspberry Pi 4` almacenó las tramas JSON en la base local `wms_telemetry.db` con bandera `synced = 0` durante el corte y drenó automáticamente los registros pendientes hacia **Ubidots** (`synced = 1`) al restablecerse la conexión WAN.
*   **Cierre de Lazo Bidireccional (`ACK`):** El silenciado de la **Alarma Tipo 1** (`Riesgo = 86%–89%`) respondió tanto al pulsador físico (`GPIO 14`) como a la orden remota enviada vía dashboard/MQTT, desactivando el buzzer mientras el **LED Rojo** permaneció activo como testigo visual de riesgo vigente.

---

## Video Demostrativo (Validación Integral $\le 5\text{ min}$)

> **[▶️ Ver Video Demostrativo de Validación WMS v3.0 (Enlace Externo)](Insertar_URL_del_Video_Aquí)**
> *(Reemplaza la URL anterior con el enlace público en YouTube / Google Drive)*

### Estructura Cronológica de la Demostración

| Segmento | Contenido Demostrado en Video |
| :--- | :--- |
| **`00:00 – 00:50`** | Arquitectura física de 4 capas: nodo de borde (`ESP32` + sensores), divisor de tensión `3.33 V` y gateway `Raspberry Pi 4`. |
| **`00:50 – 02:10`** | Operación en régimen normal (`Dist ≈ 5.4 cm`, `Riesgo = 22%`, `754 hPa`) y visualización simultánea en LCD `16x2` y servidor local `192.168.4.1`. |
| **`02:10 – 03:30`** | Simulación de agotamiento (`Dist ≈ 13.9 cm`, `Riesgo = 89%`), disparo de **Alarma Tipo 1** (LED Rojo + Buzzer) y ejecución de silenciado (`ACK`). |
| **`03:30 – 04:45`** | Prueba de resiliencia *Offline-First* (persistencia en `SQLite` ante corte WAN), sincronización hacia **Ubidots** e inferencia del **Módulo de IA**. |

---

**Navegación:** [← 07 · Pruebas y Validación](07-Pruebas-y-Validacion) | [09 · Conclusiones y Retos →](09-Conclusiones-y-Retos)