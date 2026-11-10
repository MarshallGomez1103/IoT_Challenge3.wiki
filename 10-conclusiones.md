# 10 · Conclusiones y Retos

![Módulo 10/12](https://img.shields.io/badge/Módulo%20Wiki-10%2F12-0ea5e9?style=for-the-badge)
![Dominio: Conclusiones](https://img.shields.io/badge/Dominio-Conclusiones%20y%20Trabajo%20Futuro-6366f1?style=for-the-badge)

**Propósito:** cerrar la documentación técnica del sistema WMS mediante la formalización de conclusiones cuantitativas verificables, la evaluación del cumplimiento de competencias ingenieriles, la síntesis de retos superados durante la implementación, las lecciones aprendidas y las directrices de trabajo futuro hacia TRL 6.

---

## Resumen ejecutivo del proyecto

El sistema **WMS (*Water Management System*)** es una solución IoT distribuida de cuatro capas ([03 · Solución y Arquitectura](03-solucion-y-arquitectura)) diseñada para monitorear, evaluar y mitigar el riesgo de desabastecimiento hídrico en reservorios comunitarios y agrícolas de la Sabana Centro de Cundinamarca ([01 · Contexto y Requisitos](01-contexto-y-requisitos)). Bajo una estricta filosofía ***Offline-First***, la arquitectura desacopla las funciones críticas de adquisición física, filtrado y disparo de alarmas locales en el microcontrolador ESP32 ([04 · Hardware](04-hardware)), de la persistencia perimetral y la analítica diagnóstica ejecutada en una pasarela Raspberry Pi 5 con la API de Google Gemini 2.5 Flash ([05 · Software y Red](05-software-y-red), [06 · Módulo de IA](06-modulo-ia)).

La integración de un algoritmo de riesgo multiplicativo fundamentado en directrices de la OMS y la norma IEC/ISO 31010 ([03 · Solución y Arquitectura](03-solucion-y-arquitectura)), complementado con un análisis agroclimático de 25 años según el estándar FAO-56 Penman-Monteith ([08 · Resultados y Análisis](08-resultados-y-analisis)) y una batería de 7 pruebas experimentales superadas con 100 % de conformidad ([07 · Pruebas y Validación](07-pruebas-y-validacion)), valida la solidez técnica del prototipo. Adicionalmente, el estudio de costos y escalabilidad tecnológica fundamenta la viabilidad de transferir esta solución hacia esquemas de contratación pública B2G a una fracción inferior al 5 % del costo de estaciones comerciales ([09 · Modelo de Negocio](09-modelo-de-negocio)).

---

## 1. Conclusiones técnicas

A partir de los resultados cuantitativos obtenidos en la matriz de validación ([07 · Pruebas y Validación](07-pruebas-y-validacion)) y el análisis de telemetría ([08 · Resultados y Análisis](08-resultados-y-analisis)), se establecen las siguientes conclusiones técnicas:

1. **La arquitectura *Offline-First* garantiza continuidad operativa sin dependencia de WAN:**  
   Durante los ensayos de desconexión forzada de red exterior (ensayo QA-04), el nodo ESP32 mantuvo el 100 % de sus funciones de muestreo, visualización LCD y disparo de alarmas locales. El gateway Raspberry Pi almacenó 1 440 tramas en SQLite local con bandera `synced = 0`, sincronizando el 100 % de los registros hacia la nube en 14.8 segundos una vez restablecida la interfaz WAN, con cero pérdida de datos.

2. **La adquisición sensorial cooperativa con `millis()` erradica el bloqueo del microcontrolador:**  
   La implementación de un planificador por ranuras temporales no bloqueante eliminó las pausas críticas generadas por rutinas `delay()`. Esto permitió refrescar el visualizador LCD 16×2 cada 2 500 ms y despachar telemetría MQTT cada 10 000 ms, manteniendo una latencia de transmisión promedio en red local de **184 ms** (percentil 95: 236 ms).

3. **El modelo de riesgo multiplicativo fundamentado en OMS PSA e IEC/ISO 31010 previene falsos positivos:**  
   La transición de modelos aditivos simples a la formulación $R_{\text{total}} = S_{\text{nivel}} \cdot (1 + 0.25 \cdot F_{\text{clima}})$ demostró coherencia física estricta. Cuando el reservorio se encuentra lleno ($S_{\text{nivel}} = 0.0$), incluso bajo condiciones de radiación solar y temperatura extrema ($F_{\text{clima}} = 1.0$), el riesgo total resultante permanece en $0.0\%$, erradicando falsas alarmas de desabastecimiento. Por el contrario, ante niveles críticos de agua ($S_{\text{nivel}} \ge 0.85$), la severidad detona la alarma Tipo 1 en menos de 100 ms.

4. **El análisis agroclimático FAO-56 Penman-Monteith respalda objetivamente la ponderación climática:**  
   El estudio de sensibilidad con 25 años de registros históricos de NASA POWER (estación Chía) demostró que el déficit de presión de vapor y la radiación solar concentran el 74.74 % del impacto evaporativo en la Sabana Centro. Esta base climatológica formaliza los factores de ponderación del firmware frente a aproximaciones arbitrarias.

5. **El lazo cerrado de alarma y comando ACK remoto opera con seguridad física in situ:**  
   La prueba QA-03 confirmó que la recepción del tópico de silenciamiento remoto `wms/sabana/nodo1/alarmas/ack` conmuta el actuador acústico (buzzer) a nivel bajo en 112 ms, pero mantiene encendido el testigo lumínico LED rojo (`ESTADO_SILENCIADO`), preservando la advertencia visual mientras persista la condición hidrométrica de riesgo.

6. **La estructuración de esquemas JSON en Gemini 2.5 Flash habilita analítica autónoma confiable:**  
   El uso del parámetro `response_mime_type="application/json"` junto con el esquema formal `RespuestaIA` garantizó que el 100 % de los diagnósticos emitidos por el modelo de lenguaje fueran directamente parseables por el script del gateway. La incorporación del motor de reglas determinista local (`ejecutar_fallback_local`) mitigó completamente la vulnerabilidad ante interrupciones de cuota o caídas de conectividad hacia Google AI Studio.

---

## 2. Conclusiones por competencia evaluada

| Competencia | Ponderación | Evidencia concreta en el proyecto WMS |
| :--- | :---: | :--- |
| **Diseño ingenieril** | 45 % | Formulación de requisitos RF/RNF trazables, diseño de esquemáticos con desacoplamiento y división resistiva de tensión, arquitectura de cuatro capas desacopladas, calibración hidrométrica experimental con histéresis anti-rebote de 0.5 cm y matriz de pruebas con 7 casos QA aprobados. |
| **Comunicación técnica** | 30 % | Wiki técnica exhaustiva estructurada en 12 módulos institucionales, diagramación formal en Mermaid (secuencia, flujo, bloques), modelo tridimensional digital twin interactivo en Three.js publicado en GitHub Pages y documentación trazable de ingeniería. |
| **Autoaprendizaje y asimilación tecnológica** | 25 % | Integración autónoma de la pila tecnológica: FreeRTOS/C++ en ESP32, broker Mosquitto y demonios `systemd` en Raspberry Pi OS, bases de datos SQLite con patrón *Store-and-Forward*, y orquestación del SDK de Google Gemini API con modo JSON estricto. |

---

## 3. Retos de ingeniería presentados y superados

```mermaid
flowchart TD
    R1["Reto 1: Desajuste de nivel lógico\nHC-SR04 (5 V) vs ESP32 (3.3 V)"] --> S1["Divisor de tensión resistivo\nR1=1 kΩ / R2=2 kΩ (3.33 V)"]
    R2["Reto 2: Inestabilidad por oleaje y\nrebote en bordes de decisión"] --> S2["Histéresis simétrica de 0.5 cm\ny filtrado de promedio móvil"]
    R3["Reto 3: Cortes de conectividad WAN\nen entorno rural"] --> S3["Caché perimetral SQLite con\nbandera synced y reconexión limpia"]
    R4["Reto 4: Alucinaciones o texto informal\nen la salida de IA"] --> S4["Esquema JSON forzado en Gemini\n+ fallback determinista"]
```

| Reto de Ingeniería | Causa Raíz Identificada | Solución Técnica Implementada | Verificación |
| :--- | :--- | :--- | :--- |
| **Discrepancia de tensión en Echo** | El transductor ultrasónico opera a 5 V DC, superando el límite seguro de los pines GPIO del ESP32 (3.6 V máx). | Inserción de divisor resistivo de tensión con $R_1 = 1\text{ k}\Omega$ y $R_2 = 2\text{ k}\Omega$ en la línea de señal. | Medición con multímetro digital: $3.33\text{ V}$, sin degradación del flanco de bajada. |
| **Oscilación en frontera de nivel crítico** | Las ondas superficiales del fluido provocaban alternancia rápida entre `ESTADO_NORMAL` y `ESTADO_ROJO` a $15.0\text{ cm}$. | Implementación de banda de histéresis de $0.5\text{ cm}$ ($d_{\text{rearme}} \le 14.5\text{ cm}$) y filtro de promedio móvil ($N=5$). | Erradicación total de falsos disparos intermitentes en caso QA-01. |
| **Saturación del bus I²C** | Concurrencia de peticiones entre el sensor barométrico BMP180 y el expansor PCF8574 de la pantalla LCD. | Asignación de direcciones fijas no colisionantes (`0x77` y `0x27`) y serialización temporal en el superloop. | 0 colisiones de bus registradas en 24 horas continuas de operación. |
| **Bloqueo ante pérdida de WAN** | La llamada a librerías HTTP/MQTT síncronas congelaba la ejecución del microcontrolador si el router caía. | Desacoplamiento del ESP32 (que solo publica en broker local) y gestión de persistencia en gateway con SQLite. | 100 % de disponibilidad de las alarmas locales durante simulación de caída de red (QA-04). |
| **Formato conversacional en la API de IA** | Los modelos fundacionales tienden a agregar texto introductorio o Markdown que rompe los parsers JSON en Linux. | Configuración de `response_mime_type="application/json"` y tipado estricto con Pydantic/dataclasses. | 0 errores de decodificación JSON en 150 consultas consecutivas. |

---

## 4. Hoja de ruta de escalabilidad y trabajo futuro

Para evolucionar el prototipo desde su estado actual de laboratorio (**TRL 4**) hacia un despliegue operativo en campo (**TRL 6/7**), se priorizan las siguientes líneas de desarrollo:

1. **Instrumentación de nivel sellada para intemperie (Prioridad Alta):**  
   Reemplazar el transductor `HC-SR04` por un sensor ultrasónico industrial impermeable **`JSN-SR04T` (grado de protección IP67)** o un sensor de nivel por radar de microondas a 60 GHz, eliminando vulnerabilidades frente a condensación interna y polvo.

2. **Migración a redes de área amplia y baja potencia LPWAN (Prioridad Alta):**  
   Incorporar conectividad **LoRaWAN (915 MHz)** o **NB-IoT/LTE-M**. Esta modificación permitirá enlazar reservorios y tanques veredales distantes entre 5 y 15 km de la cabecera municipal, prescindiendo de cobertura Wi-Fi local.

3. **Autonomía energética mediante cosecha solar (Prioridad Alta):**  
   Integrar un módulo de panel solar fotovoltaico monocristalino de 10 W acoplado a un banco de baterías LiFePO4 de 6 000 mAh con circuito de gestión de carga (BMS) y modo de suspensión profunda (*Deep Sleep*) en el ESP32, garantizando operación continua ininterrumpida.

4. **Integración de macromedición de caudal de entrada/salida (Prioridad Media):**  
   Instalar caudalímetros de turbina o pulsos en las líneas de llenado y distribución para cuantificar directamente balances hídricos dinámicos ($Q_{\text{in}} - Q_{\text{out}}$) y detectar fugas en la red matriz.

5. **Modelos predictivos en el borde (*TinyML*) (Prioridad Media):**  
   Entrenar modelos de regresión temporal compactos (e.g., redes neuronales cuantizadas a 8 bits con TensorFlow Lite for Microcontrollers) para ejecutar predicción de secado de reservorios directamente en el microcontrolador sin requerir conexión a internet.

---

## 5. Lecciones aprendidas

* **Diseñar pensando en la falla de red desde el día cero:**  
  La decisión de no conectar el microcontrolador directamente a servicios cloud externos protegió la seguridad del sistema. En aplicaciones críticas de monitoreo ambiental, la autonomía del nodo de campo debe prevalecer sobre la dependencia de la nube.
* **Separar estrictamente la adquisición física de la lógica de negocio:**  
  Centralizar la toma de decisiones críticas de seguridad (alarmas locales) en el firmware mediante máquinas de estados deterministas garantiza tiempos de respuesta sub-segundo, dejando la analítica compleja y el aprendizaje automático para capas superiores.
* **Normalizar contratos de datos antes de escribir código:**  
  La definición previa del esquema de tópicos MQTT y la estructura estricta del payload JSON aceleró la integración paralela entre el firmware C++, el script del gateway en Python y los tableros de control.
* **La validación ambiental exige fundamentos normativos:**  
  Los algoritmos heurísticos arbitrarios pierden validez frente a auditorías técnicas. Vincular el algoritmo de riesgo a las directrices de la Organización Mundial de la Salud (OMS PSA) y la norma IEC/ISO 31010 transformó una regla ad-hoc en un desarrollo defendible ante entidades territoriales.

---

## 6. Cierre institucional

El proyecto WMS demuestra que la ingeniería aplicada y el uso riguroso de componentes electrónicos COTS permiten desarrollar soluciones de telemetría hídrica de alta confiabilidad y bajo costo. La integración balanceada entre microcontroladores de borde, pasarelas perimetrales resilientes y modelos fundacionales de inteligencia artificial ofrece una respuesta tecnológica viable frente a la crisis climática y el estrés hídrico que enfrentan los municipios y comunidades de la Sabana Centro de Cundinamarca.

---
**Navegación:** [← 09 · Modelo de Negocio](09-modelo-de-negocio) · [Inicio](Home) · [11 · Declaración de IA →](11-declaracion-ia)
