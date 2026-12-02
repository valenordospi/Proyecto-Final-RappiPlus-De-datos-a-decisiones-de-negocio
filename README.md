# 🚀 Proyecto RappiPlus: De Datos a Decisiones de Negocio

## 🎯 Objetivo
Evaluar el desempeño del servicio de suscripción **RappiPlus** de forma integral para responder preguntas clave del negocio: confiabilidad de los datos, rentabilidad financiera, puntos de fuga en el embudo de compra, retención semanal por cohortes e impacto de cambios en la interfaz de *checkout*[cite: 8].

## 🛠️ Herramientas y Metodología
* **Python (`pandas`, `numpy`):** auditoría de calidad de datos, limpieza de nulos/inconsistencias, cruce con catálogo de costos e inversión en marketing, y cálculo de KPIs financieros (`orders_clean.csv`: 24,710 registros válidos)[cite: 8].
* **SQL (PostgreSQL, CTEs, Window Functions):** construcción del embudo secuencial (`first_visit` → `select_item` → `add_to_cart` → `begin_checkout` → `add_payment_info` → `purchase`) y análisis de retención semanal por cohorte de registro[cite: 8].
* **Estadística (Prueba Z de proporciones):** evaluación de experimento A/B (`experiment_checkout_ui.csv`, $\alpha = 0.05$) para medir si la nueva UI del *checkout* modifica la tasa de conversión[cite: 8].
* **Power BI:** diseño de reporte de dos vistas (**Overview Ejecutivo** con métricas YTD y **Desglose Operativo** con *drill-through* y formato condicional por *profit*)[cite: 8, 9, 10].

## 🔍 Análisis Realizado
1. **Calidad y Rentabilidad:** depuración de datos crudos y cálculo de ingresos, costos de producto, gasto de marketing, *profit*, ticket promedio ($385.87) y promedio de unidades por orden (1.51)[cite: 8].
2. **Funnel de Conversión:** medición de usuarios únicos por etapa y tasas de conversión paso a paso para ubicar dónde se pierde mayor volumen[cite: 8].
3. **Retención por Cohortes:** segmentación por mes de registro y ventanas de actividad (`activo = 1` en días 1–7, 8–14 y 15–21)[cite: 8].
4. **Test A/B:** contraste estadístico entre grupos *control* y *tratamiento* sobre la variable `convirtio`[cite: 8].
5. **Visualización BI:** tablero ejecutivo para seguimiento de ingresos, *profit*, YTD, categorías y detalle por producto[cite: 8, 9, 10].

## 📈 Hallazgos Principales
* **Mayor fricción en el *funnel*:** La caída más marcada entre pasos consecutivos se da entre `begin_checkout` y `add_payment_info` (86.71% de conversión), mientras que de `add_payment_info` a `purchase` la conversión alcanza el 99.84%[cite: 8].
* **Retención estable:** Las cohortes mensuales de 2025 muestran una retención cercana al **41%–43%** en la primera semana tras el registro (por ejemplo, 42.84% en la cohorte de enero)[cite: 8].
* **Test A/B sin diferencia significativa:** La prueba Z arrojó un **p-valor de 0.416**, por lo que no se rechaza la hipótesis nula ($\alpha = 0.05$) y el cambio en la UI del *checkout* no evidencia una mejora estadísticamente significativa en conversión[cite: 8].
* **Categorías y productos clave:** En el tablero ejecutivo, **Electrónica** lidera los ingresos y el *profit* del periodo, mientras que productos como *Vacuum-Pro-Black* destacan por su alta rentabilidad frente a su costo[cite: 8, 9, 10].

## 💡 Recomendaciones de Negocio
1. **Reducir fricción al registrar el pago:** Revisar pasos, tiempos de carga o métodos disponibles entre `begin_checkout` y `add_payment_info`, donde se concentra la mayor pérdida de intención de compra[cite: 8].
2. **Iterar antes de escalar el cambio de UI:** Dado que el experimento A/B no mostró diferencia significativa ($p = 0.416$), evitar un despliegue total sin ajustes y probar hipótesis enfocadas en el paso de pago[cite: 8].
3. **Proteger stock y márgenes en categorías líderes:** Mantener disponibilidad y proyección de inventario en **Electrónica** y en productos de alto margen como *Vacuum-Pro-Black* para evitar quiebres de stock[cite: 8, 9, 10].
