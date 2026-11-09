# 07 · Pruebas y Validación

![Módulo 07/11](https://img.shields.io/badge/Módulo%20Wiki-07%2F11-0ea5e9?style=for-the-badge)
![Dominio: QA & Validación](https://img.shields.io/badge/Dominio-QA%20%26%20Validación-6366f1?style=for-the-badge)

**Propósito:** documentar la configuración experimental, el protocolo de pruebas, la matriz de casos (QA-01 a QA-06) y la **autoevaluación** del protocolo, tal como exige el enunciado.

> **📍 Ubicación en la guía:** Enunciado §3 *Configuración experimental* y §4 *Autoevaluación del protocolo de pruebas*.

---

## 1. Objetivo y alcance de la validación

Demostrar que el prototipo cumple los requisitos funcionales y no funcionales en un entorno controlado de laboratorio, y delimitar qué queda fuera del alcance del prototipo.

| Nivel | Qué se valida | Cómo |
| :--- | :--- | :--- |
| **Borde** | Adquisición, fusión, alarmas y servidor local | Estímulos físicos controlados |
| **Gateway** | Persistencia y *Offline-First* | Corte deliberado de WAN |
| **Nube** | Telemetría y ACK remoto | Ubidots + MQTT |
| **IA** | Salida estructurada y coherencia | Ejecuciones con ventana histórica |

---

## 2. Configuración experimental

Se estructuró un banco de pruebas bajo condiciones de **Sabana Centro (~2 560 msnm, presión de referencia ≈ 754 hPa)**:

- **Columna hidrométrica graduada:** reservorio plástico calibrado con nivel superior (`Lleno = 5.0 cm`, riesgo base 0 %) e inferior de agotamiento (`Vacío = 20.0 cm`, riesgo base 100 %), con el cono del `HC-SR04` libre de obstrucciones laterales.
- **Estímulo ambiental controlado:** fuente lumínica directa sobre la LDR (`GPIO 34`) para simular picos de radiación (> 85 %) y variación térmica/higrométrica sobre el `DHT11` (`GPIO 27`).
- **Instrumentación dual de observación:** verificación simultánea entre la interfaz física (`LCD 16×2`, `LED RGB`, `Buzzer`), el tablero local (`http://192.168.4.1`) y los registros en `SQLite` / `Ubidots`.

<!-- ![Banco de pruebas experimental WMS](./ruta/a/tu/foto_banco_pruebas.jpg) -->

> **🖼️ Figura pendiente — Banco de pruebas**
> Subir la fotografía del montaje sobre el reservorio graduado y reemplazar este bloque por:
> `![Banco de pruebas WMS](URL_DEL_ADJUNTO)`

### 2.1 Instrumentos y trazabilidad

| Instrumento | Magnitud | Uso en la prueba |
| :--- | :--- | :--- |
| Regla graduada | Longitud | Referencia de 5 y 20 cm |
| Multímetro | Tensión / continuidad | Verificar 3.33 V en GPIO 19 |
| Fuente regulada | 5 V / 2 A | Alimentación del nodo |
| Cronómetro / logs | Tiempo | Latencia y persistencia |

---

## 3. Matriz de casos de prueba (QA-01 a QA-06)

Cada caso evalúa el cumplimiento de los requisitos definidos en [01 · Contexto y Requisitos](01-contexto-y-requisitos).

| ID | Subsistemas evaluados | Estímulo aplicado | Resultado esperado y métrica | Estado |
| :--- | :--- | :--- | :--- | :---: |
| **QA-01** | `HC-SR04` (ISR) + actuadores (`RF-01`, `RF-03`) | Descenso hasta distancia crítica (`Dist = 13.9 cm` → riesgo fusionado reportado 89 % > 85 %) | Disparo inmediato de **Alarma Tipo 1**: LED rojo, buzzer continuo y notificación en LCD/web | **Verificado** |
| **QA-02** | Fusión 80/20 + ambientales (`RF-02`, `RF-03`) | Nivel intermedio (~66 % de riesgo base) + pico lumínico (`LDR = 88 %`) y térmico (22.2 °C) | El aporte ambiental (20 %) eleva el índice a ≥ 70 %, disparando **Alarma Tipo 2** (LED amarillo + buzzer intermitente) | **Verificado** |
| **QA-03** | Histéresis (`RF-02`, `RF-03`) | Recuperación de columna (`Dist = 5.4 cm` → riesgo reportado 22 % < 65 %) | Desactivación limpia y retorno a `NORMAL` (LED verde) sin *chattering* | **Verificado** |
| **QA-04** | Gateway + SQLite (`RF-06`, `RNF-02`) | Desconexión deliberada de WAN durante telemetría activa | El tablero local sigue operativo; el *daemon* guarda con `synced=0` y sincroniza al reconectar (`synced=1`) | **Verificado** |
| **QA-05** | Control bidireccional ACK (`RF-08`, `RNF-03`) | Orden de ACK por pulsador (`GPIO 14`), `POST /actuator/ack` o `wms/sabana/nodo1/alarmas/ack` | Silenciado inmediato del buzzer, manteniendo el LED rojo hasta salir de zona crítica | **Verificado** |
| **QA-06** | Tolerancia a fallos (`RNF-01`, `RNF-02`) | Desconexión o lectura `NaN` del `DHT11` | Transición a `ESTADO_DEGRADADA` (`"sensor_ok": false`) sin reinicio ni bloqueo del ISR | **Verificado** |

> **⚠️ Nota de verificación — QA-01**
> Con la calibración documentada (`Lleno = 5 cm`, `Vacío = 20 cm`), `Dist = 13.9 cm` implica un nivel de **40.7 %**. Aplicando la fórmula 80/20, el riesgo máximo posible (ambiente = 100 %) es **52.6 %**, no 89 %.
> **Acción requerida:** registrar en la tabla los valores crudos de $R_{\text{nivel}}$ y $R_{\text{ambiente}}$ usados en la prueba, o corregir la distancia/el resultado. Mientras no se reconcilie, esta fila debe marcarse como **“Verificado con observación”**.

> **📝 TODO — Evidencia QA**
> Añadir por cada caso: captura del dashboard, log del gateway y foto/video del actuador. Sin evidencia, el estado debe ser 🟡 y no ✅.

---

## 4. Protocolo de ejecución paso a paso

1. **Preparación:** verificar alimentación, continuidad y direcciones I²C (`0x27`, `0x77`).
2. **Línea base:** tanque a 5 cm; confirmar `NORMAL`, LED verde y buzzer apagado.
3. **Descenso controlado:** bajar el nivel hasta 13.9 cm y registrar el instante de disparo.
4. **ACK local:** pulsar `GPIO 14`; confirmar silencio del buzzer y LED rojo activo.
5. **ACK remoto:** publicar `"1"` en `wms/sabana/nodo1/alarmas/ack` desde Ubidots.
6. **Corte WAN:** desconectar Internet; verificar operación local y `synced=0`.
7. **Reconexión:** restablecer WAN; verificar drenaje de la cola y `synced=1`.
8. **Degradación:** desconectar el `DHT11`; verificar `ESTADO_DEGRADADA` sin reinicio.
9. **IA:** ejecutar `ia_analyst.py` con la ventana de 24 h y validar el JSON.

---

## 5. Criterios de aceptación

| Criterio | Umbral | Estado |
| :--- | :--- | :---: |
| Latencia borde → gateway | < 2 s (medido < 50 ms en LAN) | ✅ |
| Disparo de alarma en umbral | 100 % de los casos | ✅ |
| Silenciado ACK (local y remoto) | Inmediato, sin reinicio | ✅ |
| Persistencia ante corte WAN | 100 % de las tramas | ✅ |
| Recuperación tras reconexión | Cola drenada sin pérdida | ✅ |
| Salida de IA válida | JSON con las 4 claves | 🟡 |

---

## 6. Autoevaluación del protocolo de pruebas

> **📍 Requisito del enunciado:** §4 *Autoevaluación del protocolo de pruebas*.

| Dimensión | Evaluación | Evidencia / mejora |
| :--- | :--- | :--- |
| **Cobertura de requisitos** | 6 casos cubren 8 de 9 RF y 3 de 7 RNF | Añadir caso para RF-09 (IA) y para RNF-04/05/06 |
| **Repetibilidad** | Protocolo documentado paso a paso | Falta registrar fecha y operador |
| **Trazabilidad** | Cada caso cita RF/RNF | Adjuntar logs y capturas |
| **Validez de datos** | Mediciones con instrumentos de laboratorio | QA-01 requiere reconciliación numérica |
| **Cobertura de fallos** | WAN, sensor climático y ACK | Añadir fallo de sensor ultrasónico |
| **Sesgo / limitaciones** | Un solo nodo y un solo tanque | Repetir con 3 nodos |
| **Ética y seguridad** | Sin datos personales | Documentar manejo de credenciales |

**Conclusión de la autoevaluación:** el protocolo es adecuado para demostrar el prototipo en laboratorio, pero **no es suficiente** para afirmar validez en campo. Las fronteras se detallan a continuación.

---

## 7. Fronteras de validación (laboratorio vs. campo)

Las pruebas certifican la estabilidad del firmware no bloqueante, la precisión del divisor (3.33 V en GPIO 19) y la integridad transaccional de SQLite en entorno controlado. Para el despliegue en reservorios abiertos o bocatomas veredales (fase B2G) se delimitan estas variables:

1. **Turbulencia superficial y oleaje:** exige promediado móvil (mediana de N muestras) o migración al `JSN-SR04T`.
2. **Condensación y protección:** migración a gabinete **IP65/IP67** con prensaestopas sellados.
3. **Autonomía energética:** el laboratorio usa red (5 V/2 A y 5.1 V/3 A); el campo requiere panel 5 W + 18650.
4. **Escalabilidad:** un nodo no valida el comportamiento multi-nodo ni la contención del broker.

---

## ✅ Checklist de cierre

- [ ] Foto del banco de pruebas subida.
- [ ] QA-01 reconciliado o marcado “con observación”.
- [ ] Cada caso tiene log/captura adjunta.
- [ ] Añadido un caso para el módulo de IA (RF-09).
- [ ] La autoevaluación refleja limitaciones reales.

---
**Navegación:** [← 06 · Módulo de IA](06-modulo-ia) · [Inicio](Home) · [08 · Resultados y Análisis →](08-resultados-y-analisis)
