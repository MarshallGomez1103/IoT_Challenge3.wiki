# 09 · Modelo de Negocio y Escalabilidad

![Módulo 09/12](https://img.shields.io/badge/Módulo%20Wiki-09%2F12-0ea5e9?style=for-the-badge)
![Dominio: Negocio y Sostenibilidad](https://img.shields.io/badge/Dominio-Negocio%20y%20Sostenibilidad-6366f1?style=for-the-badge)

**Propósito:** formalizar la viabilidad económica, el modelo de negocio Business-to-Government (B2G), la estructura detallada de costos (CAPEX y OPEX), los esquemas de monetización y la proyección de escalabilidad industrial de WMS para la gestión sostenible del recurso hídrico en Sabana Centro.

---

## 1. Contexto institucional y oportunidad de mercado B2G

El Fenómeno de El Niño 2026 evidenció una vulnerabilidad crítica en la Sabana Centro de Cundinamarca: más de **20 municipios en riesgo extremo de desabastecimiento** y **16 escenarios de riesgo hídrico severo** identificados por la CAR y el Ministerio de Ambiente. A pesar de la urgencia climática, las autoridades territoriales y los acueductos veredales enfrentan una barrera insalvable:

* **Brecha presupuestal de instrumentación:** Las estaciones hidrometeorológicas comerciales de grado científico (Campbell Scientific, OTT HydroMet, Vaisala) oscilan entre **15 000 y 35 000 USD** por punto de medición. Este costo resulta prohibitivo para presupuestos de municipios de categorías 4 a 6 y juntas de acción comunal (JAC) que administran acueductos rurales.
* **Propuesta de valor de WMS:** Proporcionar una red telemétrica densa, autónoma y resiliente basada en componentes COTS acoplados a una arquitectura de borde (ESP32) y gateway perimetral (Raspberry Pi 5), integrando algoritmos de riesgo multiplicativo ([OMS PSA / IEC-ISO 31010](03-solucion-y-arquitectura)) e inteligencia artificial predictiva a una **fracción inferior al 5 % del costo tradicional**.

```mermaid
flowchart LR
    A["Crisis Hídrica\nSabana Centro"] --> B["Estaciones Tradicionales\n> $15.000 USD (Inaccesibles)"]
    A --> C["WMS B2G Solution\n< $150 USD / Celda Base"]
    C --> D["Cobertura Densa Multi-Punto\nAlcaldías + CAR + Veredas"]
```

---

## 2. Estructura de costos del prototipo (CAPEX base)

La lista de materiales (BOM) del prototipo funcional universitario utiliza componentes electrónicos comerciales de alta disponibilidad en el mercado nacional:

### 2.1 Desglose de materiales por nodo y gateway

| Subsistema / Componente | Función en WMS | Costo Unitario (COP) | Costo Unitario (USD) | Fuente / Proveedor |
| :--- | :--- | :---: | :---: | :--- |
| **NodeMCU ESP32 (30 pines)** | Procesamiento de borde, servidor web y WiFi | $28 000 | $7.00 | Mercado local COTS |
| **Sensor ultrasónico HC-SR04** | Medición de nivel (tiempo de vuelo 40 kHz) | $9 500 | $2.38 | Mercado local COTS |
| **Sensor de clima DHT11** | Temperatura y humedad relativa | $8 000 | $2.00 | Mercado local COTS |
| **Sensor barométrico BMP180** | Presión atmosférica vía bus I²C | $12 000 | $3.00 | Mercado local COTS |
| **Fotoresistencia LDR + R 10 kΩ** | Proxy de radiación solar (divisor de tensión) | $2 000 | $0.50 | Mercado local COTS |
| **Pantalla LCD 16×2 + Módulo I²C** | Visualización local *in situ* | $18 500 | $4.63 | Mercado local COTS |
| **Actuadores (Buzzer + LED RGB + Push)** | Alarmas sonora, lumínica y botón ACK | $6 000 | $1.50 | Mercado local COTS |
| **Cables, protoboard y divisores** | Interconexión y acondicionamiento 5 V a 3.3 V | $15 000 | $3.75 | Ferretería electrónica |
| **Carcasa / Envolvente impresa en 3D** | Protección mecánica (material PLA/PETG) | $35 000 | $8.75 | Fabricación digital |
| **Fuente de alimentación 5 V / 2 A** | Adaptador de pared AC/DC | $15 000 | $3.75 | Mercado local COTS |
| **Subtotal por Nodo de Borde (ESP32)** | **Hardware de campo individual** | **$149 000** | **$37.25** | — |
| **Gateway Raspberry Pi 5 (4 GB)** | Broker Mosquitto + SQLite + Ingesta IA | $360 000 | $90.00 | Distribuidor oficial |
| **Fuente oficial RPi 27 W + MicroSD 32 GB** | Alimentación estable y almacenamiento local | $75 000 | $18.75 | Distribuidor oficial |
| **Subtotal Gateway Perimetral** | **Compartido (hasta 10 nodos en cluster)** | **$435 000** | **$108.75** | — |

> [!NOTE]
> **Costo de Celda Base (1 Gateway + 1 Nodo de Borde):** **$584 000 COP** (~$146.00 USD).  
> Cuando el gateway atiende un clúster local de 5 tanques de una vereda, el costo promedio por punto de monitoreo desciende a **$236 000 COP** (~$59.00 USD).

---

## 3. Matriz de escalabilidad: del prototipo a la versión industrial

Para desplegar WMS en condiciones reales de intemperie y garantizar años de vida útil en reservorios y tanques de almacenamiento, se proyecta la transición hacia componentes industriales certificados:

| Subsistema | Prototipo Actual (Académico) | Versión Industrial Escalada | Justificación de Ingeniería |
| :--- | :--- | :--- | :--- |
| **Procesador de Borde** | NodeMCU ESP32 (DevKit) | ESP32-WROOM-32E montado en PCB custom | Mayor estabilidad térmica (-40 a +85 °C) y memoria blindada. |
| **Sensor de Nivel** | `HC-SR04` estándar | **`JSN-SR04T` (IP67)** o Radar 60 GHz | Transductor sellado contra humedad, condensación y salpicaduras. |
| **Sensor Climático** | `DHT11` | **`SHT31` / `BME280`** con filtro sinterizado | Precisión de ±2 % HR, respuesta rápida y resistencia a corrosión. |
| **Conectividad de Red** | Wi-Fi 802.11 b/g/n (Gateway local) | **LoRaWAN (915 MHz)** o **NB-IoT / LTE-M** | Cobertura de 5–15 km en topografía montañosa sin depender de WLAN. |
| **Fuente Energética** | Adaptador AC 5 V DC de red | **Panel Solar 10 W + Batería LiFePO4 (BMS)** | Autonomía 24/7 en reservorios rurales sin acceso a la red eléctrica. |
| **Envolvente** | Impresión 3D abierta | **Gabinete ABS ignífugo con sello IP67** | Protección total contra ingreso de polvo, chorros de agua y rayos UV. |
| **Costo Industrial Estimado** | ~37 USD (Nodo base) | **~125 – 145 USD (Nodo IP67 autónomo)** | Costo competitivo frente a soluciones importadas de miles de dólares. |

---

## 4. Business Model Canvas (B2G / Utilities)

El modelo de sostenibilidad financiera se estructura para interactuar con la administración pública, operadoras de agua y banca de desarrollo:

| Bloque Canvas | Definición para WMS en Sabana Centro |
| :--- | :--- |
| **Socios Clave** | • Alcaldías municipales (Secretarías de Ambiente, Desarrollo Rural y Gestión del Riesgo).<br>• CAR Cundinamarca y Unidad Nacional para la Gestión del Riesgo de Desastres (UNGRD).<br>• Juntas Administradoras de Acueductos Veredales y Comunitarios.<br>• Fabricantes locales de carcasas plásticas y distribuidores autorizados de semiconductores. |
| **Actividades Clave** | • Ensamble, calibración hidrométrica y control de calidad de nodos sensoriales.<br>• Instalación en campo e integración de radiofrecuencia (LoRaWAN/WiFi).<br>• Mantenimiento del pipeline de persistencia (SQLite/Mosquitto) y analítica de IA en la nube.<br>• Capacitación operativa y soporte técnico a fontaneros y funcionarios municipales. |
| **Recursos Clave** | • Algoritmo de ponderación y fusión de riesgo ([OMS PSA / IEC-ISO 31010 + FAO-56](03-solucion-y-arquitectura)).<br>• Diseños de esquemáticos, firmware modular y gemelo digital interactivo.<br>• Banco de calibración ultrasónica e históricos agroclimáticos de Sabana Centro. |
| **Propuesta de Valor** | • **Observación en tiempo real:** Diagnóstico hídrico segundo a segundo sin rondas manuales.<br>• **Mitigación de falsas alarmas:** Algoritmo multiplicativo que no alarma con tanque lleno.<br>• **Resiliencia extrema (*Offline-First*):** Alarmas y registro local sin internet.<br>• **Ahorro masivo:** Hasta 90 % de reducción en CAPEX frente a estaciones comerciales. |
| **Relaciones con Clientes** | • Acompañamiento técnico directo y acuerdos de nivel de servicio (SLA 99.5 %).<br>• Tableros multi-entidad con vistas personalizadas para la comunidad y para la autoridad. |
| **Canales de Distribución** | • Procesos de contratación pública estatal (SECOP II) mediante pliegos de innovación pública.<br>• Convenios interadministrativos entre universidades, CAR y municipios.<br>• Presentación directa en comités de gestión del riesgo y mesas técnicas del agua. |
| **Segmentos de Clientes** | 1. **Alcaldías de Sabana Centro:** Chía, Cajicá, Cota, Zipaquirá, Sopó, Cogua, Tabio, Tenjo, Nemocón, Tocancipá, Gachancipá.<br>2. **Autoridad ambiental:** Corporación Autónoma Regional de Cundinamarca (CAR).<br>3. **Acueductos comunitarios veredales:** Más de 120 juntas de agua registradas en la región. |
| **Estructura de Costos** | • Adquisición de componentes electrónicos (BOM).<br>• Costos de ensamble, calibración y mano de obra técnica.<br>• Servidores cloud, broker MQTT y consumo de API de Inteligencia Artificial.<br>• Logística de transporte y brigadas de mantenimiento en terreno. |
| **Fuentes de Ingresos** | • **Venta e instalación inicial de hardware:** Margen comercial del 35–45 %.<br>• **Suscripción SaaS (Software as a Service):** Tarifa mensual/anual por nodo activo para soporte cloud, analítica de IA y reportes regulatorios.<br>• **Contratos de mantenimiento y calibración preventiva anual:** Verificación de sensores y baterías. |

---

## 5. Esquema de monetización y modelos contractuales

Para facilitar la adopción por parte de entidades estatales con diferentes esquemas de contratación, WMS contempla tres modalidades de adquisición:

```mermaid
flowchart TD
    M["Modalidades de Adquisición WMS"] --> M1["1. Venta + Licencia SaaS\n(CAPEX Tradicional)"]
    M --> M2["2. Hardware as a Service (HaaS)\n(OPEX Mensual)"]
    M --> M3["3. Convenio Piloto de I+D\n(Fase de Prueba)"]

    M1 --> D1["Municipio adquiere equipos;\npaga mantenimiento anual"]
    M2 --> D2["Canon mensual todo incluido;\nreposición garantizada"]
    M3 --> D3["Subvención de regalías / CAR\npara despliegue subregional"]
```

### Modalidad 1: Venta directa + Licencia de soporte (CAPEX)
* **Venta del kit de celda:** El municipio adquiere el equipamiento mediante licitación pública (nodo industrial + gateway + montaje solar).
* **Tarifa de soporte y plataforma (SaaS):** Cuota anual por nodo ($120 000 COP / año, ~$30 USD) que cubre la orquestación en la nube, consumo de modelos de IA, copias de seguridad de datos históricos y actualización de firmware vía OTA.

### Modalidad 2: Hardware como Servicio (HaaS / OPEX puro)
* Ideal para alcaldías que no desean asumir activos fijos ni costos de depreciación.
* Se cobra un canon mensual por punto de monitoreo activo (**$45 000 COP / mes**, ~$11.25 USD por nodo).
* Incluye instalación, conectividad LoRaWAN/celular, plataforma web, alarmas SMS/MQTT y reemplazo inmediato del hardware ante vandalismo, descargas atmosféricas o averías.

---

## 6. Proyección financiera a 3 años para Sabana Centro

Se simula un plan de despliegue subregional progresivo en tres fases para los 11 municipios de Sabana Centro:

| Fase de Despliegue | Alcance Territorial | Nodos Desplegados | Inversión Estimada (COP) | Ingresos Anuales Proyectados | Impacto Poblacional |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Fase 1: Piloto (Año 1)** | Chía y Cajicá (tanques principales y 4 veredas críticas) | 12 nodos (3 gateways) | $6 800 000 | $14 500 000 | ~45 000 hab. |
| **Fase 2: Consolidación (Año 2)** | Expansión a Zipaquirá, Sopó, Cota y Tabio | 48 nodos (12 gateways) | $26 500 000 | $58 000 000 | ~180 000 hab. |
| **Fase 3: Cobertura Regional (Año 3)** | Cobertura integral de los 11 municipios de Sabana Centro | 120 nodos (25 gateways) | $64 000 000 | $142 000 000 | +500 000 hab. |

### Justificación de Costo-Beneficio para el Estado
* **Ahorro en viajes de carrotanques:** El suministro de agua mediante carrotanques durante contingencias cuesta a los municipios entre **$600 000 y $1 200 000 COP por viaje**. Detectar a tiempo la disminución acelerada de un tanque comunitario y activar maniobras de racionamiento preventivo evita el despacho innecesario de 3 a 5 viajes mensuales por vereda, amortizando el costo total del nodo WMS en menos de **dos meses de operación**.
* **Protección ante sanciones ambientales:** La CAR impone severas sanciones pecuniarias a los operadores por no reportar el índice de estrés hídrico o por sobreexplotación descontrolada de concesiones de agua. WMS automatiza el registro con trazabilidad criptográfica y persistencia SQLite inalterable.

---

## 7. Hoja de ruta de transferencia tecnológica (Roadmap)

```mermaid
flowchart LR
    F1["<b>2026-Q4 · TRL 4</b><br>Prototipo funcional COTS<br>Calibración y Wiki WMS"]
    F2["<b>2027-Q1 · TRL 5</b><br>Piloto Campus Unisabana<br>Gabinete IP67 y solar"]
    F3["<b>2027-Q2 · TRL 6</b><br>Piloto B2G Chía / CAR<br>Transición a LoRaWAN"]
    F4["<b>2027-Q3 · TRL 7</b><br>Licitación SECOP II<br>Despliegue regional 30 nodos"]

    F1 --> F2 --> F3 --> F4
```

---
**Navegación:** [← 08 · Resultados y Análisis](08-resultados-y-analisis) · [Inicio](Home) · [10 · Conclusiones y Retos →](10-conclusiones)
