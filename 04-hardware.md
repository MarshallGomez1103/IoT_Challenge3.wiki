# 04 · Hardware y Esquemáticos

![Módulo 04/11](https://img.shields.io/badge/Módulo%20Wiki-04%2F11-0ea5e9?style=for-the-badge)
![Dominio: Hardware](https://img.shields.io/badge/Dominio-Hardware%20y%20Esquem%C3%A1ticos-6366f1?style=for-the-badge)

**Propósito:** documentar el diseño físico del nodo de borde y del gateway: lista de materiales, ruteo de pines, esquemático, protección eléctrica, calibración y consumo, con evidencia del montaje.

---

## 1. Arquitectura física y gemelo digital 3D

El hardware de borde consolida cuatro sensores y tres actuadores en un único ESP32, garantizando compatibilidad eléctrica (3.3 V) y consumo contenido bajo carga Wi-Fi. El diseño estructural y de encapsulado se aloja en un visor interactivo externo:

> **[🌍 Abrir visualización 3D del encapsulado WMS (visor externo)](https://fancy-faloodeh-f69a43.netlify.app)**

![Esquemático del nodo WMS en Tinkercad](https://github.com/user-attachments/assets/12915972-e6d1-4f79-a5fe-5172684f130d)

<!-- ![Fotografía del montaje real](./ruta/a/tu/imagen_montaje_real.jpg) -->

> **Figura del montaje físico del nodo**
> Montaje real del prototipo de borde con microcontrolador ESP32, sensórica integrada (HC-SR04, DHT11, BMP180, LDR), pantalla LCD 16×2 y actuadores in situ.

---

## 2. Lista de materiales (BOM)

| Componente | Variable medida | Descripción técnica | Rango operativo / nivel lógico |
| :--- | :--- | :--- | :--- |
| **ESP32 NodeMCU** | — | Microcontrolador de borde con Wi-Fi | 3.3 V lógico · dual-core |
| **Raspberry Pi 5** | — | Gateway IoT local (broker MQTT + SQLite) | 5.1 V / 3 A (fuente dedicada) |
| **HC-SR04** | Nivel de agua | Sensor ultrasónico (pulsos de 40 kHz) | 2–400 cm · lógica 5 V |
| **DHT11** | Clima local | Temperatura y humedad relativa | 0–50 °C · 20–90 % HR · 3.3 V |
| **BMP180** | Presión atmosférica | Barómetro por bus I²C (dirección `0x77`) | 300–1100 hPa · 3.3 V |
| **LDR** | Radiación solar (proxy) | Fotorresistencia analógica | ADC 0–4095 · 3.3 V |
| **LCD 16×2 + I²C** | Interfaz local | Pantalla alfanumérica con expansor `0x27` | 5 V (ver nota de bus) |
| **Pulsador** | Control físico | Silenciado de alarmas (ACK) | Pull-up interna 3.3 V |
| **Buzzer + LED RGB** | Alarmas *in situ* | Actuador sonoro (PWM) y lumínico | Lógica 3.3 V |

---

## 3. Ruteo de pines (pinout ESP32)

| Pin ESP32 | Función / señal | Componente destino | Nivel de tensión | Detalle físico |
| :--- | :--- | :--- | :--- | :--- |
| **GPIO 21 / 22** | SDA / SCL (I²C) | BMP180 + LCD 16×2 | 3.3 V / 5 V | Bus I²C compartido (ver riesgo) |
| **GPIO 18** | Salida digital (TRIG) | HC-SR04 | 3.3 V → 5 V | Disparo |
| **GPIO 19** | Interrupción (ECHO) | HC-SR04 | 5 V → 3.3 V | **Protegido por divisor de tensión** |
| **GPIO 27** | Entrada digital (DATA) | DHT11 | 3.3 V | Requiere pull-up de 10 kΩ |
| **GPIO 34** | Entrada analógica (ADC) | LDR | 3.3 V | ADC1 (no interfiere con Wi-Fi) |
| **GPIO 14** | Interrupción / digital in | Pulsador (ACK) | 3.3 V | `INPUT_PULLUP` |
| **GPIO 25 / 26 / 32** | Salida digital (PWM) | LED RGB | 3.3 V | Resistencias de 220 Ω |
| **GPIO 33** | Salida digital | Buzzer activo | 3.3 V | Activación directa |

El pinout anterior se validó contra el firmware definitivo (`ESP32_Sensores.ino`). Si se emplea otro modelo de placa, esta tabla debe actualizarse en consecuencia.

---

## 4. Esquemático eléctrico

```mermaid
flowchart LR
    V5["Fuente 5 V / 2 A"] --> ESP["ESP32 VIN"]
    V5 --> HCS["HC-SR04 VCC"]
    V5 --> LCD["LCD I²C VCC"]
    ESP -- "3.3 V" --> DHT["DHT11 VCC"]
    ESP -- "3.3 V" --> BMP["BMP180 VCC"]
    ESP -- "3.3 V" --> LDR["Divisor LDR"]
    ESP -- "GPIO18" --> HCS
    HCS -- "ECHO 5 V" --> DIV["Divisor R1=1k / R2=2k"]
    DIV -- "3.33 V" --> ESP
    ESP -- "GPIO21/22" --> BMP
    ESP -- "GPIO21/22" --> LCD
    ESP -- "GPIO27" --> DHT
    ESP -- "GPIO34" --> LDR
    ESP -- "GPIO25/26/32" --> RGB["LED RGB"]
    ESP -- "GPIO33" --> BUZ["Buzzer"]
    ESP -- "GPIO14" --> BTN["Pulsador ACK"]
```

---

## 5. Protección eléctrica y diseño de buses

### 5.1 Divisor de tensión (protección del pin ECHO)

El pin `ECHO` del HC-SR04 entrega **5 V**, pero el ESP32 tolera **3.3 V**. Conectarlo directo degradaría el GPIO 19. Se implementó un divisor con resistencias comerciales ($R_1 = 1\text{ k}\Omega$, $R_2 = 2\text{ k}\Omega$):

$$
V_{\text{out}} = V_{\text{in}} \cdot \left( \frac{R_2}{R_1 + R_2} \right)
= 5\text{ V} \cdot \left( \frac{2\text{ k}\Omega}{3\text{ k}\Omega} \right)
= 3.33\text{ V}
$$

Este nivel activa de forma robusta y segura el estado `HIGH` del GPIO 19.

### 5.2 Bus I²C compartido

El **BMP180 (`0x77`)** y el **LCD 16×2 (`0x27`)** comparten GPIO 21 y 22. Al operar en direcciones distintas no hay colisión de datos. Muchos módulos LCD I²C incluyen pull-ups a VCC (5 V); si se alimentan a 5 V, el bus puede llevar 5 V a GPIO 21/22. La mitigación consiste en alimentar el LCD a 3.3 V si el módulo lo permite, retirar las pull-ups del módulo y usar pull-ups externas a 3.3 V, o interponer un adaptador de nivel bidireccional. Se debe verificar con multímetro antes de conectar el ESP32.

### 5.3 Alimentación

| Elemento | Alimentación | Justificación |
| :--- | :--- | :--- |
| **Nodo ESP32** | 5 V / 2 A | Margen para picos Wi-Fi y periféricos |
| **Raspberry Pi 5** | 5.1 V / 3 A | Fuente oficial; sostiene broker y SQLite |

---

## 6. Calibración e interrupciones (ISR)

### 6.1 Calibración experimental del nivel y umbrales del firmware

Para traducir el tiempo de vuelo ultrasónico en distancia física y capacidad relativa del reservorio, el firmware (`ESP32_Sensores.ino`) aplica la cinemática del sonido y parametriza los límites geométricos del banco de pruebas:

#### 1. Cálculo físico de la distancia
A partir del pulso en el pin `ECHO` y considerando la velocidad de propagación acústica en el aire a temperatura ambiente estándar ($343\ \text{m/s}$ o $0.0343\ \text{cm}/\mu\text{s}$):

$$
d = \frac{t_{\text{vuelo}} \cdot 0.0343}{2} \quad [\text{cm}]
$$

El código implementa un timeout de $30\ 000\ \mu\text{s}$ en la captura del eco para evitar congelamientos si no hay retorno acústico (retornando `-1.0f`).

#### 2. Parámetros geométricos de calibración
El comportamiento hidrostático del tanque se calibra con dos puntos de referencia operativos:
- **Tanque lleno ($d_{\text{lleno}} = 5.0\ \text{cm}$):** Distancia mínima admisible entre el sensor `HC-SR04` y la superficie máxima del agua para respetar la zona ciega (*blind zone*) del transductor y evitar ecos espurios. Representa el **100 % de capacidad útil**.
- **Umbral de nivel crítico ($d_{\text{crítico}} = 15.0\ \text{cm}$):** Definido en el firmware mediante la constante `UMBRAL_DISTANCIA_CRITICA_CM = 15.0f`. Cuando la columna de agua se vacía hasta este nivel, la distancia aumenta a 15 cm y representa el **0 % de capacidad útil** (disparo inmediato de alarma).

#### 3. Conversión a porcentaje de nivel útil restante
La función de interpolación lineal que refleja la fracción de agua disponible respecto al volumen útil de 10 cm ($15.0\ \text{cm} - 5.0\ \text{cm}$) se define como:

$$
\text{Nivel (\%)} = \text{constrain}\left( \frac{15.0 - d_{\text{actual}}}{15.0 - 5.0} \cdot 100,\ 0.0,\ 100.0 \right)
$$

- Si $d_{\text{actual}} \le 5.0\ \text{cm} \implies \text{Nivel} = 100.0\ \%$ (tanque lleno).
- Si $d_{\text{actual}} = 10.0\ \text{cm} \implies \text{Nivel} = 50.0\ \%$ (mitad de capacidad).
- Si $d_{\text{actual}} \ge 15.0\ \text{cm} \implies \text{Nivel} = 0.0\ \%$ (reserva crítica / agotamiento).

#### 4. Máquina de estados e histéresis anti-rebote (`actualizarNivelCritico`)
Para impedir falsos disparos o conmutaciones intermitentes causadas por oleaje o ruido sensorial en el límite de decisión, el firmware incorpora una histéresis de seguridad de **0.5 cm** (`HISTERESIS_NIVEL_CM = 0.5f`):

$$
d_{\text{rearme}} \le \text{UMBRAL\_DISTANCIA\_CRITICA\_CM} - \text{HISTERESIS\_NIVEL\_CM} = 15.0 - 0.5 = 14.5\ \text{cm}
$$

- **Disparo de alarma crítica (`ESTADO_ROJO`):** Si $d_{\text{actual}} \ge 15.0\ \text{cm}$, se establece `nivelCritico = true`, conmutando el LED a rojo fijo y activando el buzzer en el patrón sonoro de emergencia.
- **Desactivación / Rearme:** La condición crítica solo se levanta cuando el nivel del agua se recupera y la distancia desciende por debajo de **$14.5\ \text{cm}$** (equivalente a recuperar al menos un 5 % de la columna útil de agua).

### 6.2 Lectura ultrasónica no bloqueante (ISR en RAM)

`pulseIn()` bloquea el núcleo esperando el retorno del pulso y, en un nodo que gestiona red y servidor web, causa desconexiones y latencia. WMS implementa concurrencia por hardware:

1. **Interrupción por flanco `CHANGE`:** la ISR se dispara solo cuando `ECHO` cambia de estado.
2. **Atributo `IRAM_ATTR`:** la rutina se carga en RAM interna y evita el *Guru Meditation Error* (cache disabled) al leer Flash con el Wi-Fi activo.
3. **Marca de tiempo con `micros()`:** la ISR solo guarda marcas en variables `volatile`; la matemática ocurre en el ciclo principal.

---

## 7. Perfil de consumo eléctrico

**Consumo experimental del borde (ESP32):**

| Estado operativo | Consumo medido (aprox.) | Impacto de red / periféricos |
| :--- | :--- | :--- |
| Inactivo / reposo | 85 mA | Wi-Fi en escucha pasiva (STA) |
| Transmisión de red | 120 mA | Ráfaga MQTT o servicio HTTP |
| Alarma crítica | 165 mA | Wi-Fi activo + buzzer PWM + LED RGB |

Los valores se obtuvieron con fuente de laboratorio y amperímetro en serie; el dato de alarma crítica corresponde al peor caso (Wi-Fi activo + buzzer PWM + LED RGB). Si se reemplaza el instrumento o se repite la medición, actualizar la tabla.

---

## 8. Ensamblaje y encapsulado

El nodo de borde se aloja en una carcasa compacta de ABS/PLA impresa en 3D, con la electrónica separada del contacto directo con el agua. La distribución interna sigue una disposición estándar:

- **Compartimento superior:** LCD 16×2 y LED RGB orientados hacia el exterior para lectura directa; buzzer con salida de sonido por rejilla.
- **Placa central:** ESP32 NodeMCU montada sobre soportes, con el LDR apuntando hacia la cubierta superior (captación de luz ambiente).
- **Compartimento inferior:** sensores HC-SR04, DHT11 y BMP180, con el ultrasonido apuntando hacia la superficie del agua a través de un orificio sellado; cables de señal agrupados y fijados con bridas.
- **Estanqueidad:** junta de goma en la tapa y paso de cables sellado con silicona; grado de protección objetivo IP54 para intemperie ligera.

El gateway (Raspberry Pi 5) se instala en un gabinete separado y ventilado, junto a la fuente de 5.1 V / 3 A, con el broker Mosquitto y la base SQLite corriendo de forma continua. Ambos equipos se interconectan por Wi-Fi (WLAN local), de modo que el nodo puede ubicarse junto al reservorio y el gateway en un punto con mejor cobertura y alimentación estable.

---

**Navegación:** [← 03 · Solución y Arquitectura](03-solucion-y-arquitectura) · [Inicio](Home) · [05 · Software y Red →](05-software-y-red)