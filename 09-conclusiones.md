# 09 · Conclusiones y Retos

![Módulo 09/11](https://img.shields.io/badge/Módulo%20Wiki-09%2F11-0ea5e9?style=for-the-badge)
![Dominio: Conclusiones](https://img.shields.io/badge/Dominio-Conclusiones%20y%20Trabajo%20Futuro-6366f1?style=for-the-badge)

**Propósito:** cerrar la documentación con las conclusiones técnicas y de ingeniería, los retos enfrentados, las lecciones aprendidas y las líneas de trabajo futuro.

> **📍 Ubicación en la guía:** Enunciado §5 *Conclusiones, retos presentados, trabajo futuro y referencias*.

---

## 1. Conclusiones técnicas

> **📝 TODO — Redactar 5–7 conclusiones verificables**
> Cada conclusión debe apoyarse en una evidencia de [07](07-pruebas-y-validacion) u [08](08-resultados-y-analisis). Evite afirmaciones sin dato.

Puntos de partida ya sustentados por el proyecto:

1. **La arquitectura *Offline-First* es viable con hardware de bajo costo.** El nodo siguió midiendo, alertando y sirviendo su tablero local durante el corte de WAN, y el gateway retuvo las tramas en SQLite hasta la reconexión.
2. **La adquisición por ISR elimina el bloqueo del ultrasónico.** El uso de `IRAM_ATTR` + `micros()` permitió mantener el servidor HTTP y el cliente MQTT activos mientras se medía el nivel.
3. **La fusión 80/20 prioriza el riesgo físico local.** A diferencia del ACP regional (82.66 % de peso ambiental), la regla del firmware garantiza alerta inmediata ante extracciones bruscas del tanque.
4. **El lazo ACK local y remoto funciona.** El buzzer se silencia sin apagar el LED rojo, preservando el testigo visual del riesgo vigente.
5. **La separación borde/gateway/nube es adecuada para el problema.** El ESP32 no carga TLS ni base de datos; la Raspberry Pi asume persistencia e IA.

> **📝 TODO — Añadir conclusión sobre el módulo de IA**
> Indicar si la salida estructurada fue útil, qué tan seguido coincidió con la revisión humana y qué limitaciones se observaron.

---

## 2. Conclusiones por competencia evaluada

El enunciado evalúa tres competencias; conviene cerrar cada una explícitamente.

| Competencia | Peso | Cómo se evidencia en el proyecto |
| :--- | :---: | :--- |
| **Diseño ingenieril** | 45 % | Arquitectura de cuatro capas, requisitos trazables, prototipo validado y análisis de resultados. |
| **Comunicación** | 30 % | Wiki estructurada, diagramas UML, video demostrativo y sustentación oral. |
| **Autoaprendizaje** | 25 % | Integración de MQTT, SQLite, Gemini API y despliegue en Raspberry Pi. |

> **📝 TODO — Comunicación en segunda lengua**
> El RPA de comunicación menciona “expresión en una segunda lengua (inglés)”. Añadir un **abstract en inglés** de 150–200 palabras al inicio de la wiki o en este módulo antes de la entrega.

---

## 3. Retos presentados durante el desarrollo

| Reto | Cómo se abordó | Resultado |
| :--- | :--- | :--- |
| **Adaptación de tensión del HC-SR04 (5 V → 3.3 V)** | Divisor $R_1 = 1\text{ k}\Omega$, $R_2 = 2\text{ k}\Omega$ | 3.33 V estables en GPIO 19 |
| **Concurrencia en el ESP32** | ISR en `IRAM` + planificador `millis()` | Sin bloqueos ni reinicios |
| **Bus I²C compartido (BMP180 + LCD)** | Direcciones `0x77` y `0x27` | Sin colisiones |
| **Persistencia ante caída de WAN** | SQLite con bandera `synced` | Cero pérdida de tramas |
| **Silenciado remoto con confirmación** | Tópico `wms/sabana/nodo1/alarmas/ack` + ACK de estado | Lazo cerrado |
| **Integración de IA sin acoplar el borde** | Servicio Python en el gateway + JSON estricto | Borde liviano |

> **📝 TODO — Retos reales**
> Reemplazar o ampliar con los problemas que realmente ocurrieron (falsos ecos, Wi-Fi inestable, calibración, credenciales, etc.) y cómo se resolvieron.

---

## 4. Trabajo futuro y escalabilidad

| Línea | Descripción | Prioridad |
| :--- | :--- | :---: |
| **Conectividad** | LoRaWAN o NB-IoT para zonas sin Wi-Fi | Alta |
| **Energía** | Panel solar 5 W + baterías 18650 | Alta |
| **Sensor de nivel** | JSN-SR04T (IP67) o radar de microondas | Alta |
| **Encapsulado** | Gabinete ABS IP65/IP67 con prensaestopas | Media |
| **Escalabilidad** | Múltiples nodos con `wms/<zona>/<nodo>/#` | Media |
| **IA** | Modelos ligeros locales y pronóstico a 24–72 h | Media |
| **Caudal** | Sensor de flujo para completar la pregunta guía | Baja |
| **Calibración** | ETP con lisímetro o piranómetro de referencia | Baja |

---

## 5. Lecciones aprendidas

> **📝 TODO — Redactar 4–6 lecciones**
> Sugerencias de ejes: (1) planificar la calibración desde el inicio, (2) versionar el firmware, (3) separar secretos del repositorio, (4) documentar mientras se implementa, (5) probar el *fallback* sin red, (6) medir antes de optimizar.

---

## 6. Cierre

WMS demuestra que un nodo de bajo costo, un gateway local y una capa de IA bien delimitada pueden entregar alertas hídricas útiles sin depender de conectividad permanente. El prototipo cumple los requisitos del Challenge #3 en laboratorio; su salto a campo exige las mejoras de la sección 4 y una validación multi-nodo.

---

## ✅ Checklist de cierre

- [ ] Cada conclusión cita una evidencia concreta.
- [ ] Se cubren las tres competencias evaluadas.
- [ ] Se añadió el abstract en inglés.
- [ ] Los retos son reales, no genéricos.
- [ ] El trabajo futuro tiene prioridades.

---
**Navegación:** [← 08 · Resultados y Análisis](08-resultados-y-analisis) · [Inicio](Home) · [10 · Declaración de IA →](10-declaracion-ia)
