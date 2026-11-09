# 10 · Declaración de IA

![Módulo 10/11](https://img.shields.io/badge/Módulo%20Wiki-10%2F11-0ea5e9?style=for-the-badge)
![Dominio: Declaración de IA](https://img.shields.io/badge/Dominio-%C3%89tica%20y%20Transparencia-6366f1?style=for-the-badge)

**Propósito:** cumplir el requisito obligatorio del enunciado sobre el uso de herramientas de Inteligencia Artificial durante el desarrollo del reto y la redacción de la wiki.

> **📍 Ubicación en la guía:** Enunciado §2 *Entregables → declaración de IA*.
>
> **Advertencia:** los trabajos que no incluyan esta declaración **no serán evaluados** cuando se evidencie el uso de IA. No hay lugar a reclamaciones.

---

## 1. Herramientas de IA consultadas

| Herramienta | Versión / modelo | Integrante que la usó | Uso principal |
| :--- | :--- | :--- | :--- |
| *Ej.: ChatGPT* | *GPT-4o / GPT-5* | *Nombre* | *Redacción, revisión de código* |
| *Ej.: Gemini* | *Gemini 2.5 Flash* | *Nombre* | *Explicación de MQTT / SQLite* |
| *Ej.: Claude* | *Claude Sonnet* | *Nombre* | *Estructura de la wiki* |

> **📝 TODO — Tabla de herramientas**
> Eliminar las filas de ejemplo que no apliquen y completar con las herramientas **realmente usadas**. Si no se usó IA, escribir explícitamente: “El equipo no utilizó herramientas de IA para el desarrollo ni para la redacción de esta wiki”.

---

## 2. Uso por integrante

| Integrante | ¿Usó IA? | Para qué | Módulos afectados |
| :--- | :---: | :--- | :--- |
| David Jasub Sastre | ⬜ | *pendiente* | *pendiente* |
| Elioth Thomas Gomez | ⬜ | *pendiente* | *pendiente* |
| Andrés Felipe Suárez | ⬜ | *pendiente* | *pendiente* |

> **📝 TODO — Uso por integrante**
> Ser específico: “generación de borrador”, “explicación de un error”, “revisión de redacción”, “traducción”, etc. No basta con “apoyo general”.

---

## 3. Prompts y transcripciones

El enunciado exige **compartir el enlace de la conversación** con el asistente **o transcribir las preguntas e instrucciones exactas**.

| # | Integrante | Herramienta | Enlace / transcripción | Resultado aplicado |
| :---: | :--- | :--- | :--- | :--- |
| 1 | *Nombre* | *Herramienta* | *URL o cita textual* | *Qué se incorporó y dónde* |
| 2 | *Nombre* | *Herramienta* | *URL o cita textual* | *Qué se incorporó y dónde* |

### 3.1 Plantilla de transcripción

```text
[Herramienta] · [Fecha] · [Integrante]
Prompt:
"<texto exacto enviado>"

Respuesta utilizada (resumen):
"<qué parte se usó>"

Aplicación en el proyecto:
<archivo, sección o módulo>
```

> **📝 TODO — Transcripciones**
> Añadir una fila por conversación relevante. Si el enlace es privado, transcribir el prompt exacto. **No incluir** datos personales, credenciales ni información de terceros.

---

## 4. Validación de las respuestas de IA

| Método de validación | Descripción | Evidencia |
| :--- | :--- | :--- |
| **Contraste con datasheets** | Verificación de pines, voltajes y rangos | Enlace al datasheet en [11](11-anexos) |
| **Prueba en el prototipo** | La sugerencia se ejecutó en hardware real | Caso QA en [07](07-pruebas-y-validacion) |
| **Revisión entre pares** | Otro integrante revisó la salida | Commit o acta |
| **Compilación / ejecución** | El código sugerido compila y corre | Log o captura |
| **Contraste bibliográfico** | Comparación con fuentes IEEE | Referencias en [11](11-anexos) |

> **📝 TODO — Validación**
> Por cada uso relevante, indicar **cómo** se comprobó la veracidad y **dónde** se aplicó. Ejemplo: “El divisor de tensión sugerido por la IA se verificó con multímetro (3.33 V) y se contrastó con el datasheet del ESP32”.

---

## 5. Declaración jurada del equipo

> **📝 TODO — Redactar y firmar**
> Texto sugerido:
>
> “Declaramos que la información presentada en esta wiki es original del equipo, que las herramientas de IA listadas se usaron únicamente como apoyo y que todas sus salidas fueron verificadas por al menos un integrante antes de incorporarse a la solución. Los prompts y enlaces se documentan en la sección 3.”
>
> Firmas: *Nombre completo — fecha* (los tres integrantes).

---

## 6. Buenas prácticas de transparencia

- Declarar la IA **aunque el uso haya sido menor**.
- No ocultar errores corregidos: documentar qué sugirió la IA y por qué se descartó.
- No publicar credenciales, tokens ni datos personales en las transcripciones.
- Mantener la trazabilidad entre prompt, validación y aplicación.

---

## ✅ Checklist de cierre

- [ ] Tabla de herramientas completa y sin filas de ejemplo.
- [ ] Uso por integrante documentado.
- [ ] Al menos un prompt/enlace por herramienta usada.
- [ ] Método de validación con evidencia.
- [ ] Declaración firmada por los tres integrantes.

---
**Navegación:** [← 09 · Conclusiones y Retos](09-conclusiones) · [Inicio](Home) · [11 · Anexos y Referencias →](11-anexos)
