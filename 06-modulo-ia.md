# 06 · Módulo de IA

**Integración del módulo de IA generativa del WMS: pipeline de extracción desde SQLite, ingeniería de prompts hidrometeorológicos, detección de anomalías y soporte a la decisión para autoridades locales.**

![Módulo Wiki 06/11](https://img.shields.io/badge/Módulo%20Wiki-06%2F11-0ea5e9?style=for-the-badge)
![Dominio: AI & Data Analytics](https://img.shields.io/badge/Dominio-AI%20%26%20Data%20Analytics-6366f1?style=for-the-badge)

> **Alcance del módulo:** Esta página documenta la **arquitectura del software analítico integrado** dentro del Gateway del WMS. La declaración académica sobre el uso de herramientas de IA durante el desarrollo del proyecto se encuentra en [10 · Declaración de IA](10-Declaracion-de-IA).

---

## Objetivo de la Integración

El valor operativo del WMS no radica únicamente en el monitoreo instantáneo en el borde, sino en su capacidad de **anticipación**. Mientras el nodo `ESP32` protege el reservorio en tiempo real mediante la regla determinista `80/20`, la capa de IA en la `Raspberry Pi 4` analiza ventanas históricas multivariables (nivel de agua, radiación relativa, temperatura, humedad y presión barométrica) para identificar patrones complejos antes de que ocurra el desabastecimiento:

*   **Evaporación térmica/radiativa acelerada:** Descenso progresivo del nivel acompañado de picos de radiación solar, aumento térmico y caída de humedad relativa (dinámica asociada al modelo de Rohwer/Dalton).
*   **Anomalías físicas o extracción atípica:** Caídas abruptas de nivel en horario nocturno o sin forzamiento radiativo que sugieren fugas en la red o captación no autorizada.
*   **Soporte a la decisión institucional:** Traducción de métricas físicas a recomendaciones operativas claras para la **Alcaldía** y la **CAR** (alertas tempranas y fases de racionamiento preventivo).

---

## Arquitectura del Pipeline de Datos e Inferencia

El módulo de IA opera como un proceso desacoplado en el Gateway (`Raspberry Pi 4`), consumiendo directamente la base de datos local `SQLite` para no sobrecargar al microcontrolador `ESP32`.

```mermaid
flowchart LR
    DB[("🗄️ SQLite Local\n(wms_telemetry.db)")]
    AGG["⚙️ Agregador Python\n(Ventana 24h + Deltas)"]
    LLM["🧠 Google Gemini API\n(Structured JSON Output)"]
    MQTT["📡 Broker Mosquitto\n(wms/sabana/nodo1/ia)"]
    DASH["📊 Dashboard Autoridades\n(Alcaldía / CAR)"]

    DB -->|Consulta series históricas| AGG
    AGG -->|Payload compacto + gradientes| LLM
    LLM -->|JSON estricto validado| MQTT
    MQTT --> DASH
    LLM -.->|Fallback determinista si no hay WAN| DASH
```

1. **Extracción de series temporales:** Un *worker* en Python consulta las lecturas consolidadas de las últimas 24 horas almacenadas en `wms_telemetry.db` (`SQLite`).
2. **Preprocesamiento y empaquetado:** Se calculan variaciones horarias ($\Delta \text{Nivel}$, $\Delta \text{Temp}$) y se construye un payload JSON compacto con contexto geográfico (`Sabana Centro`, ~2.560 msnm).
3. **Inferencia con salida estructurada:** Se invoca la **API de Google Gemini** forzando respuesta en formato JSON estricto (`application/json`) para eliminar texto conversacional.
4. **Publicación y visualización:** El dictamen se publica en el tópico interno `wms/sabana/nodo1/ia` y se renderiza en el panel de gestión institucional. Si la conexión WAN cae, el sistema mantiene activas las alarmas autónomas del borde sin interrupción.

---

## Ingeniería de Prompts y Estructura del Payload

### Payload de Entrada hacia la API (Contexto Sabana Centro)

Las muestras mantienen exactamente el esquema de telemetría del Módulo 05, calibrado para condiciones barométricas reales de la Sabana (~754 hPa):

```json
{
  "nodo": "nodo1",
  "ubicacion": "Sabana Centro (2560 msnm)",
  "ventana": "ultimas_3h_criticas",
  "regla_borde": "80% Nivel / 20% Ambiente",
  "muestras": [
    { "ts": 1794225600, "nivel_pct": 74.1, "riesgo": 0.69, "luz_pct": 82, "temp_c": 23.1, "hum_pct": 62.0, "presion_hpa": 754.2 },
    { "ts": 1794229200, "nivel_pct": 72.4, "riesgo": 0.72, "luz_pct": 88, "temp_c": 24.3, "hum_pct": 58.1, "presion_hpa": 753.9 },
    { "ts": 1794232800, "nivel_pct": 70.2, "riesgo": 0.75, "luz_pct": 94, "temp_c": 25.1, "hum_pct": 54.5, "presion_hpa": 753.6 }
  ]
}
```

### System Prompt Hidrometeorológico

```text
Eres un Analista Hidrometeorológico experto que asiste a las autoridades de
Sabana Centro (Cundinamarca, ~2560 msnm). Recibes series temporales de un
nodo IoT (WMS) con nivel de agua (%), radiación relativa (%), temperatura (°C),
humedad relativa (%) y presión atmosférica (hPa).

Tu tarea:
1. Evaluar el riesgo hídrico combinando nivel físico y forzamiento ambiental
   (ej. descenso de nivel + radiación > 85% + caída de humedad = evaporación acelerada).
2. Discriminar entre pérdida por evaporación térmica y anomalía física/fuga
   (ej. descenso brusco sin radiación solar).
3. Emitir una acción operativa concreta para la Alcaldía Municipal o la CAR.

Responde ÚNICAMENTE con un objeto JSON válido que contenga exactamente las claves:
"estado", "tipo_anomalia", "motivo", "recomendacion_alcaldia".
No incluyas markdown ni texto adicional fuera del JSON.
```

> **Contrato de salida determinista:** Al restringir la respuesta a un esquema JSON cerrado, el backend en Python valida las claves mediante `json.loads()` antes de actualizar la interfaz, eliminando el riesgo de errores de parseo en tiempo de ejecución.

---

## Detección de Anomalías y Orquestación en el Gateway

### Respuesta Estructurada del Modelo

Ante la serie temporal anterior (descenso continuo de nivel acompañado de escalada radiativa y térmica), el módulo genera el siguiente dictamen operativo:

```json
{
  "estado": "Riesgo Alto",
  "tipo_anomalia": "EVAPORACION_ACELERADA",
  "motivo": "Descenso sostenido del 3.9% en nivel hídrico acoplado a incremento de radiación solar (94%) y caída de humedad relativa (54.5%).",
  "recomendacion_alcaldia": "Activar Fase 1 de racionamiento preventivo y restringir riego agrícola en horas de máxima insolación."
}
```

### Implementación del Servicio Analítico (`ia_analyst.py` en Raspberry Pi 4)

```python
import json
import sqlite3
from google import genai
from google.genai import types

def analizar_ventana_hidrica(db_path: str = "wms_telemetry.db") -> dict:
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()
    rows = cursor.execute("""
        SELECT ts, nivel_pct, riesgo, luz_pct, temp_c, hum_pct, presion_hpa
        FROM lecturas ORDER BY ts DESC LIMIT 12
    """).fetchall()
    conn.close()

    payload = {
        "nodo": "nodo1",
        "ubicacion": "Sabana Centro (2560 msnm)",
        "muestras": [
            {
                "ts": r[0], "nivel_pct": r[1], "riesgo": r[2],
                "luz_pct": r[3], "temp_c": r[4], "hum_pct": r[5], "presion_hpa": r[6]
            } for r in reversed(rows)
        ]
    }

    client = genai.Client()
    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents=json.dumps(payload),
        config=types.GenerateContentConfig(
            system_instruction="Analista Hidrometeorológico Sabana Centro. Responde solo JSON estricto.",
            response_mime_type="application/json",
            temperature=0.2
        )
    )
    return json.loads(response.text)
```

---

**Navegación:** [← 05 · Software y Red (MQTT)](05-Software-y-Red) | [07 · Pruebas y Validación →](07-Pruebas-y-Validacion)