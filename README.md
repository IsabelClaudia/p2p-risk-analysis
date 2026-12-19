# p2p-risk-analysis
Análisis de riesgo y señales de fraude en una plataforma Fintech P2P(Python)
# Riesgo y señales de fraude en una plataforma Fintech P2P

Proyecto aplicado realizado en TU Graz (Austria), 2025–2026, en el marco de los cursos de Business Intelligence y Data Strategies.

## Objetivo
Analizar el riesgo de una plataforma de préstamos P2P y buscar señales de fraude en sus transacciones.

## Datos
- 44.152 préstamos y 1,88 millones de registros de inversión.
- Los datos no se incluyen en este repositorio.
- Los identificadores de prestatarios venían enmascarados.

## Hallazgos principales
- Un solo perfil de prestatario concentra el 70% de los préstamos (HHI = 0,49).
- El 4,1% de los préstamos carece de documento, razón social y calificación.
- Desde mayo de 2018, la tasa mediana pasa de 7–8% a 14% en todas las calificaciones.
- El mercado secundario solo opera desde esa fecha, por lo que varias diferencias aparentes entre préstamos transados y no transados eran un efecto del período.
- Con datos enmascarados y sin etiquetas no se puede probar ni descartar fraude; sí se puede priorizar qué revisar.

## Herramientas
Python, pandas, seaborn, scikit-learn (Isolation Forest).

## Contenido
- `P2PProject.ipynb`: análisis completo.

## Autora
Claudia Aracena Gallardo · Ingeniería Civil Industrial, UTFSM
LinkedIn: [https://www.linkedin.com/in/claudia-aracena/]
