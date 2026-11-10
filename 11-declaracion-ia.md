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
| **OpenAI Codex / ChatGPT** | OpenAI | Codex / GPT-4o | David Sastre · Elioth Gomez | Asistencia en consulta de fragmentos de código, orientación algorítmica y depuración de sintaxis en diversas tareas de firmware y red. |
| **Claude Code** | Anthropic | Claude Code / Sonnet 3.7 | Elioth Gomez · David Sastre | Orientación técnica interactiva en terminal, consultas de integración entre servicios y optimización de scripts del gateway. |
| **Claude** | Anthropic | Claude 3.5 Sonnet / 3.7 | Andrés Suárez · Elioth Gomez | Revisión de sintaxis en rutinas no bloqueantes con `millis()`, ecuaciones KaTeX en Markdown y análisis de sensibilidad FAO-56. |
| **Antigravity CLI** | Google | Antigravity AI Engine | Andrés Suárez | Estandarización de la wiki técnica en GitHub, generación de diagramas Mermaid y renderizado Three.js del gemelo digital. |

---

## 3. Matriz de uso por integrante

| Integrante del Equipo | Rol Principal | ¿Usó IA? | Alcance de la Asistencia | Módulos Impactados |
| :--- | :--- | :---: | :--- | :--- |
| **David Jasub Sastre Arias** | Líder de Proyecto · Arquitectura y Cloud | Sí | Consulta de código con OpenAI Codex y Claude Code, orientación en conexión MQTT sobre TLS hacia Ubidots y depuración de arquitectura de red. | [01](01-contexto-y-requisitos), [03](03-solucion-y-arquitectura), [05](05-software-y-red) |
| **Elioth Thomas Gomez Morales** | Hardware, Firmware, Gateway e IA | Sí | Uso de OpenAI Codex y Claude Code para consulta de código y optimización de algoritmos en C++ (ESP32), configuración de demonios `systemd`, orquestación de la API de Google Gemini y persistencia SQLite. | [04](04-hardware), [05](05-software-y-red), [06](06-modulo-ia), [07](07-pruebas-y-validacion) |
| **Andrés Felipe Suárez Banoy** | Liderazgo de Documentación, Diagramación y Asistencia | Sí | Normalización tipográfica KaTeX, estructuración de diagramas Mermaid (secuencia, flujo y bloques), modelado Three.js y balance de costos BOM con asistencia de Claude y Antigravity. | [02](02-equipo-y-roles), [03](03-solucion-y-arquitectura), [08](08-resultados-y-analisis), [09](09-modelo-de-negocio), [10](10-conclusiones), [12](12-anexos) |

---

## 4. Registro y repositorio de prompts (`prompts_ai/`)

Para asegurar la máxima reproducibilidad y trazabilidad académica, todas las transcripciones textuales, instrucciones y consultas técnicas enviadas a los asistentes de IA se encuentran versionadas en el repositorio principal del proyecto, bajo el directorio dedicado:

👉 **[Explorar repositorio de prompts en GitHub (`/prompts_ai/`)](https://github.com/MarshallGomez1103/IoT_Challenge3/tree/main/prompts_ai)**

### Resumen de artefactos de auditoría de prompts registrados

| Archivo en Repositorio | Herramienta | Integrante | Propósito y Consulta Técnica | Módulo Aplicado |
| :--- | :--- | :--- | :--- | :--- |
| [`prompts_ai/01_esquema_gemini_json.md`](https://github.com/MarshallGomez1103/IoT_Challenge3/blob/main/prompts_ai/01_esquema_gemini_json.md) | Google Gemini 2.5 Flash | Elioth Thomas Gomez | Generación de esquema JSON forzado y tipado estricto para el gateway perimetral sin texto conversacional. | [06 · Módulo de IA](06-modulo-ia) |
| [`prompts_ai/02_fao56_penman_monteith.md`](https://github.com/MarshallGomez1103/IoT_Challenge3/blob/main/prompts_ai/02_fao56_penman_monteith.md) | Anthropic Claude 3.5 | Andrés Felipe Suárez | Análisis de sensibilidad agroclimática FAO-56 Penman-Monteith con datos de 25 años de NASA POWER Chía. | [03 · Solución](03-solucion-y-arquitectura) / [08 · Resultados](08-resultados-y-analisis) |
| [`prompts_ai/03_histeresis_esp32.md`](https://github.com/MarshallGomez1103/IoT_Challenge3/blob/main/prompts_ai/03_histeresis_esp32.md) | OpenAI Codex / Claude Code | Elioth Gomez · David Sastre | Implementación de máquina de estados con histéresis anti-rebote ($0.5\text{ cm}$) y promedio móvil en C++. | [04 · Hardware](04-hardware) / [05 · Software](05-software-y-red) |
| [`prompts_ai/04_threejs_gemelo_digital.md`](https://github.com/MarshallGomez1103/IoT_Challenge3/blob/main/prompts_ai/04_threejs_gemelo_digital.md) | Antigravity AI Engine | Andrés Felipe Suárez | Configuración de escena WebGL, sombreado fotométrico y controles de órbita Three.js para el gemelo digital 3D. | [04 · Hardware](04-hardware) / [12 · Anexos](12-anexos) |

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

## 6. Declaración jurada de autoría y transparencia

Declaramos formalmente bajo gravedad de juramento académico que el diseño conceptual, la arquitectura del sistema, la programación del firmware y los scripts del gateway, el montaje del hardware físico y la redacción de la presente wiki técnica representan el trabajo original de los autores.

Reconocemos y declaramos de manera transparente que durante el proceso de desarrollo se utilizaron herramientas de Inteligencia Artificial generativa (Google Gemini, OpenAI Codex, Claude Code, Anthropic Claude y Antigravity), las cuales operaron en todo momento bajo la estricta orientación, supervisión y criterio técnico de nuestro trabajo. Dichas herramientas fueron empleadas exclusivamente como apoyo en la optimización de tareas repetitivas, consulta de sintaxis de código, traducción técnica y formateo de artefactos documentales. Todas las respuestas, algoritmos y sugerencias generadas fueron rigurosamente analizadas, contrastadas empíricamente y validadas por los integrantes del equipo antes de su adopción definitiva en el proyecto WMS.

**Autores del proyecto WMS:**
* **David Jasub Sastre Arias** — Líder de Proyecto · Arquitectura General y Telemetría Cloud
* **Elioth Thomas Gomez Morales** — Ingeniero de Hardware, Firmware, Gateway Perimetral e IA
* **Andrés Felipe Suárez Banoy** — Jefe de Documentación, Diagramación Técnica y Gemelo Digital 3D

*Facultad de Ingeniería · Universidad de La Sabana · Noviembre de 2026*

---
**Navegación:** [← 10 · Conclusiones y Retos](10-conclusiones) · [Inicio](Home) · [12 · Anexos y Referencias →](12-anexos)
