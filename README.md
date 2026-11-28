# TF-HERRAMIENTAS-DE-IA
# Predicción de clientes de alto valor

Flujo en Google Colab para integrar datos transaccionales (CSV) y de fidelidad (SQL), explorar el comportamiento de los clientes de forma visual y entrenar un modelo de Random Forest para predecir la clase `alto_valor`.

## ¿Qué hace el proyecto?

- **Integra dos fuentes:** cruza `pedidos_inicial.csv` y `metricas_clientes.sql` (vía SQLite en memoria) por `cliente_id` hasta consolidar **500 registros** y **11 columnas** sin valores nulos en `/content/data/dataset_final.csv`.
- **Crea variables clave:** codifica `nivel_membresia` (`Bronce: 1`, `Plata: 2`, `Oro: 3`) y calcula `indice_compromiso` combinando frecuencia mensual, calificación promedio y días desde la última compra.
- **Explora visualmente:** genera un gráfico de dispersión en Matplotlib, un ranking interactivo del Top 25 en Bokeh y un tablero exploratorio con PyGWalker.
- **Entrena y evalúa el modelo:** divide los datos de forma estratificada (`75%` / `25%`) y entrena un `RandomForestClassifier` (100 árboles), logrando **0.9840 de exactitud** (`98.4%`) en el conjunto de prueba de 125 clientes.

## Estructura del repositorio

- `TRABAJO_FINAL_hERRAMIENTAS_DE_LA_IA.ipynb` : pipeline completo paso a paso.
- `data/pedidos_inicial.csv` y `data/metricas_clientes.sql`: fuentes de entrada (y `dataset_final.csv` al ejecutar).
- **Wiki del repositorio:** informe detallado con marco teórico, descripción del dataset, pasos, visualizaciones, conclusiones y bibliografía.
- **Presentación (`TF herramientas IA.pptx`):** diapositivas con el flujo y los resultados del modelo.

## Cómo ejecutarlo en Google Colab

1. Sube `pedidos_inicial.csv` y `metricas_clientes.sql` a `/content/data` (o a `/content`).
2. Abre el notebook en Google Colab y ejecuta las celdas en orden.
3. Revisa `dataset_final.csv`, los gráficos generados y el reporte de clasificación al final.
