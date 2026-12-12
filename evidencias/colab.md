# Evidencias de ejecución en Google Colab

Registro visual de la ejecución del cuaderno `notebooks/pipeline_end_to_end_123.ipynb` en **Google Colab** (Apache Spark 3.5.4 y Delta Lake 3.2.0) sobre los 24 meses de emergencias de la Línea 123 (243,924 registros crudos y 243,063 registros limpios).

[← Volver al README principal](../README.md)

## 1. Ingesta de 24 meses (Zona Raw)
![Ingesta Raw en Colab](colab/01_ingesta_raw_colab.png)

## 2. Limpieza y escritura Parquet particionado (Zona Processed)
![Promoción Raw a Processed en Colab](colab/02_processed_parquet_colab.png)

## 3. Reconciliación de tablas Delta Lake y métricas de ejecución (Zona Curated)
![Reconciliación Curated y resumen en Colab](colab/03_curated_y_resumen_colab.png)

## 4. Controles de filtrado interactivos y tarjetas KPI
![Filtros y tarjetas KPI en Colab](colab/04_filtros_y_kpis_colab.png)

## 5. Estructura de zonas en disco local y respaldo en Google Drive

En Google Colab, Spark escribe inicialmente `processed` y `curated` en el disco local temporal (`/content/BigData_Emergencias_123_Final`) para evitar bloqueos y latencia al escribir sobre Drive, y al finalizar sincroniza todas las zonas (`raw`, `processed`, `curated` y `resultados`) en `MyDrive/BigData_Emergencias_123_Final`.

![Estructura de zonas en Colab y Google Drive](colab/05_estructura_zonas_drive_colab.png)
