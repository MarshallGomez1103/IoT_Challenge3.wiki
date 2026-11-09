# 08 · Resultados y Análisis

![Módulo 08/11](https://img.shields.io/badge/Módulo%20Wiki-08%2F11-0ea5e9?style=for-the-badge)
![Dominio: Resultados & Evidencia](https://img.shields.io/badge/Dominio-Resultados%20%26%20Evidencia-6366f1?style=for-the-badge)

**Propósito:** presentar los resultados experimentales, los indicadores de desempeño (KPIs), el análisis crítico de la arquitectura distribuida y el video demostrativo exigido por el enunciado.

> **📍 Ubicación en la guía:** Enunciado §3 *Resultados y análisis* y §7 *Video demostrativo ≤ 5 min*.

---

## 1. Resumen de resultados

Las pruebas sobre el nodo de borde (`ESP32`) y el gateway (`Raspberry Pi 5`) confirman la estabilidad de la adquisición multisensorial, la respuesta autónoma de las alarmas y la continuidad operativa ante cortes de Internet.

| Resultado | Valor observado | Página de detalle |
| :--- | :--- | :--- |
| Presión atmosférica base | 753.9–754.0 hPa | [07](07-pruebas-y-validacion) |
| Temperatura / humedad | 22.2 °C / 66 % | [07](07-pruebas-y-validacion) |
| Régimen normal | `Dist = 5.4 cm` · riesgo 22 % | [07](07-pruebas-y-validacion) |
| Régimen crítico | `Dist = 13.9 cm` · riesgo reportado 89 % | [07](07-pruebas-y-validacion) |
| Latencia MQTT en LAN | < 50 ms | Esta página |
| Continuidad ante corte WAN | 100 % | Esta página |

---

## 2. Análisis de telemetría y respuesta sensorial

1. **Estabilidad barométrica e higrométrica (`BMP180` + `DHT11`):** el bus I²C (`0x77` / `0x27`) operó sin colisiones, con presión base de **753.9–754.0 hPa**, temperatura de **22.2 °C** y humedad del **66 %**, coherentes con la altitud regional.

2. **Respuesta dinámica de nivel y fusión 80/20 (`HC-SR04` + `LDR`):**
   - **Régimen normal (`Dist = 5.4 cm`):** con el reservorio cerca de su cota superior y luz controlada, el algoritmo calculó un **índice de riesgo del 22 %** (< 65 %), manteniendo el **LED verde** y el buzzer en silencio.
   - **Régimen crítico (`Dist = 13.9 cm`, eco bruto 788 µs):** al descender la columna con luz relativa del **88 %**, el sistema escaló a un **índice reportado del 89 %** (> 85 %), disparando la **Alarma Tipo 1** (LED rojo + alerta sonora continua) y actualizando LCD y servidor local (`192.168.4.1`).

3. **Contraste entre análisis regional (ACP) y control local (80/20):** el estudio multivariado sobre 31 días del **Embalse del Neusa (CAR + NASA POWER)** mostró que `PC1` explica el **45.27 %** de la varianza, con participación L1 de **82.66 %** del bloque climático frente a **17.34 %** del nivel simulado. Mientras el ACP valida la relevancia de las variables meteorológicas para la IA, la regla **80/20** garantiza que el estado físico inmediato gobierne la alarma temprana.

<!-- ![Gráficas de telemetría Ubidots y dashboard local](./ruta/a/tu/grafica_telemetria_ubidots.png) -->

> **🖼️ Figura pendiente — Series temporales**
> Subir la captura de Ubidots y del dashboard local, y reemplazar este bloque por:
> `![Telemetría Ubidots y dashboard local](URL_DEL_ADJUNTO)`

> **⚠️ Consistencia numérica:** el valor de 89 % en el régimen crítico debe reconciliarse con la fórmula 80/20 (ver nota en [07 · QA-01](07-pruebas-y-validacion)). Si el dato proviene de otra escala, documentarlo aquí.

---

## 3. Indicadores de desempeño (KPIs)

| Métrica | Resultado medido | Criterio de aceptación |
| :--- | :---: | :--- |
| **Latencia MQTT (ESP32 → Mosquitto en LAN)** | **< 50 ms** | Entrega en tiempo real sin bloquear `millis()` |
| **Latencia end-to-end (gateway → Ubidots)** | **180–450 ms** | Desacoplada del borde; depende de WAN/TLS |
| **Acierto de disparo e histéresis (70 / 85 / 65 %)** | **100 %** | Sin falsos disparos ni *chattering* |
| **Persistencia transaccional en SQLite** | **< 15 ms** | `INSERT` antes de intentar salir a Internet |
| **Continuidad local ante corte de WAN** | **100 %** | LCD, alarmas, servidor y cola SQLite activos |

> **📝 TODO — KPIs**
> Añadir el método de medición (herramienta, número de muestras y fecha). Si un valor es estimado, marcarlo como tal.

---

## 4. Validación de la arquitectura distribuida (*Offline-First*)

Durante la desconexión deliberada de Internet se verificaron tres propiedades:

- **Autonomía del borde:** el ESP32 siguió ejecutando la lectura ultrasónica por ISR, actualizando el LCD y sirviendo el tablero local sin degradación.
- **Retención y sincronización (*store-and-forward*):** el servicio Python guardó las tramas en `wms_telemetry.db` con `synced = 0` y drenó los pendientes a **Ubidots** (`synced = 1`) al reconectar.
- **Cierre de lazo bidireccional (ACK):** el silenciado de la **Alarma Tipo 1** (riesgo 86–89 %) respondió al pulsador (`GPIO 14`) y a la orden remota, desactivando el buzzer mientras el **LED rojo** permaneció activo.

---

## 5. Análisis crítico y discusión

| Hallazgo | Interpretación | Implicación |
| :--- | :--- | :--- |
| La alarma local no depende de la nube | El diseño *edge-first* cumple RNF-02 | Apto para zonas sin conectividad estable |
| La fusión 80/20 prioriza el nivel | Coherente con extracciones bruscas | Requiere calibración por tanque |
| El ACP regional difiere de la regla local | Escalas y objetivos distintos | Ambas deben explicarse, no promediarse |
| Un solo nodo y un solo tanque | Validez interna, no externa | Repetir con múltiples nodos |
| Dependencia de la API de IA | Riesgo de indisponibilidad | *Fallback* determinista ya previsto |

**Limitaciones del análisis:** las métricas de latencia y persistencia provienen de un banco de laboratorio; no incluyen congestión Wi-Fi real, interferencia, ni variación térmica extrema.

---

## 6. Video demostrativo (≤ 5 min)

> **▶️ Enlace del video demostrativo:** `INSERTAR_URL_DEL_VIDEO`
> *(Reemplazar por el enlace público de YouTube o Google Drive con reproducción directa)*

### 6.1 Estructura cronológica

| Segmento | Contenido demostrado |
| :--- | :--- |
| **00:00 – 00:50** | Arquitectura física de cuatro capas: nodo (`ESP32` + sensores), divisor 3.33 V y gateway (`Raspberry Pi 5`). |
| **00:50 – 02:10** | Operación normal (`Dist ≈ 5.4 cm`, riesgo 22 %, 754 hPa) y visualización simultánea en LCD y servidor local. |
| **02:10 – 03:30** | Simulación de agotamiento (`Dist ≈ 13.9 cm`), disparo de **Alarma Tipo 1** y ejecución del **ACK**. |
| **03:30 – 04:45** | Resiliencia *Offline-First*, sincronización con **Ubidots** e inferencia del **Módulo de IA**. |

### 6.2 Requisitos de producción

- [ ] Duración total ≤ 5 minutos.
- [ ] **Todos los integrantes aparecen con cámara encendida** y participan.
- [ ] Se muestra el prototipo funcionando, no solo diapositivas.
- [ ] Audio claro y texto legible en pantalla.
- [ ] Enlace reproducible dentro de MS Teams **sin descargar**.

> **📝 TODO — Video**
> Grabar, subir y pegar el enlace. Verificar la reproducción en una ventana de incógnito antes de la entrega.

---

## 7. Evidencia y reproducibilidad

| Evidencia | Formato | Ubicación |
| :--- | :--- | :--- |
| Logs del gateway | `.log` / captura | *pendiente* |
| Export de SQLite | `.csv` / `.db` | *pendiente* |
| Capturas de Ubidots | `.png` | *pendiente* |
| Cuaderno ACP | `.ipynb` | [11 · Anexos](11-anexos) |
| Video | Enlace | Sección 6 |

> **📝 TODO — Datos**
> Publicar una muestra anonimizada de la telemetría (por ejemplo, 24 h) para que los resultados sean reproducibles.

---

## ✅ Checklist de cierre

- [ ] Capturas de telemetría subidas.
- [ ] KPIs con método y fecha de medición.
- [ ] Discusión crítica con limitaciones explícitas.
- [ ] Video ≤ 5 min con todo el equipo.
- [ ] Enlace del video probado en incógnito.

---
**Navegación:** [← 07 · Pruebas y Validación](07-pruebas-y-validacion) · [Inicio](Home) · [09 · Conclusiones y Retos →](09-conclusiones)
