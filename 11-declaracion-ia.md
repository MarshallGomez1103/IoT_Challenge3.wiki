# 11 · Declaración de IA

![Módulo 11/12](https://img.shields.io/badge/Módulo%20Wiki-11%2F12-0ea5e9?style=for-the-badge)
![Dominio: Declaración de IA](https://img.shields.io/badge/Dominio-%C3%89tica%20y%20Transparencia-6366f1?style=for-the-badge)

**Propósito:** formalizar la auditoría de integridad académica, ética ingenieril y transparencia en el uso de herramientas de Inteligencia Artificial (IA) generativa durante el ciclo de diseño, codificación, depuración y redacción técnica del proyecto WMS, de conformidad con las directrices del Challenge #3.

---

## 1. Principios éticos y marco de gobernanza

El equipo de trabajo adoptó un protocolo estricto de gobernanza ética para la interacción con modelos fundacionales de IA:

* **Asistencia técnica, no delegación de responsabilidad:** La IA operó como herramienta de consulta rápida de sintaxis, formateo documental y contraste analítico. La concepción arquitectónica, las decisiones de seguridad física de los actuadores y la validación matemática fueron lideradas y asumidas íntegramente por los integrantes del equipo.
* **Verificación empírica obligatoria (*Human-in-the-Loop*):** Ningún fragmento de código, valor de componentes electrónicos o ecuación matemática sugerida por un modelo generativo fue incorporado a la solución sin haber sido verificado contra hojas de datos del fabricante (*datasheets*), compilado en banco de pruebas o validado en hardware físico real.
* **Privacidad y seguridad informática:** En concordancia con las buenas prácticas de ciberseguridad, ninguna clave privada, token de autenticación (API keys de Ubidots o Gemini), credencial Wi-Fi ni dato personal fue compartido en los prompts enviados a las plataformas de IA.

---

## 2. Herramientas de IA consultadas

| Herramienta | Proveedor | Versión / Modelo | Integrantes que la consultaron | Uso principal en el proyecto |
| :--- | :--- | :--- | :--- | :--- |
| **Google Gemini** | Google DeepMind | Gemini 2.5 Flash / Pro | Elioth Gomez · David Sastre | Estructuración de esquemas de respuesta JSON estricta para el gateway, scripts de persistencia SQLite y depuración de tópicos MQTT. |
| **Claude** | Anthropic | Claude 3.5 Sonnet / 3.7 | Andrés Suárez · Elioth Gomez | Revisión de sintaxis en rutinas no bloqueantes con `millis()`, ecuaciones KaTeX en Markdown y análisis de sensibilidad FAO-56. |
| **Antigravity CLI** | Google | Antigravity AI Engine | Andrés Suárez | Estandarización de la wiki técnica en GitHub, generación de diagramas Mermaid y renderizado Three.js del gemelo digital. |

---

## 3. Matriz de uso por integrante

| Integrante del Equipo | Rol Principal | ¿Usó IA? | Alcance de la Asistencia | Módulos Impactados |
| :--- | :--- | :---: | :--- | :--- |
| **David Jasub Sastre Arias** | Líder de Proyecto · Arquitectura y Cloud | Sí | Consulta de buenas prácticas para conexión MQTT sobre TLS hacia Ubidots y formateo de tablas de arquitectura. | [01](01-contexto-y-requisitos), [03](03-solucion-y-arquitectura), [05](05-software-y-red) |
| **Elioth Thomas Gomez Morales** | Hardware, Firmware, Gateway e IA | Sí | Optimización de temporizadores no bloqueantes en ESP32 C++, configuración de demonios `systemd` en Linux y manejo de SQLite *Store-and-Forward*. | [04](04-hardware), [05](05-software-y-red), [06](06-modulo-ia), [07](07-pruebas-y-validacion) |
| **Andrés Felipe Suárez Banoy** | Liderazgo de Documentación, Diagramación y Asistencia | Sí | Normalización tipográfica KaTeX, estructuración de diagramas Mermaid (secuencia, flujo y bloques), modelado Three.js y balance de costos BOM. | [02](02-equipo-y-roles), [03](03-solucion-y-arquitectura), [08](08-resultados-y-analisis), [09](09-modelo-de-negocio), [10](10-conclusiones), [12](12-anexos) |

---

## 4. Registro de prompts, respuestas y aplicación técnica

A continuación se registran los cuatro casos de interacción más representativos con las herramientas de IA, detallando la instrucción formulada, la salida recibida y su aplicación en la solución final:

### Caso 1 · Esquema JSON para Gemini 2.5 Flash en el gateway
* **Herramienta:** Google Gemini  
* **Fecha:** 28 de octubre de 2026  
* **Consultado por:** Elioth Thomas Gomez  
* **Prompt exacto formulado:**  
  > *"Necesito un script en Python con google-genai para llamar a gemini-2.5-flash enviando un resumen de 24 horas de telemetría de agua y clima. El modelo DEBE responder obligatoriamente en JSON estricto sin saludos ni texto introductorio, con las llaves: nivel_riesgo_sugerido, diagnostico, anomalia_detectada (booleano) y acciones_recomendadas (lista). ¿Cómo se configura el schema con Pydantic o el cliente moderno?"*
* **Respuesta de la IA (síntesis):**  
  Explicó la configuración de `generation_config` utilizando el parámetro `response_mime_type="application/json"` y la definición de la clase esquemática con `typing.TypedDict` o clases de Pydantic para garantizar que el modelo no emita texto conversacional.
* **Aplicación verificada en el proyecto:**  
  Se integró en el script `gateway_bridge.py` en la Raspberry Pi 5 ([06 · Módulo de IA](06-modulo-ia)), logrando un 100 % de éxito en el parseo automático de los diagnósticos.

---

### Caso 2 · Ecuación de evaporación FAO-56 Penman-Monteith y sensibilidades
* **Herramienta:** Claude 3.5 Sonnet  
* **Fecha:** 2 de noviembre de 2026  
* **Consultado por:** Andrés Felipe Suárez  
* **Prompt exacto formulado:**  
  > *"Tenemos un tanque de agua en Chía, Cundinamarca (altitud 2560 msnm, presión 75 kPa, temp media 14 °C). Queremos fundamentar el factor climático del riesgo hídrico basándonos en la ecuación FAO-56 Penman-Monteith. ¿Cómo se descomponen los términos de radiación neta frente al término aerodinámico (déficit de presión de vapor y viento) para justificar los pesos relativos de los sensores (LDR, DHT11, BMP180)?"*
* **Respuesta de la IA (síntesis):**  
  Proporcionó el desglose analítico de la ecuación FAO-56, calculando la pendiente de la curva de saturación $\Delta \approx 0.104\text{ kPa/°C}$ y la constante psicrométrica $\gamma \approx 0.050\text{ kPa/°C}$, demostrando que el término de radiación representa más del 70 % de la evapotranspiración potencial en la Sabana Centro.
* **Aplicación verificada en el proyecto:**  
  Permitió justificar con rigor científico los factores de ponderación ambiental ($74.74\%$ solar, $14.79\%$ temperatura, $10.26\%$ sequedad) sustentados en NASA POWER en [03 · Solución y Arquitectura](03-solucion-y-arquitectura).

---

### Caso 3 · Histéresis anti-rebote no bloqueante en firmware ESP32
* **Herramienta:** Claude 3.7  
* **Fecha:** 30 de octubre de 2026  
* **Consultado por:** Elioth Thomas Gomez  
* **Prompt exacto formulado:**  
  > *"En un ESP32 en C++ para Arduino IDE, el sensor ultrasónico HC-SR04 oscila cerca de los 15 cm por el oleaje del agua. Escribe una función de histéresis no bloqueante con millis() que pase a estado crítico si la distancia es >= 15.0 cm, pero solo regrese a normal si baja de 14.5 cm, aplicando además un promedio móvil de 5 muestras."*
* **Respuesta de la IA (síntesis):**  
  Suministró la estructura de función con buffer circular de 5 elementos e histéresis diferencial mediante variables de umbral estáticas.
* **Aplicación verificada en el proyecto:**  
  Se adaptó e incorporó en el firmware oficial [`ESP32_Sensores.ino`](file:///home/a_dres17/Documentos/IoT/ESP32_Sensores.ino) en la rutina `actualizarNivelCritico()`, verificada en el ensayo QA-01 ([04 · Hardware](04-hardware)).

---

### Caso 4 · Adaptación de escena y sombras en Three.js para el gemelo digital
* **Herramienta:** Antigravity AI Engine  
* **Fecha:** 5 de noviembre de 2026  
* **Consultado por:** Andrés Felipe Suárez  
* **Prompt exacto formulado:**  
  > *"¿Cómo configuro un visor interactivo en Three.js embebible en un solo archivo HTML que muestre un reservorio de agua cilíndrico translúcido, un flotador animado según el nivel, sombras suaves con DirectionalLight y controles de órbita OrbitControls sin dependencias pesadas de bundler?"*
* **Respuesta de la IA (síntesis):**  
  Proveyó la plantilla modular basada en importación vía CDN (ES Modules de Three.js y OrbitControls), configurando `renderer.shadowMap.enabled = true` y materiales `MeshPhysicalMaterial` con transmisión para emular el agua.
* **Aplicación verificada en el proyecto:**  
  Base del gemelo digital 3D desplegado en GitHub Pages y enlazado en [04 · Hardware y Esquemáticos](04-hardware) y [12 · Anexos](12-anexos).

---

## 5. Metodología de validación humana y contraste técnico

Para garantizar que ningún error conceptual o alucinación de los modelos de IA ingresara a los entregables del proyecto, se ejecutó un protocolo de validación en cinco niveles:

```mermaid
flowchart LR
    A["Salida de IA\n(Propuesta)"] --> B["Nivel 1\nContraste Datasheets"]
    B --> C["Nivel 2\nCompilación / Sintaxis"]
    C --> D["Nivel 3\nPrueba en Hardware Real"]
    D --> E["Nivel 4\nRevisión Cruzada (Pares)"]
    E --> F["Solución Integrada\nWiki & Firmware"]
```

1. **Contraste con hojas de datos técnicas (*Datasheets*):**  
   Los niveles de tensión sugeridos para la interfaz ultrasónica fueron contrastados con el *Espressif ESP32 Technical Reference Manual* y la hoja de especificaciones del sensor HC-SR04, verificando la necesidad obligatoria del divisor de tensión a 3.33 V ([12 · Anexos y Referencias](12-anexos)).
2. **Compilación y verificación sintáctica estricta:**  
   Todo código sugerido fue compilado bajo el toolchain oficial de `espressif:esp32` en Arduino IDE y ejecutado con Python 3.11 en entorno virtual en Raspberry Pi OS.
3. **Validación empírica en banco de pruebas físico:**  
   Los algoritmos de alarma e histéresis fueron probados en la celda hidrométrica real con cinta milimetrada de precisión, comprobando tiempos de disparo y comportamiento del buzzer y LED RGB.
4. **Revisión entre pares (*Peer Review*):**  
   Cada módulo de la wiki y cambio sustancial de firmware fue auditado por un integrante distinto al autor antes de ser confirmado en el repositorio Git.
5. **Cotejo con literatura científica y normativa:**  
   La formulación del índice de riesgo se contrastó con las guías de la Organización Mundial de la Salud (*Water Safety Plan Manual*) y la norma técnica internacional **IEC/ISO 31010:2019**, asegurando fundamento metodológico válido.

---

## 6. Declaración jurada de autoría y originalidad

Los integrantes del equipo suscriben formalmente la presente declaración de autoría y transparencia:

> *"Declaramos bajo gravedad de juramento académico que el diseño conceptual, la arquitectura del sistema, la programación del firmware y los scripts del gateway, el montaje del hardware físico y la redacción de la presente wiki técnica representan el trabajo original de los autores. Las herramientas de Inteligencia Artificial declaradas en este documento fueron empleadas exclusivamente como apoyo en tareas de optimización de sintaxis, traducción técnica y formateo documental. Todas las respuestas generadas por dichas herramientas fueron revisadas, contrastadas empíricamente y validadas por los miembros del equipo antes de su adopción definitiva en el proyecto WMS."*

| Integrante del Proyecto | Rol en el Proyecto | Firma Digital de Aceptación | Fecha |
| :--- | :--- | :---: | :---: |
| **David Jasub Sastre Arias** | Líder de Proyecto · Arquitectura y Cloud | *Aprobado y suscrito digitalmente* | Noviembre de 2026 |
| **Elioth Thomas Gomez Morales** | Hardware, Firmware, Gateway e IA | *Aprobado y suscrito digitalmente* | Noviembre de 2026 |
| **Andrés Felipe Suárez Banoy** | Liderazgo de Documentación y Diagramación | *Aprobado y suscrito digitalmente* | Noviembre de 2026 |

---
**Navegación:** [← 10 · Conclusiones y Retos](10-conclusiones) · [Inicio](Home) · [12 · Anexos y Referencias →](12-anexos)
