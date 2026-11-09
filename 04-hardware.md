# 04 · Hardware y Sensores

**Diseño e implementación de hardware del WMS: arquitectura de borde (ESP32) y gateway local (Raspberry Pi), BOM, ruteo de pines, protección eléctrica y calibración.**

---

## Arquitectura Física y Modelado 3D (Gemelo Digital)

El diseño del hardware de borde consolida los cuatro sensores base y actuadores en un único microcontrolador ESP32, garantizando la compatibilidad eléctrica (3.3V) y el consumo energético bajo carga de Wi-Fi. Debido a las limitaciones de visualización nativa de GitHub Wiki, el diseño estructural y de encapsulado se ha alojado en un visor interactivo externo:

> **[🌍 Abrir Visualización 3D del Encapsulado WMS (Visor Externo)](Insertar_URL_del_)**

![Esquemático del Nodo WMS en Tinkercad](./ruta/a/tu/imagen_esquematico_tinkercad.png)
*(Reemplaza la ruta por el enlace al esquemático de Tinkercad)*

![Fotografía del Montaje Real](./ruta/a/tu/imagen_montaje_real.jpg)
*(Reemplaza la ruta por el enlace a la foto del montaje físico)*

---

## Lista de Materiales (BOM) y Sensores

| Componente | Variable Medida | Descripción Técnica | Rango Operativo / Nivel Lógico |
| :--- | :--- | :--- | :--- |
| **ESP32 NodeMCU** | — | Microcontrolador de borde (Edge Node) con Wi-Fi | 3.3V lógico · Dual-Core |
| **Raspberry Pi 4** | — | Gateway IoT local (Broker MQTT + Base SQLite) | 5.1V / 3A (Fuente dedicada) |
| **HC-SR04** | Nivel de agua | Sensor ultrasónico (pulsos 40 kHz) | 2 cm – 400 cm · Lógica 5V |
| **DHT11** | Clima local | Sensor de temperatura y humedad relativa | 0–50 °C · 20–90 %HR · 3.3V |
| **BMP180** | Presión Atmosférica | Sensor barométrico por bus I²C (Dir: `0x77`) | 300–1100 hPa · 3.3V |
| **LDR** | Radiación Solar (Proxy) | Fotorresistencia analógica de intensidad lumínica | Lectura ADC (0–4095) · 3.3V |
| **LCD 16x2 + I²C** | Interfaz Local | Pantalla alfanumérica vía expansor I²C (`0x27`) | 5V lógico (Tolerante en bus I²C) |
| **Pulsador**| Control físico | Botón para silenciado de alarmas (ACK) | Resistencia Pull-up interna (3.3V) |
| **Buzzer + LED RGB** | Alarmas *in situ* | Actuadores sonoro (PWM) y lumínico | Lógica 3.3V |

---

## Ruteo de Pines GPIO (Pinout ESP32)

| Pin ESP32 | Función / Señal | Componente Destino | Nivel de Tensión | Detalle Físico |
| :--- | :--- | :--- | :--- | :--- |
| **GPIO 21 / 22** | SDA / SCL (I²C) | BMP180 + LCD 16x2 | 3.3V / 5V | Bus I²C compartido (pull-ups funcionales) |
| **GPIO 18** | Salida Digital (TRIG) | HC-SR04 | 3.3V $\rightarrow$ 5V | Trigger de disparo |
| **GPIO 19** | Interrupción (ECHO) | HC-SR04 | 5V $\rightarrow$ 3.3V | **Protegido por divisor de tensión** |
| **GPIO 27** | Entrada Digital (DATA) | DHT11 | 3.3V | Requiere pull-up de $10\text{ k}\Omega$ |
| **GPIO 34** | Entrada Analógica (ADC) | LDR | 3.3V | Pin ADC1 (No interfiere con Wi-Fi) |
| **GPIO 14** | Interrupción / Digital In | Pulsador (Botón ACK) | 3.3V | Configurado con `INPUT_PULLUP` |
| **GPIO 25/26/32**| Salida Digital (PWM) | LED RGB | 3.3V | Resistencias limitadoras de $220\Omega$ |
| **GPIO 33** | Salida Digital | Buzzer Activo | 3.3V | Activación directa |

