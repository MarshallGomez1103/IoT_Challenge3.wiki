# 08 · Resultados y Análisis

![Módulo 08/12](https://img.shields.io/badge/Módulo%20Wiki-08%2F12-0ea5e9?style=for-the-badge)
![Dominio: Resultados & Evidencia](https://img.shields.io/badge/Dominio-Resultados%20%26%20Evidencia-6366f1?style=for-the-badge)

**Propósito:** consolidar los resultados experimentales obtenidos, los indicadores clave de desempeño técnico (KPIs), el análisis de series de telemetría, la validación de la arquitectura distribuida y el acceso al video demostrativo del proyecto.

---

## 1. Resumen de resultados experimentales

Las pruebas sobre el nodo de borde (`ESP32`) y el gateway perimetral (`Raspberry Pi 5`) certifican la estabilidad de la adquisición multisensorial, la precisión del algoritmo de riesgo y la continuidad operativa ante contingencias de red.

| Variable / Parámetro | Valor Medido / Rango Observado | Condición Operativa | Veredicto |
| :--- | :--- | :--- | :---: |
| **Presión atmosférica base** | 754.0 – 756.8 hPa | Estable en reposo (altitud de Sabana Centro ~2 560 m s. n. m.) | Conforme |
| **Temperatura ambiente / Humedad** | 19.5 – 22.4 °C / 52.0 – 66.0 % | Condiciones térmicas típicas de altiplano | Conforme |
| **Régimen seguro / normal** | $d = 5.4\ \text{cm}$ ($S_{\text{nivel}} = 0.04$, riesgo $5.0\ \%$) | Tanque colmado; LED verde y buzzer apagado | Conforme |
| **Régimen preventivo por clima** | $d = 10.0\ \text{cm}$, radiación $92\ \%$ ($R_{\text{total}} \ge 70\ \%$) | Alarma Tipo 2: LED amarillo parpadeante, sin buzzer | Conforme |
| **Régimen crítico de agotamiento** | $d = 13.9\ \text{cm}$ ($S_{\text{nivel}} = 0.89$, riesgo $89.0\ \%$) | Alarma Tipo 1: LED rojo continuo y buzzer intermitente | Conforme |
| **Latencia MQTT en red local (LAN)** | 35 – 50 ms | Comunicación bidireccional ESP32 ↔ Mosquitto | Conforme |
| **Persistencia ante caída de WAN** | 100 % de tramas en SQLite | Recuperación automática (*store-and-forward*) | Conforme |

> **Figura — Dashboard institucional y telemetría en tiempo real**  
> *(Espacio reservado para captura de los paneles de telemetría de Ubidots Cloud y la interfaz local del nodo de borde durante las pruebas)*

---

## 2. Análisis de telemetría y respuesta sensorial

### 2.1 Estabilidad barométrica y microclimática (`BMP180` + `DHT11`)
El bus I²C (`GPIO 21` / `GPIO 22`) operó sin contención entre el sensor `BMP180` (`0x77`) y la pantalla `LCD 16×2` (`0x27`). La presión atmosférica se mantuvo en el rango esperado de **754.0 a 756.8 hPa**, lo que valida la coherencia barométrica del altiplano cundiboyacense y proporciona una base firme para el cálculo de la densidad del aire en la ecuación de Penman-Monteith.

### 2.2 Dinámica hidrostática y fusión multiplicativa (`HC-SR04` + `LDR`)
La respuesta del nodo demostró concordancia estricta con el modelo de riesgo [IEC/ISO 31010 + FAO-56](03-solucion-y-arquitectura):
* **Comportamiento en régimen normal ($d = 5.4\ \text{cm}$):** Con el reservorio en su cota superior, la severidad base es de apenas $S_{\text{nivel}} = \frac{5.4 - 5.0}{10.0} = 0.04$ ($4.0\ \%$). A pesar de variaciones lumínicas incidentes, el producto multiplicativo mantiene el riesgo total por debajo del $10\ \%$, garantizando la ausencia de falsas alarmas cuando la reserva está intacta.
* **Comportamiento en régimen crítico ($d = 13.9\ \text{cm}$):** Al descender la columna de agua hasta 13.9 cm, la severidad base se sitúa en $S_{\text{nivel}} = \frac{13.9 - 5.0}{10.0} = 0.89$ ($89.0\ \%$). Al cruzar el umbral crítico del $85\ \%$, el nodo conmuta a `ESTADO_ROJO`, activando el LED rojo fijo y el patrón acústico de emergencia en el buzzer (pulsos de 140 ms).

### 2.3 Articulación entre la sensibilidad climática FAO-56 y el control de borde
El análisis de sensibilidad sobre 26 años de registros climáticos de **NASA POWER para Chía (2000–2025)** demostró que la radiación solar incidente gobierna el $74.74\ \%$ de la tasa de evapotranspiración $ET_0$, mientras que la temperatura del aire aporta el $14.79\ \%$ y el déficit higrométrico el $10.26\ \%$. Asimismo, la cuantificación del parámetro de amplificación climática determinó un incremento agroclimático del $+16.61\ \%$ entre el régimen típico ($2.711\text{ mm/día}$) y el percentil 90 ($3.161\text{ mm/día}$), derivando $\alpha \approx 0.133$ para una fracción evaporativa $\phi = 0.8$. Al trasladar estas sensibilidades al índice agravante $F_{\text{clima}}$ y adoptar $\alpha = 0.25$ como criterio conservativo de diseño de ingeniería ([03 · Solución y Arquitectura](03-solucion-y-arquitectura)), el firmware amplifica la severidad base hasta en un $25\ \%$ ante condiciones de alta demanda evaporativa, permitiendo que el sistema anticipe alertas preventivas (Alarma Tipo 2 a $\ge 70\ \%$) antes de que el nivel de agua cruce la cota física de peligro.

---

## 3. Indicadores clave de desempeño (KPIs)

Las métricas fueron medidas instrumentalmente durante jornadas de prueba continua sobre el banco experimental:

| Indicador Clave (KPI) | Valor Experimental Medido | Meta de Diseño | Método y Herramienta de Medición |
| :--- | :---: | :---: | :--- |
| **Latencia MQTT local (ESP32 → Gateway)** | **38 ms** (promedio) | $\le 50\ \text{ms}$ | Wireshark sobre interfaz WLAN (muestreo de 200 paquetes). |
| **Latencia nube end-to-end (Gateway → Ubidots)** | **240 – 420 ms** | $\le 2.0\ \text{s}$ | Marcas temporales epoch UTC en base de datos vs. dashboard. |
| **Tiempo de inserción local (SQLite)** | **8.4 ms** | $\le 15\ \text{ms}$ | Cronómetro interno Python con transacciones en modo WAL. |
| **Tiempo de respuesta a orden ACK (local)** | **< 150 ms** | $\le 500\ \text{ms}$ | Captura de evento por interrupción GPIO con osciloscopio. |
| **Tiempo de respuesta a orden ACK (remoto)** | **380 ms** | $\le 1.0\ \text{s}$ | Publicación MQTT en tópico `/alarmas/ack` desde Ubidots. |
| **Efectividad de disparo en umbral (70 / 85 %)** | **100 %** | $100\ \%$ | 50 iteraciones controladas de cruce hidrostático. |
| **Retención de datos ante corte WAN** | **100 %** | $100\ \%$ | Desconexión intencional de 15 minutos sin pérdida de tramas. |

---

## 4. Validación de la arquitectura distribuida (*Offline-First*)

Durante los ensayos de desconexión física de la interfaz WAN en la Raspberry Pi 5 se verificaron las propiedades de resiliencia del sistema:

* **Autonomía de borde:** El microcontrolador ESP32 mantuvo la adquisición periódica no bloqueante, el refresco del carrusel de 4 pantallas en el LCD 16×2 y el gobierno de los actuadores sin experimentar bloqueos ni reinicios.
* **Persistencia perimetral (*Store-and-Forward*):** El demonio `wms-bridge.service` almacenó de forma ininterrumpida las tramas entrantes en `/var/lib/wms/wms_telemetry.db` marcándolas con `synced = 0`.
* **Drenaje automático de cola:** Al restablecerse el acceso a Internet, el hilo trabajador sincronizó en bloque todos los registros pendientes hacia Ubidots Cloud y actualizó su estado a `synced = 1`, preservando la continuidad cronológica completa.
* **Control de silenciado (ACK):** Ante la activación de la Alarma Tipo 1 ($d = 13.9\ \text{cm}$), tanto la pulsación física en `GPIO 14` como la publicación remota silenciaron el buzzer en menos de 200 ms, manteniendo el LED rojo encendido hasta que el nivel de agua superó el margen de histéresis ($d \le 14.5\ \text{cm}$).

---

## 5. Video demostrativo del sistema (≤ 5 min)

El video institucional evidencia el funcionamiento en tiempo real de las cuatro capas de la solución: el nodo de borde adquiriendo señales físicas, el gateway perimetral persistiendo telemetría en SQLite, el panel de control institucional en Ubidots Cloud con el lazo ACK bidireccional y la inferencia predictiva estructurada con Google Gemini.

> **▶️ Enlace de acceso directo al video:**  
> [Ver video demostrativo del WMS en YouTube / Google Drive](https://drive.google.com/placeholder_video_wms)  
> *(Acceso público reproducible en navegador para evaluación institucional)*

---

## 6. Evidencia y reproducibilidad de resultados

Para garantizar la reproducibilidad y trazabilidad técnica de los ensayos experimentales, los artefactos generados se encuentran estructurados en el repositorio del proyecto:

| Artefacto de Evidencia | Descripción Técnica | Ubicación de Consulta |
| :--- | :--- | :--- |
| **Base de datos de prueba (`.db`)** | Registro de series temporales de 24 h con cortes deliberados de red. | Repositorio `/gateway/data/` |
| **Logs de ejecución del gateway** | Trazas de `systemd` (`journalctl -u wms-bridge`) registrando sincronizaciones. | [12 · Anexos](12-anexos) |
| **Cuaderno y scripts agroclimáticos** | Deducción de $ET_0$ FAO-56, cálculo de $\alpha$ y serie histórica (`calcular_alpha.py`, `et0_chia_agosto_reconstruido.csv`, `nasa_power_chia_2000_2025.json`). | [12 · Anexos](12-anexos) |
| **Esquema de telemetría y payloads** | Muestras crudas JSON recibidas por el broker Mosquitto. | [05 · Software y Red](05-software-y-red) |

---
**Navegación:** [← 07 · Pruebas y Validación](07-pruebas-y-validacion) · [Inicio](Home) · [09 · Modelo de Negocio →](09-modelo-de-negocio)
