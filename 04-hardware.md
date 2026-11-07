# 04 ◈ Hardware y Sensores

> [!IMPORTANT]
> La arquitectura y las características descritas son propuestas pendientes de comprobación mediante implementación y evidencia reproducible.


Diseño e implementación de hardware del WMS: arquitectura de borde (ESP32) y gateway local (Raspberry Pi), BOM, ruteo de pines, protección eléctrica y calibración.

![Módulo Wiki 04/11](https://img.shields.io/badge/Módulo%20Wiki-04%2F11-0ea5e9?style=for-the-badge)

![Dominio: Hardware & Sensores](https://img.shields.io/badge/Dominio-Hardware%20%26%20Sensores-6366f1?style=for-the-badge)


# Diseño e Implementación de Hardware y Electrónica

**Arquitectura de Borde (ESP32) y Gateway Local (Raspberry Pi).** El nodo de borde gobierna la sensórica y los actuadores in situ; la Raspberry Pi actúa como gateway/broker en la misma red local, cerrando la capa física de la arquitectura distribuida.

***

## ◈ Arquitectura Física y Diagramas UML

El diseño contempla un boceto, la revisión de niveles lógicos, direcciones I2C y consumo, y la validación mediante simulación y montaje. La evidencia correspondiente está pendiente.

Boceto inicial del nodo: pendiente de incorporar

Boceto inicial de la disposición de componentes del nodo de borde.

Diagrama de despliegue UML: pendiente de incorporar

Diagrama de despliegue UML: los periféricos I/O se conectan al ESP32, y el ESP32 se comunica con la Raspberry Pi vía red local.

***

## ⬡ Lista de Materiales (BOM) y Sensores

| Componente | Variable medida | Descripción técnica | Rango operativo |
| - | - | - | - |
| **ESP32** | — | Microcontrolador del nodo de borde con WiFi integrado | 3.3V lógico · dual-core |
| **Raspberry Pi** | — | Gateway IoT local (broker MQTT + SQLite) | 5.1V / 3A |
| **HC-SR04** | Nivel de agua | Sensor ultrasónico, pulsos de 40 kHz, señal 5V | 2 cm – 400 cm |
| **DHT11 / DHT22** | Temperatura / Humedad | Sensor capacitivo de temperatura y humedad relativa | 0–50 °C · 20–90 %HR |
| **BMP180** | Presión atmosférica | Sensor barométrico por bus I2C (0x77) | 300–1100 hPa |
| **LDR / Fotorresistor** | Radiación / Luz | Sensor analógico de intensidad lumínica | Lectura ADC 0–4095 |
| **LCD 16x2 + I2C** | Interfaz local | Visualización in situ vía backpack I2C (0x27) | 5V |
| **Pulsador** | Control | Botón de reconocimiento / silenciado de alarma | Pull-up |
| **Buzzer + LED RGB** | Alarmas in situ | Actuadores sonoro y lumínico de alerta | 3.3V (PWM) |

> [!NOTE]
>
> La propuesta contempla un **LDR/fotorresistor** como indicador relativo de luz. Su calibración y su relación con la radiación requieren validación.

***

## ▸ Ruteo de Pines y Esquemático (Montaje del Nodo ESP32)

Esquemático digital: pendiente de incorporar

Esquemático digital del nodo (Proteus / Wokwi).

Montaje real: pendiente de incorporar

Fotografía del montaje real del nodo de borde.

| Pin ESP32 | Función / Señal | Componente | Alimentación | Observación |
| - | - | - | - | - |
| **GPIO21 / GPIO22** | SDA / SCL (I2C) | BMP180 + LCD I2C | 3.3V / 5V | Bus I2C compartido |
| **GPIO18** | TRIG | HC-SR04 | 5V | Disparo del pulso |
| **GPIO19** | ECHO | HC-SR04 | 3.3V | Vía divisor de tensión |
| **GPIO27** | Datos | DHT11/22 | 3.3V | Resistencia pull-up |
| **GPIO34** | ADC | LDR | 3.3V | Solo entrada (input-only) |
| **GPIO14** | Entrada digital | Pulsador | 3.3V | Configurado Pull-Up |
| **GPIO25 / GPIO26 / GPIO32** | PWM | LED RGB | 3.3V | Canales R/G/B |
| **GPIO33** | Salida digital | Buzzer | 3.3V | Activo en LOW |

***

## ⚡ Protección Eléctrica y Diseño de Buses

### Divisor de Tensión (ECHO)

El pin ECHO del HC-SR04 entrega **5V**, pero los GPIO del ESP32 toleran un máximo de **3.3V**. Conectarlo directo a GPIO19 **quemaría el pin**. El cálculo ilustrativo con `R1 = 1 kΩ` y `R2 = 2 kΩ` da 3,33 V nominal; este valor supera 3,3 V y no contempla tolerancias, por lo que no se debe asumir que protege el GPIO:

```text
Vout = Vin * ( R2 / (R1 + R2) )
Vout = 5V  * ( 2kΩ / (1kΩ + 2kΩ) )
Vout = 5V  * 0.6667
Vout ≈ 3.33 V
```

> [!WARNING]
>
> Nunca conectar la señal ECHO de 5V directamente al GPIO19. Debe seleccionarse y verificarse una adaptación de niveles adecuada con tolerancias antes de conectar el microcontrolador.

### Compartición del Bus I2C

Para reducir cableado, el **BMP180 (0x77)** y el **LCD 16x2 (0x27)** se conectan en paralelo sobre el mismo bus I2C (GPIO21/22). Las direcciones distintas no garantizan compatibilidad eléctrica: deben verificarse los pull-ups, los niveles de tensión y la necesidad de conversión de nivel antes de conectar el bus.

***

## ◈ Calibración Matemática e Interrupciones de Hardware (ISR)

### Calibración del Nivel

Una conversión propuesta emplea distancias de referencia del reservorio, por ejemplo **Lleno = 5 cm** (distancia mínima al sensor) y **Vacío = 15 cm** (distancia máxima). El porcentaje de capacidad se calcula de forma dinámica:

```text
Porcentaje_Capacidad = ((Distancia_Maxima - Distancia_Medida) / (Distancia_Maxima - Distancia_Minima)) * 100
```

### Lectura Ultrasónica por ISR

**1. Se prohíbe pulseIn()**

`pulseIn()` es bloqueante: detiene la ejecución mientras espera el pulso, congelando el servidor web y la atención de red del ESP32.

**2. Interrupción por flanco CHANGE**

Se asocia una ISR al pin ECHO que dispara en cada cambio de estado (`CHANGE`).

**3. Marca de tiempo con micros()**

En el flanco de subida se guarda el instante inicial; en el de bajada, el final.

**4. Cálculo fuera de la ISR**

La diferencia de tiempos entrega el ancho del pulso y la distancia se calcula en el bucle principal, sin bloquear nada.

***

## ⬡ Alimentación y Perfil de Consumo Eléctrico

El **Nodo ESP32** se alimenta con un cargador de pared de **5V / 2A**. La documentación original propone los siguientes valores aproximados, pendientes de medición:

| Estado operativo | Consumo aproximado |
| - | - |
| Inactivo | \~85 mA |
| Transmisión de red | \~120 mA |
| Alarma crítica | \~165 mA |

> [!NOTE]
>
> La **Raspberry Pi (Gateway)** se alimenta de forma independiente con una fuente de **5.1V / 3A**, dimensionada para sostener el broker MQTT y la base de datos SQLite de forma estable.

***

[← 03. Solución y Arquitectura](03-solucion-y-arquitectura)
[05. Software y Red (MQTT) →](05-software-y-red)
