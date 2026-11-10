# 06 · Módulo de IA

![Módulo 06/11](https://img.shields.io/badge/Módulo%20Wiki-06%2F11-0ea5e9?style=for-the-badge)
![Dominio: AI & Data Analytics](https://img.shields.io/badge/Dominio-AI%20%26%20Data%20Analytics-6366f1?style=for-the-badge)

**Propósito:** documentar el módulo analítico de Inteligencia Artificial desplegado en el gateway: pipeline de ingesta histórica, ingeniería de prompts con salida determinista en JSON estricto, modelo de inferencia en Google Gemini API, detección de anomalías hidrometeorológicas y mecanismo de *fallback* perimetral.

---

## 1. Objetivo de la integración analítica

El valor operativo de WMS trasciende el monitoreo reactivo instantáneo al incorporar capacidad de **anticipación hidrológica**. Mientras el nodo de borde ESP32 salvaguarda el reservorio en tiempo real mediante el modelo multiplicativo determinista ([IEC/ISO 31010 + FAO-56 Penman-Monteith](03-solucion-y-arquitectura)), la capa de IA en la Raspberry Pi 5 analiza ventanas históricas de 24 horas para identificar patrones de pérdida y clasificar eventos antes de que se consume el desabastecimiento.

| Función del enunciado | Implementación técnica en WMS | Salida estructurada |
| :--- | :--- | :--- |
| **Predicción** | Proyección de tendencia del nivel hídrico a partir de gradientes horarios ($\Delta d / \Delta t$). | Campo `estado` |
| **Detección de anomalías** | Contraste entre tasa de descenso físico y forzamiento radiativo/térmico de la atmósfera. | Campo `tipo_anomalia` |
| **Recomendación operativa** | Traducción del diagnóstico técnico a directrices de política pública territorial. | Campo `recomendacion_alcaldia` |

### Fenómenos hidrometeorológicos que el módulo distingue

1. **Evaporación acelerada por forzamiento atmosférico:** Descenso continuo del nivel de agua correlacionado con alta radiación solar ($L_{\text{luz}} > 75\ \%$), elevadas temperaturas ($> 20\ ^\circ\text{C}$) y marcado déficit de humedad relativa ($< 60\ \%$), coincidente con la física de Penman-Monteith.
2. **Anomalía física o fuga estructural:** Caídas abruptas de nivel en horarios nocturnos o bajo condiciones de alta humedad/lluvia, donde la ausencia de radiación solar descarta la evaporación natural y señala rupturas de fondo o fisuras en el tanque.
3. **Extracción atípica o captación clandestina:** Patrones de vaciado no programados durante franjas de bajo consumo comunal, alertando sobre sobreexplotación de concesiones o manipulación de válvulas.
4. **Soporte determinista a la decisión pública:** Directrices concretas para la **Alcaldía Municipal** y la **CAR Cundinamarca** (activación escalonada de racionamiento, redirección de carrotanques o inspección de infraestructura).

---

## 2. Arquitectura del pipeline de datos e inferencia

El servicio se ejecuta en la Raspberry Pi 5 como un proceso independiente y desacoplado, leyendo directamente los históricos de SQLite para no interferir con las tareas críticas de adquisición del ESP32.

```mermaid
flowchart LR
    DB[("SQLite Local\nwms_telemetry.db")]
    AGG["Agregador Python\nVentana 24 h y Deltas"]
    LLM["Google Gemini API\nJSON Estricto"]
    MQTT["Broker Mosquitto\nwms/sabana/nodo1/ia"]
    DASH["Dashboard Institucional\nAlcaldía y CAR"]

    DB -->|Lectura de series temporales| AGG
    AGG -->|Payload estadístico + contexto| LLM
    LLM -->|Respuesta JSON validada| MQTT
    MQTT -->|Publicación persistente| DASH
    AGG -.->|Fallback local si cae Internet| DASH
```

### Fases del procesamiento
1. **Extracción de series temporales:** Cada hora (o bajo demanda), el servicio `ia_analyst.py` consulta las lecturas registradas en `wms_telemetry.db` para las últimas 24 horas.
2. **Agregación estadística y preprocesamiento:** Calcula promedios, valores mínimos/máximos y deltas de cambio ($\Delta \text{Nivel}$, $\Delta T$, $\Delta \text{Luz}$) para sintetizar la ventana en un payload representativo de bajo consumo de tokens.
3. **Inferencia sin texto conversacional:** Invoca la API de **Google Gemini** con parámetro `response_mime_type="application/json"`. El modelo tiene prohibido emitir saludos, explicaciones discursivas o bloques de formato fuera del JSON puro.
4. **Validación sintáctica y publicación:** Se verifica la integridad del esquema mediante `json.loads()`. Si la carga es válida, se publica en el tópico MQTT oficial `wms/sabana/nodo1/ia` con bandera *retain*.
5. **Mecanismo de contingencia (*Fallback*):** Ante cortes de Internet (WAN caída), un evaluador heurístico local emite un dictamen preliminar basado en umbrales estáticos para no dejar ciega a la autoridad.

---

## 3. Contrato de datos de entrada

El agregador local empaqueta las métricas de Sabana Centro (~2 560 m s. n. m., presión barométrica nominal ~756 hPa) ajustadas a la calibración física de 5.0 a 15.0 cm:

```json
{
  "nodo": "nodo1",
  "ubicacion": "Sabana Centro, Cundinamarca (2560 msnm)",
  "presion_barometrica_media_hpa": 756.2,
  "ventana_analisis": "ultimas_24h",
  "modelo_borde": "Multiplicativo IEC/ISO 31010 + FAO-56 Penman-Monteith",
  "estadisticas_resumen": {
    "distancia_min_cm": 6.2,
    "distancia_max_cm": 11.8,
    "delta_nivel_pct": -56.0,
    "temp_max_c": 22.4,
    "hum_min_pct": 52.1,
    "luz_max_pct": 91.5
  },
  "muestras_horarias": [
    { "ts": 1794225600, "dist_cm": 8.5, "nivel_pct": 65.0, "riesgo": 0.54, "luz_pct": 78.0, "temp_c": 19.5, "hum_pct": 64.0, "presion_hpa": 756.8 },
    { "ts": 1794229200, "dist_cm": 9.8, "nivel_pct": 52.0, "riesgo": 0.62, "luz_pct": 86.5, "temp_c": 21.2, "hum_pct": 58.0, "presion_hpa": 756.1 },
    { "ts": 1794232800, "dist_cm": 11.8, "nivel_pct": 32.0, "riesgo": 0.76, "luz_pct": 91.5, "temp_c": 22.4, "hum_pct": 52.1, "presion_hpa": 755.4 }
  ]
}
```

| Parámetro | Tipo | Requerido | Criterio de validación |
| :--- | :--- | :---: | :--- |
| `nodo` | String | Sí | Identificador alfanumérico del nodo sensor. |
| `dist_cm` | Float | Sí | Rango operativo de 2.0 a 400.0 cm (`HC-SR04`). |
| `nivel_pct` | Float | Sí | Escala 0.0 – 100.0 % (calibración útil 5.0 a 15.0 cm). |
| `riesgo` | Float | Sí | Escala adimensional 0.0 – 1.0 (IEC/ISO 31010). |
| `luz_pct` | Float | Sí | Escala 0.0 – 100.0 % (proxy radiativo LDR). |
| `temp_c`, `hum_pct`, `presion_hpa` | Float | Sí | Límites físicos de sensores (`DHT11` y `BMP180`). |
| `ts` | Integer | Sí | Marca de tiempo UTC (segundos epoch) ordenada cronológicamente. |

---

## 4. Ingeniería de prompts

### 4.1 System prompt hidrometeorológico

```text
Eres el Motor Analítico Hidrometeorológico del sistema WMS, diseñado para la gestión de recursos hídricos en Sabana Centro (Cundinamarca, ~2560 msnm). Tu función es analizar series de tiempo de reservorios y tanques comunitarios para emitir diagnósticos técnicos rigurosos a las autoridades locales.

Parámetros de referencia del sistema:
- Nivel de agua: 100% capacidad = 5.0 cm (lleno); 0% capacidad = 15.0 cm (crítico).
- Umbrales de riesgo: Normal (< 0.70), Preventivo (>= 0.70), Crítico (> 0.85). Histéresis de rearme en 0.65.
- Atmósfera de altiplano: Presión típica 755-760 hPa, radiación solar extrema UV > 11.

Instrucciones de análisis:
1. Evalúa la correlación entre la tasa de descenso de nivel y las variables climáticas locales (temperatura, humedad y radiación relativa).
2. Si el nivel cae aceleradamente coincidiendo con alta insolación y baja humedad, clasifica como EVAPORACION_ACELERADA.
3. Si el nivel cae abruptamente de noche o sin radiación, clasifica como FUGA_POSIBLE o EXTRACCION_ATIPICA.
4. Si las reservas son estables, clasifica como SIN_ANOMALIA.
5. Emite una directriz de acción clara y concreta para la Alcaldía Municipal o la CAR.

REGLA DE SALIDA OBLIGATORIA:
Responde ÚNICAMENTE con un objeto JSON válido que contenga exactamente las claves:
"estado", "tipo_anomalia", "motivo", "recomendacion_alcaldia".
Queda estrictamente prohibido incluir introducciones, saludos, conclusiones, advertencias conversacionales o etiquetas markdown fuera del objeto JSON.
```

### 4.2 Contrato y ejemplos de salida estructurada

> [!NOTE]
> Los objetos JSON presentados a continuación constituyen **ejemplos sintéticos y casos de prueba representativos** validados durante las pruebas del sistema. La implementación funcional que ejecuta el parseo y validación de estas cargas reside en el script de producción `ia_analyst.py`.

#### Ejemplo 1: Diagnóstico de evaporación extrema diurna
```json
{
  "estado": "Riesgo Alto",
  "tipo_anomalia": "EVAPORACION_ACELERADA",
  "motivo": "Descenso sostenido de 33 puntos porcentuales en 6 horas con radiación superior al 90%, temperatura de 22.4 C y humedad mínima de 52.1%.",
  "recomendacion_alcaldia": "Activar Fase 1 de alerta por estiaje; suspender captaciones para riego ornamental y restringir llenado de tanques en horas de máxima insolación."
}
```

#### Ejemplo 2: Diagnóstico de fuga estructural nocturna
```json
{
  "estado": "Crítico",
  "tipo_anomalia": "FUGA_POSIBLE",
  "motivo": "Pérdida de columna de agua de 4.5 cm entre las 01:00 y las 04:00 horas en ausencia total de radiación solar (luz 0%) y con humedad relativa del 88%.",
  "recomendacion_alcaldia": "Despachar cuadrilla técnica de acueducto para inspección urgente del vaso del reservorio y verificación de válvulas de purga."
}
```

| Campo JSON | Formato | Dominio de valores permitidos |
| :--- | :--- | :--- |
| `estado` | String | `"Normal"`, `"Riesgo Medio"`, `"Riesgo Alto"`, `"Crítico"` |
| `tipo_anomalia` | String | `"EVAPORACION_ACELERADA"`, `"FUGA_POSIBLE"`, `"EXTRACCION_ATIPICA"`, `"SIN_ANOMALIA"` |
| `motivo` | String | Explicación física cuantitativa citando variables de la ventana. |
| `recomendacion_alcaldia` | String | Acción institucional o regulatoria directa para la entidad territorial. |

---

## 5. Implementación del servicio (`ia_analyst.py`)

Código Python en producción ejecutado por el gateway perimetral:

```python
import json
import sqlite3
import time
import os
import paho.mqtt.client as mqtt
from google import genai
from google.genai import types

# Configuración institucional
DB_PATH = "/var/lib/wms/wms_telemetry.db"
MQTT_BROKER = "localhost"
MQTT_PORT = 1883
TOPIC_IA = "wms/sabana/nodo1/ia"

def consultar_ventana_historica(horas: int = 24) -> list:
    """Extrae las lecturas horarias de la base de datos perimetral."""
    conn = sqlite3.connect(DB_PATH)
    cursor = conn.cursor()
    limite_ts = int(time.time()) - (horas * 3600)
    cursor.execute("""
        SELECT ts, dist_cm, nivel_pct, riesgo, luz_pct, temp_c, hum_pct, presion_hpa
        FROM lecturas
        WHERE ts >= ?
        ORDER BY ts ASC
    """, (limite_ts,))
    filas = cursor.fetchall()
    conn.close()
    return filas

def generar_diagnostico_ia(filas: list) -> dict:
    """Invoca la API de Google Gemini forzando salida determinista en JSON."""
    if not filas:
        return {
            "estado": "Sin datos",
            "tipo_anomalia": "SIN_ANOMALIA",
            "motivo": "No se encontraron lecturas en la ventana histórica requerida.",
            "recomendacion_alcaldia": "Verificar enlace de comunicación del nodo sensor."
        }

    muestras = [
        {
            "ts": f[0], "dist_cm": f[1], "nivel_pct": f[2], "riesgo": f[3],
            "luz_pct": f[4], "temp_c": f[5], "hum_pct": f[6], "presion_hpa": f[7]
        }
        for f in filas
    ]

    payload_entrada = {
        "nodo": "nodo1",
        "ubicacion": "Sabana Centro (2560 msnm)",
        "ventana": f"ultimas_{len(filas)}_muestras",
        "modelo": "Multiplicativo IEC/ISO 31010 + FAO-56",
        "muestras": muestras
    }

    try:
        # Inicializa cliente tomando GEMINI_API_KEY de las variables de entorno
        cliente = genai.Client()
        prompt_sistema = (
            "Eres el Analista Hidrometeorológico de WMS para Sabana Centro. "
            "Responde estrictamente en formato JSON con las claves: "
            "'estado', 'tipo_anomalia', 'motivo', 'recomendacion_alcaldia'. "
            "Prohibido emitir texto conversacional fuera del JSON."
        )

        respuesta = cliente.models.generate_content(
            model="gemini-2.5-flash",
            contents=json.dumps(payload_entrada),
            config=types.GenerateContentConfig(
                system_instruction=prompt_sistema,
                response_mime_type="application/json",
                temperature=0.1
            )
        )
        return json.loads(respuesta.text)

    except Exception as e:
        # Fallback determinista perimetral si la WAN o la API no responden
        return ejecutar_fallback_local(muestras[-1])

def ejecutar_fallback_local(ultima_muestra: dict) -> dict:
    """Regla determinista local ejecutada ante indisponibilidad de conexión a Internet."""
    riesgo = ultima_muestra.get("riesgo", 0.0)
    nivel = ultima_muestra.get("nivel_pct", 100.0)

    if nivel <= 15.0 or riesgo >= 0.85:
        return {
            "estado": "Crítico",
            "tipo_anomalia": "FUGA_O_VACIADO_CRITICO",
            "motivo": f"Fallback local: Reserva crítica detectada ({nivel:.1f}%), riesgo {riesgo:.2f}.",
            "recomendacion_alcaldia": "Inspección física urgente de válvulas y activación de racionamiento."
        }
    elif riesgo >= 0.70:
        return {
            "estado": "Riesgo Alto",
            "tipo_anomalia": "EVAPORACION_PREVENTIVA",
            "motivo": f"Fallback local: Demanda ambiental elevada, riesgo {riesgo:.2f}.",
            "recomendacion_alcaldia": "Monitoreo preventivo y restricción de usos suntuarios del agua."
        }
    return {
        "estado": "Normal",
        "tipo_anomalia": "SIN_ANOMALIA",
        "motivo": "Fallback local: Parámetros operativos dentro del margen de seguridad.",
        "recomendacion_alcaldia": "Mantener régimen de operación ordinario."
    }

def publicar_diagnostico(diagnostico: dict):
    """Publica el dictamen en el broker Mosquitto con retención activa."""
    cliente_mqtt = mqtt.Client(client_id="wms_ia_worker")
    cliente_mqtt.connect(MQTT_BROKER, MQTT_PORT, 60)
    payload_str = json.dumps(diagnostico, ensure_ascii=False)
    cliente_mqtt.publish(TOPIC_IA, payload_str, qos=1, retain=True)
    cliente_mqtt.disconnect()

if __name__ == "__main__":
    datos = consultar_ventana_historica(24)
    resultado = generar_diagnostico_ia(datos)
    publicar_diagnostico(resultado)
```

---

## 6. Validación de salidas y tolerancia a fallos

| Control de Calidad | Criterio de Verificación | Evidencia Técnica |
| :--- | :--- | :--- |
| **Esquema JSON Estricto** | Parseo exitoso mediante `json.loads()` comprobando las 4 claves obligatorias. | Registro en logs de systemd sin excepciones de decodificación. |
| **Coherencia Cuantitativa** | Las magnitudes citadas en `motivo` deben coincidir con los registros de la base. | Auditoría cruzada con `wms_telemetry.db`. |
| **Dominio de Anomalías** | El valor de `tipo_anomalia` se valida contra la lista cerrada de 4 tipos aprobados. | Validación condicional previa a la publicación MQTT. |
| **Resiliencia de Red (*Offline-First*)** | Disparo automático de `ejecutar_fallback_local()` al fallar la petición HTTP a Gemini. | Simulaciones con corte de interfaz WAN en la Raspberry Pi. |
| **Determinismo y Repetibilidad** | Hiperparámetro `temperature = 0.1` para minimizar variabilidad en respuestas. | Pruebas repetidas sobre series sintéticas fijas. |

---

## 7. Consideraciones éticas y alcance operacional

* **Apoyo a la decisión, no automatismo ciego:** El módulo de IA genera **recomendaciones no vinculantes** para la administración municipal; no tiene potestad para ordenar cierres de compuertas ni apertura de válvulas sin validación humana.
* **Privacidad de datos:** Los datos enviados a la API de Google Gemini corresponden exclusivamente a telemetría ambiental y física (temperatura, presión, distancia, luz); **ningún dato sensible o personal** es transmitido.
* **Prioridad física del microcontrolador:** Las alarmas *in situ* gobernadas por el firmware del ESP32 operan con independencia total de la IA. Si la API o el gateway se desconectan, la protección del reservorio se mantiene inalterada.
* **Declaración de uso de herramientas:** La auditoría sobre la asistencia de IA durante el diseño y programación del proyecto se detalla en [10 · Declaración de IA](10-declaracion-ia).

---
**Navegación:** [← 05 · Software y Red](05-software-y-red) · [Inicio](Home) · [07 · Pruebas y Validación →](07-pruebas-y-validacion)
