# Proyecto Final RappiPlus: De datos a decisiones de negocio

> **Estado del portafolio:** Borrador en construcción para revisión y retroalimentación de *coaching*.

## 1. De qué trata el proyecto
Evaluación integral del desempeño del servicio **RappiPlus** para apoyar decisiones de negocio basadas en datos, respondiendo preguntas clave sobre confiabilidad de los datos, rentabilidad, embudo de conversión (*funnel*), retención por cohortes, impacto de cambios en la interfaz de *checkout* (prueba A/B) y comunicación de resultados[cite: 4].

## 2. Mi contribución personal
* Realicé la limpieza, validación de calidad y preparación de los datasets de pedidos (`orders`), catálogo (`catalog`) y gasto en marketing (`marketing`) en Python[cite: 4].
* Calculé métricas de rentabilidad (*revenue*, costo, inversión en marketing y *profit*) y comportamiento de ventas (ticket promedio, unidades por orden, producto más vendido y gasto por canal)[cite: 4].
* Consulté las tablas de eventos y actividad de usuarios mediante SQL (`PostgreSQL` / `SQLAlchemy`) para construir el *funnel* de conversión y la retención semanal por cohortes[cite: 4].
* Apliqué una prueba Z de dos proporciones en Python para evaluar el experimento A/B del *checkout* (`experiment_checkout_ui.csv`)[cite: 4].
* Desarrollé el dashboard en Power BI para comunicar los resultados[cite: 4].

## 3. Habilidades y herramientas utilizadas
* **Python:** `pandas`, `numpy`, `statsmodels` (`proportions_ztest`)[cite: 4].
* **SQL:** consultas analíticas, CTEs, funciones ventana (`LAG`) y cohortes sobre `events`, `users` y `user_activity`[cite: 4].
* **Estadística:** prueba Z de proporciones para evaluación de impacto en conversión[cite: 4].
* **Visualización / BI:** Power BI (`.pbix`) y narrativa orientada a negocio[cite: 4].

## 4. Resultado y entregables
* **Notebook documentado** con el paso a paso técnico, consultas SQL, análisis estadístico y conclusiones[cite: 4].
* **Dashboard en Power BI (`Proyecto_Final.pbix`)** en Google Drive *(pendiente exportar/añadir capturas de pantalla directamente en este repositorio y actualizar los CSV limpios tras revisión)*[cite: 4].

## 5. Evidencia concreta
* **Notebook en este repositorio:** `S12 Estudiante_Proyecto_Final.ipynb`[cite: 4]
* **Dashboard en Google Drive:** https://drive.google.com/file/d/1M7ObJ6PYiP2CZyQBF8_opEifKqL5bERi/view?usp=sharing[cite: 4]
