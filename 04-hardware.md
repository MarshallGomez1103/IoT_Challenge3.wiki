# 04 · Hardware y Esquemáticos

![Módulo 04/11](https://img.shields.io/badge/Módulo%20Wiki-04%2F11-0ea5e9?style=for-the-badge)
![Dominio: Hardware](https://img.shields.io/badge/Dominio-Hardware%20y%20Esquem%C3%A1ticos-6366f1?style=for-the-badge)

**Propósito:** documentar el diseño físico del nodo de borde y del gateway: lista de materiales, ruteo de pines, esquemático, protección eléctrica, calibración y consumo, con evidencia del montaje.

> **📍 Ubicación en la guía:** Enunciado §2 *Solución propuesta → esquemático de hardware y criterios de diseño*.

---

## 1. Arquitectura física y gemelo digital 3D

El hardware de borde consolida cuatro sensores y tres actuadores en un único ESP32, garantizando compatibilidad eléctrica (3.3 V) y consumo contenido bajo carga Wi-Fi. El diseño estructural y de encapsulado se aloja en un visor interactivo externo:

> **[🌍 Abrir visualización 3D del encapsulado WMS (visor externo)](https://fancy-faloodeh-f69a43.netlify.app)**

![Esquemático del nodo WMS en Tinkercad](https://github.com/user-attachments/assets/12915972-e6d1-4f79-a5fe-5172684f130d)

<!-- ![Fotografía del montaje real](./ruta/a/tu/imagen_montaje_real.jpg) -->

> **🖼️ Figura pendiente — Montaje físico del nodo**
> Subir la fotografía del montaje real (ESP32, sensores, LCD y actuadores) como adjunto de la wiki y reemplazar este bloque por:
> `![Montaje real del nodo WMS](URL_DEL_ADJUNTO)`

> **📝 TODO — Gemelo digital**
> Cuando el visor 3D se publique en GitHub Pages, reemplazar el enlace de Netlify por la URL definitiva y añadir una captura.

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

> **📝 TODO — Pinout**
> Confirmar el pinout contra el firmware definitivo y anotar cualquier cambio. Si se usa otro modelo de placa, actualizar la tabla.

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

> **📝 TODO — Esquemático**
> Insertar el esquemático definitivo (KiCad, Fritzing o Tinkercad) como imagen y adjuntar el archivo fuente en [11 · Anexos](11-anexos). El diagrama Mermaid es solo una vista de bloques.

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

El **BMP180 (`0x77`)** y el **LCD 16×2 (`0x27`)** comparten GPIO 21 y 22. Al operar en direcciones distintas no hay colisión de datos.

> **⚠️ Riesgo identificado — pull-ups del LCD a 5 V**
> Muchos módulos LCD I²C incluyen pull-ups a VCC (5 V). Si se alimentan a 5 V, el bus puede llevar 5 V a GPIO 21/22. **Mitigación:** alimentar el LCD a 3.3 V si el módulo lo permite, retirar las pull-ups del módulo y usar pull-ups externas a 3.3 V, o interponer un adaptador de nivel bidireccional. Verificar con multímetro antes de conectar el ESP32.

### 5.3 Alimentación

| Elemento | Alimentación | Justificación |
| :--- | :--- | :--- |
| **Nodo ESP32** | 5 V / 2 A | Margen para picos Wi-Fi y periféricos |
| **Raspberry Pi 5** | 5.1 V / 3 A | Fuente oficial; sostiene broker y SQLite |

---

## 6. Calibración e interrupciones (ISR)

### 6.1 Calibración experimental del nivel

Para traducir la distancia ultrasónica bruta en capacidad relativa se establecieron referencias estáticas en campo:

- **Lleno (100 %):** 5 cm (distancia mínima segura para el cono ultrasónico).
- **Vacío (0 %):** 20 cm (distancia de fondo del tanque).

$$
\text{Nivel (\%)} = \left( \frac{\text{Vacío} - \text{Distancia}_{\text{actual}}}{\text{Vacío} - \text{Lleno}} \right) \cdot 100
$$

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

> **📝 TODO — Consumo**
> Indicar el instrumento de medición y la fecha. Si el dato es estimado, marcarlo como tal.

---

## 8. Ensamblaje y encapsulado

> **📝 TODO — Ensamblaje**
> Describir: (1) distribución física dentro de la carcasa, (2) sujeción de sensores, (3) ruteo de cables, (4) sellado y (5) pruebas de continuidad. Adjuntar fotos de cada paso.

---

## 9. Verificación de hardware

| Verificación | Método | Resultado esperado |
| :--- | :--- | :--- |
| Continuidad y cortos | Multímetro antes de energizar | Sin corto entre 5 V y GND |
| Nivel en GPIO 19 | Medición con ECHO activo | ≈ 3.33 V |
| Direcciones I²C | Escáner I²C | `0x27` (LCD) y `0x77` (BMP180) |
| Rango ultrasónico | Objeto a 5 y 20 cm | Nivel 100 % y 0 % |
| Consumo | Fuente con amperímetro | ≤ 165 mA en alarma |

---

## ✅ Checklist de cierre

- [ ] Foto del montaje real subida y enlazada.
- [ ] Esquemático definitivo adjunto (imagen + archivo fuente).
- [ ] Riesgo de pull-ups del LCD verificado y mitigado.
- [ ] Tabla de calibración coincide con el firmware.
- [ ] Pinout validado contra el código.

---
**Navegación:** [← 03 · Solución y Arquitectura](03-solucion-y-arquitectura) · [Inicio](Home) · [05 · Software y Red →](05-software-y-red)
