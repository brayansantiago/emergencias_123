# Evidencias de ejecución en Databricks

Validación del cuaderno `notebooks/pipeline_end_to_end_123.ipynb` sobre **Databricks Serverless (Spark 4.2.0 / Photon)** procesando los 24 meses completos de emergencias de la Línea 123 (243,924 registros crudos y 243,063 registros limpios).

[← Volver al README principal](../README.md)

## 1. Detección del entorno y cómputo Serverless
![Entorno Databricks](databricks/01_entorno_databricks.png)

## 2. Configuración de Spark y volumen en Unity Catalog
![Configuración de Spark en Databricks](databricks/02_config_spark_databricks.png)

## 3. Ingesta de 24 meses con recuperación automática ante fallos de red
![Ingesta con reintentos en Databricks](databricks/03_ingesta_reintentos_databricks.png)

## 4. Promoción Raw → Processed (Parquet particionado)
![Promoción Processed en Databricks](databricks/04_processed_parquet_databricks.png)

## 5. Reconciliación de tablas Delta y resumen de ejecución con Photon
![Reconciliación y métricas en Databricks](databricks/05_reconciliacion_y_metricas_databricks.png)

## 6. Tablero interactivo en Plotly (24 meses)

### Tarjetas KPI, serie temporal y mapa de calor
![KPIs, serie temporal y mapa de calor](databricks/06_dashboard_kpis_temporal_calor.jpg)

### Mapa por localidad y Top 12 tipos de emergencia
![Mapa por localidad y top 12 tipos de emergencia](databricks/07_dashboard_mapa_top12.jpg)

### Composición jerárquica y tiempos de respuesta por turno
![Sunburst jerárquico y tiempos de respuesta por turno](databricks/08_dashboard_sunburst_boxplot.png)
