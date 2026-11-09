# 06 · Módulo de IA

![Módulo 06/11](https://img.shields.io/badge/Módulo%20Wiki-06%2F11-0ea5e9?style=for-the-badge)
![Dominio: AI & Data Analytics](https://img.shields.io/badge/Dominio-AI%20%26%20Data%20Analytics-6366f1?style=for-the-badge)

**Propósito:** documentar el módulo de Inteligencia Artificial del gateway: casos de uso, pipeline de datos, ingeniería de prompts, implementación, validación de salidas y limitaciones.

> **📍 Ubicación en la guía:** Enunciado §2 *Módulo de Inteligencia Artificial*.
>
> **Alcance:** esta página describe el **software analítico** del WMS. La declaración académica sobre el uso de herramientas de IA durante el desarrollo está en [10 · Declaración de IA](10-declaracion-ia).

---

## 1. Objetivo de la integración

El valor operativo del WMS no radica solo en el monitoreo instantáneo, sino en su capacidad de **anticipación**. Mientras el ESP32 protege el reservorio en tiempo real con la regla determinista 80/20, la capa de IA en la Raspberry Pi 5 analiza ventanas históricas multivariables (nivel, radiación relativa, temperatura, humedad y presión) para identificar patrones antes de que ocurra el desabastecimiento.

| Función exigida por el enunciado | Implementación WMS | Salida |
| :--- | :--- | :--- |
| **Predicción** | Tendencia de nivel a partir de la ventana histórica | Estado y motivo |
| **Detección de anomalías** | Contraste nivel vs. forzamiento radiativo/térmico | `tipo_anomalia` |
| **Recomendación** | Traducción a acción operativa para la autoridad | `recomendacion_alcaldia` |

### Fenómenos que el módulo debe distinguir

- **Evaporación térmica/radiativa acelerada:** descenso progresivo del nivel con picos de radiación, aumento térmico y caída de humedad (dinámica Rohwer/Dalton).
- **Anomalía física o extracción atípica:** caídas abruptas de nivel en horario nocturno o sin forzamiento radiativo (fugas o captación no autorizada).
- **Soporte a la decisión institucional:** recomendaciones claras para la **Alcaldía** y la **CAR**.

---

## 2. Arquitectura del pipeline de datos e inferencia

El módulo opera como un proceso desacoplado en el gateway, consumiendo directamente la base local para no sobrecargar al ESP32.

```mermaid
flowchart LR
    DB[("🗄️ SQLite local\n(wms_telemetry.db)")]
    AGG["⚙️ Agregador Python\n(ventana 24 h + deltas)"]
    LLM["🧠 Google Gemini API\n(salida JSON estructurada)"]
    MQTT["📡 Broker Mosquitto\n(wms/sabana/nodo1/ia)"]
    DASH["📊 Dashboard autoridades\n(Alcaldía / CAR)"]

    DB -->|Consulta series históricas| AGG
    AGG -->|Payload compacto + gradientes| LLM
    LLM -->|JSON estricto validado| MQTT
    MQTT --> DASH
    LLM -.->|Fallback determinista si no hay WAN| DASH
```

1. **Extracción de series temporales:** un *worker* en Python consulta las lecturas de las últimas 24 horas en `wms_telemetry.db`.
2. **Preprocesamiento y empaquetado:** calcula variaciones horarias ($\Delta$Nivel, $\Delta$Temp) y construye un payload compacto con contexto geográfico.
3. **Inferencia con salida estructurada:** invoca la **API de Google Gemini** forzando `application/json` para eliminar texto conversacional.
4. **Publicación y visualización:** publica el dictamen en `wms/sabana/nodo1/ia` y lo renderiza en el panel institucional. Si la WAN cae, las alarmas autónomas del borde siguen operando.

---

## 3. Contrato de datos de entrada

Las muestras mantienen el esquema de telemetría del [Módulo 05](05-software-y-red), calibrado para condiciones barométricas de Sabana Centro (~754 hPa):

```json
{
  "nodo": "nodo1",
  "ubicacion": "Sabana Centro (2560 msnm)",
  "ventana": "ultimas_24h",
  "regla_borde": "80% Nivel / 20% Ambiente",
  "muestras": [
    { "ts": 1794225600, "nivel_pct": 74.1, "riesgo": 0.69, "luz_pct": 82, "temp_c": 23.1, "hum_pct": 62.0, "presion_hpa": 754.2 },
    { "ts": 1794229200, "nivel_pct": 72.4, "riesgo": 0.72, "luz_pct": 88, "temp_c": 24.3, "hum_pct": 58.1, "presion_hpa": 753.9 },
    { "ts": 1794232800, "nivel_pct": 70.2, "riesgo": 0.75, "luz_pct": 94, "temp_c": 25.1, "hum_pct": 54.5, "presion_hpa": 753.6 }
  ]
}
```

| Campo | Obligatorio | Validación |
| :--- | :---: | :--- |
| `nivel_pct` | Sí | 0–100 |
| `riesgo` | Sí | 0.0–1.0 |
| `luz_pct` | Sí | 0–100 |
| `temp_c`, `hum_pct`, `presion_hpa` | Sí | Rangos del sensor |
| `ts` | Sí | Entero epoch UTC, ascendente |

---

## 4. Ingeniería de prompts

### 4.1 System prompt hidrometeorológico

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

### 4.2 Contrato de salida

```json
{
  "estado": "Riesgo Alto",
  "tipo_anomalia": "EVAPORACION_ACELERADA",
  "motivo": "Descenso sostenido del 3.9% en nivel hídrico acoplado a incremento de radiación solar (94%) y caída de humedad relativa (54.5%).",
  "recomendacion_alcaldia": "Activar Fase 1 de racionamiento preventivo y restringir riego agrícola en horas de máxima insolación."
}
```

| Clave | Tipo | Valores esperados |
| :--- | :--- | :--- |
| `estado` | string | `Normal`, `Riesgo Medio`, `Riesgo Alto`, `Crítico` |
| `tipo_anomalia` | string | `EVAPORACION_ACELERADA`, `FUGA_POSIBLE`, `EXTRACCION_ATIPICA`, `SIN_ANOMALIA` |
| `motivo` | string | Justificación con magnitudes |
| `recomendacion_alcaldia` | string | Acción operativa concreta |

> **Contrato determinista:** al restringir la respuesta a un esquema cerrado, el backend valida las claves con `json.loads()` antes de actualizar la interfaz, eliminando errores de parseo en tiempo de ejecución.

---

## 5. Implementación del servicio analítico (`ia_analyst.py`)

```python
import json
import sqlite3
import time
from google import genai
from google.genai import types

def analizar_ventana_hidrica(db_path: str = "wms_telemetry.db",
                             horas: int = 24) -> dict:
    conn = sqlite3.connect(db_path)
    cursor = conn.cursor()
    desde = int(time.time()) - horas * 3600
    rows = cursor.execute("""
        SELECT ts, nivel_pct, riesgo, luz_pct, temp_c, hum_pct, presion_hpa
        FROM lecturas
        WHERE ts >= ?
        ORDER BY ts ASC
    """, (desde,)).fetchall()
    conn.close()

    if not rows:
        return {"estado": "Sin datos", "tipo_anomalia": "SIN_ANOMALIA",
                "motivo": "No hay lecturas en la ventana solicitada.",
                "recomendacion_alcaldia": "Verificar conectividad del nodo."}

    payload = {
        "nodo": "nodo1",
        "ubicacion": "Sabana Centro (2560 msnm)",
        "ventana": f"ultimas_{horas}h",
        "regla_borde": "80% Nivel / 20% Ambiente",
        "muestras": [
            {
                "ts": r[0], "nivel_pct": r[1], "riesgo": r[2],
                "luz_pct": r[3], "temp_c": r[4], "hum_pct": r[5],
                "presion_hpa": r[6]
            } for r in rows
        ]
    }

    client = genai.Client()  # toma GEMINI_API_KEY del entorno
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

> **📝 TODO — Código**
> Publicar el archivo completo (con manejo de excepciones, reintentos y logging) en `/gateway/ia_analyst.py` y enlazarlo desde 11. No incluir la API key.

---

## 6. Validación de salidas y *fallback*

| Control | Método | Evidencia |
| :--- | :--- | :--- |
| **Esquema JSON** | `json.loads()` + verificación de las cuatro claves | Log de ejecución |
| **Coherencia numérica** | El motivo debe citar valores presentes en la ventana | Revisión manual |
| **Rango de estado** | Lista cerrada de valores permitidos | Prueba unitaria |
| **Sin WAN** | *Fallback* determinista con la última lectura local | Prueba QA |
| **Reproducibilidad** | `temperature = 0.2` y prompt versionado | Registro de versión |

> **📝 TODO — Evidencia de validación**
> Adjuntar 3 ejecuciones reales (entrada + salida) y una tabla de acierto/error contra revisión humana.

---

## 7. Limitaciones y consideraciones éticas

- La IA **no reemplaza** la alarma determinista del borde; es apoyo a la decisión.
- El modelo puede alucinar magnitudes: toda recomendación debe validarse contra los datos persistidos.
- No se envían datos personales a la API; solo variables ambientales.
- La salida debe presentarse como **recomendación**, no como orden vinculante.
- El uso de la API debe declararse en [10 · Declaración de IA](10-declaracion-ia).

---

## ✅ Checklist de cierre

- [ ] Código completo publicado y sin secretos.
- [ ] Consulta por ventana temporal (no `LIMIT` fijo).
- [ ] Tres ejecuciones de ejemplo documentadas.
- [ ] *Fallback* probado sin conexión.
- [ ] Declaración de IA enlazada.

---
**Navegación:** [← 05 · Software y Red](05-software-y-red) · [Inicio](Home) · [07 · Pruebas y Validación →](07-pruebas-y-validacion)