---

## Protección Eléctrica y Diseño de Buses

### 1. Divisor de Tensión (Protección del Pin ECHO)
El pin `ECHO` del HC-SR04 entrega un nivel lógico de **5V**, pero los pines del ESP32 toleran un máximo operativo de **3.3V**. Conectarlo directamente degradaría el GPIO 19.
Para adaptar el nivel, se implementó un divisor de tensión utilizando resistencias comerciales ($R_1 = 1\text{ k}\Omega$, $R_2 = 2\text{ k}\Omega$):

$$V_{\text{out}} = V_{\text{in}} \cdot \left( \frac{R_2}{R_1 + R_2} \right)$$
$$V_{\text{out}} = 5\text{V} \cdot \left( \frac{2\text{k}\Omega}{3\text{k}\Omega} \right) = 3.33\text{ V}$$

Este nivel de **3.33 V** activa de forma robusta y segura el estado lógico `HIGH` del GPIO 19, garantizando la protección física del microcontrolador sin falsos positivos.

### 2. Compartición del Bus I²C
Para optimizar el uso de pines, el barómetro **BMP180 (`0x77`)** y el **LCD 16x2 (`0x27`)** comparten los pines GPIO 21 y 22. Al operar a distintas direcciones de memoria, no hay colisión de datos, aprovechando las resistencias de pull-up integradas en los módulos.

---

## Calibración Matemática e Interrupciones (ISR)

### Calibración Experimental del Nivel
Para traducir la distancia ultrasónica bruta en un volumen o capacidad relativa, se establecieron niveles de referencia estáticos calibrados en campo:
*   **Lleno (100%):** $5\text{ cm}$ (Distancia mínima segura para el cono ultrasónico).
*   **Vacío (0%):** $20\text{ cm}$ (Distancia de fondo de tanque).

El porcentaje de capacidad se calcula dinámicamente mediante la interpolación lineal:
$$ \text{Nivel (\%)} = \left( \frac{\text{Vacío} - \text{Distancia\_Actual}}{\text{Vacío} - \text{Lleno}} \right) \cdot 100 $$

### Lectura Ultrasónica No Bloqueante (ISR en Memoria RAM)
La instrucción Arduino estándar `pulseIn()` bloquea el núcleo del procesador esperando el retorno del pulso. En un nodo que gestiona red y servidor web simultáneamente, esto causa desconexiones y latencia. WMS implementa concurrencia por hardware:
1. **Interrupción por flanco CHANGE:** La ISR se dispara solo cuando el pin `ECHO` cambia de estado (subida o bajada).
2. **Atributo `IRAM_ATTR`:** La rutina se carga en la memoria RAM interna del ESP32, previniendo el letal *Guru Meditation Error (Cache disabled)* que ocurre si se intenta leer de Flash mientras el radio Wi-Fi está operando.
3. **Marca de tiempo con `micros()`:** La ISR solo almacena las marcas de tiempo en variables `volatile`. La matemática y conversión de distancia ocurre en el ciclo principal.

---

## Alimentación y Perfil de Consumo Eléctrico

El **Nodo ESP32** se alimenta con un cargador estándar de pared de **5V / 2A**. La **Raspberry Pi (Gateway)** se alimenta de forma independiente con una fuente de **5.1V / 3A**, dimensionada para sostener el broker MQTT y las consultas I/O de SQLite de forma estable.

**Perfil de Consumo Experimental del Borde (ESP32):**
| Estado Operativo | Consumo Medido ($\approx$) | Impacto de Red / Periféricos |
| :--- | :--- | :--- |
| Inactivo / Reposo | $85\text{ mA}$ | Wi-Fi en escucha pasiva (STA) |
| Transmisión de Red | $120\text{ mA}$ | Ráfaga de envío MQTT o servicio HTTP |
| Alarma Crítica | $165\text{ mA}$ | Transmisión Wi-Fi activa + Buzzer PWM + LED RGB encendido |

---
**Navegación:** [← 03 · Solución y Arquitectura](03-Solucion-y-Arquitectura) | [05 · Software y Red →](05-Software-y-Red)
