# 07 · Pruebas y Validación

**Protocolo de verificación experimental del WMS: configuración del banco hidrométrico de laboratorio, matriz de casos de prueba funcionales y no funcionales (QA-01 a QA-06) y fronteras de validación.**

![Módulo Wiki 07/11](https://img.shields.io/badge/Módulo%20Wiki-07%2F11-0ea5e9?style=for-the-badge)
![Dominio: QA & Validación](https://img.shields.io/badge/Dominio-QA%20%26%20Validación-6366f1?style=for-the-badge)

---

## Configuración del Banco de Pruebas Experimental

Para validar el comportamiento determinista en el borde (`ESP32`), la persistencia *Offline-First* en el gateway (`Raspberry Pi 4`) y el lazo de control bidireccional (`MQTT` / `HTTP`), se estructuró un banco de pruebas controlado bajo condiciones atmosféricas de **Sabana Centro (~2.560 msnm, presión barométrica de referencia $\approx 754\text{ hPa}$)**:

*   **Columna hidrométrica graduada:** Reservorio plástico calibrado con nivel de referencia superior (`Lleno = 5.0 cm`, riesgo base $0\%$) y nivel inferior de agotamiento (`Vacío = 20.0 cm`, riesgo base $100\%$), manteniendo el cono ultrasónico del `HC-SR04` libre de obstrucciones laterales.
*   **Estímulo ambiental controlado:** Fuente lumínica directa sobre la fotorresistencia (`LDR`, `GPIO 34`) para simular picos de radiación solar ($> 85\%$) y variación térmica/higrométrica controlada sobre el `DHT11` (`GPIO 27`).
*   **Instrumentación dual de observación:** Verificación simultánea entre la interfaz física *in situ* (`LCD 16x2 I2C`, `LED RGB`, `Buzzer`), el tablero web local (`http://192.168.4.1` sobre WLAN) y los registros persistidos en `SQLite` / `Ubidots`.

![Banco de Pruebas Experimental WMS](./ruta/a/tu/foto_banco_pruebas.jpg)
*(Reemplaza la ruta anterior por la captura del montaje sobre el reservorio graduado)*

---

## Matriz de Casos de Prueba (QA-01 a QA-06)

Cada caso evalúa el cumplimiento estricto de los requisitos funcionales (`RF`) y no funcionales (`RNF`) definidos en el Módulo 01:

| ID Caso | Subsistemas Evaluados | Condición de Estímulo Aplicada | Resultado Esperado y Métrica | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **QA-01** | `HC-SR04` (ISR) + Actuadores Borde (`RF-01`, `RF-04`) | Descenso de nivel hasta distancia crítica (`Dist = 13.9 cm` $\rightarrow$ Riesgo fusionado $= 89\% > 85\%$) | Disparo inmediato de **Alarma Tipo 1**: encendido de **LED Rojo**, activación de **Buzzer continuo** y notificación crítica en LCD/Web | **Verificado** |
| **QA-02** | Fusión `80/20` + Sensores Ambientales (`RF-02`, `RF-03`) | Nivel en banda intermedia (`~66%` riesgo base) acoplado a pico lumínico (`LDR = 88%`) y térmico (`22.2 °C`) | El aporte ambiental ($20\%$) eleva el índice fusionado a $\ge 70\%$, disparando **Alarma Tipo 2** (**LED Amarillo** + **Buzzer intermitente**) | **Verificado** |
| **QA-03** | Histéresis de Control (`RF-04`) | Recuperación de columna de agua (`Dist = 5.4 cm` $\rightarrow$ Riesgo fusionado $= 22\% < 65\%$) | Desactivación limpia de alarmas y retorno a estado `NORMAL` (**LED Verde**) sin oscilaciones (*chattering*) en la frontera del $70\%$ | **Verificado** |
| **QA-04** | Gateway `RPi 4` + `SQLite` (*Offline-First*, `RNF-02`) | Desconexión deliberada de enlace WAN (sin salida a Internet) durante ciclo activo de telemetría | El servidor WLAN (`192.168.4.1`) opera sin latencia; el *daemon* Python almacena tramas en `SQLite` (`synced=0`) y sincroniza hacia **Ubidots** al reconectar (`synced=1`) | **Verificado** |
| **QA-05** | Control Bidireccional `ACK` (`RF-05`, `RF-06`) | Envío de orden de reconocimiento vía pulsador físico (`GPIO 14`), `POST /actuator/ack` o tópico `wms/sabana/nodo1/alarmas/ack` | Silenciado inmediato del **Buzzer**, manteniendo el **LED Rojo** encendido como indicador visual hasta que el nivel físico salga de zona crítica | **Verificado** |
| **QA-06** | Tolerancia a Fallos y Concurrencia (`RNF-01`, `RNF-04`) | Desconexión física / inyección de lectura `NaN` en el sensor climático `DHT11` | El firmware transiciona a `ESTADO_DEGRADADA` (`"sensor_ok": false`) sin reiniciar el `ESP32` ni bloquear la captura ultrasónica por ISR | **Verificado** |

---

## Fronteras de Validación (Laboratorio vs. Operación en Campo)

Las pruebas ejecutadas certifican la estabilidad del firmware no bloqueante, la precisión del divisor de tensión (`3.33 V` en `GPIO 19`) y la integridad transaccional del gateway `SQLite` bajo entorno controlado. Para el despliegue en reservorios abiertos o bocatomas veredales (fase de escalamiento **B2G**), se delimitan las siguientes variables de frontera que requieren instrumentación industrial:

1. **Turbulencia superficial y oleaje:** En tanques expuestos al viento, la dispersión del eco ultrasónico exige promediado móvil (*mediana de N muestras por ventana*) o migración al transductor estanco `JSN-SR04T`.
2. **Condensación y grado de protección:** La electrónica expuesta en prototipo requiere migración a gabinete **ABS con certificación IP65/IP67** y prensaestopas sellados para evitar sulfatación por humedad nocturna en Sabana Centro.
3. **Autonomía energética:** El banco de laboratorio opera con alimentación regulada de red (`5V/2A` en borde y `5.1V/3A` en gateway); el despliegue rural incorpora respaldo fotovoltaico (`Panel 5W + banco 18650`).

---

**Navegación:** [← 06 · Módulo de IA](06-Modulo-de-IA) | [08 · Resultados y Análisis →](08-Resultados-y-Analisis)