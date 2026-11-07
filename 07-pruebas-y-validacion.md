# 07 ◈ Pruebas y Validación

## Configuración del banco de pruebas

Se propone emplear un recipiente graduado para variar el nivel del agua, una fuente de luz para variar la lectura del sensor y cambios controlados de temperatura y humedad. La fotografía y los detalles de la configuración están pendientes.

## Matriz de casos de prueba

| Caso | Condición | Resultado esperado | Estado |
| --- | --- | --- | --- |
| QA-01 | Nivel por debajo del umbral crítico | Activación de LED rojo y buzzer | Pendiente de verificación |
| QA-02 | Nivel estable y aumento de temperatura y luz | Alerta preventiva | Pendiente de verificación |
| QA-03 | Interrupción de acceso a la nube | Operación local y almacenamiento en SQLite | Pendiente de verificación |
| QA-04 | Orden de silencio remoto | Desactivación del buzzer | Pendiente de verificación |

## Autoevaluación del protocolo

La ejecución, los resultados y la confiabilidad del protocolo están pendientes de documentar. Las pruebas de laboratorio propuestas no sustituyen la evaluación en campo de viento, suciedad, condiciones meteorológicas, conectividad y autonomía energética.

[← 06. Módulo de IA](06-modulo-ia) · [08. Resultados y Video →](08-resultados-y-analisis)
