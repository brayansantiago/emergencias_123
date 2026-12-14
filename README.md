# Procesamiento y visualización de emergencias Línea 123 – Bogotá (24 meses)

Este repositorio reúne el desarrollo para procesar y analizar 24 meses de registros históricos de llamadas de urgencias y emergencias en salud de la Línea 123 de Bogotá, obtenidos desde el portal de Datos Abiertos de Bogotá. El cuaderno principal abarca la descarga de los datos, su transformación en PySpark sobre las zonas Raw, Processed y Curated, y el tablero interactivo en Plotly.

## Integrantes

- Brayan Santiago Chaparro Ladino
- Sebastián Andrés González Mosquera
- Jorge Eduardo Diaz Leyton
- Jorge Ivan Figueroa Torres

## Estructura del repositorio

```text

├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── pipeline_end_to_end_123.ipynb
├── logs/
    └── pipeline_end_to_end_24m.log
├── documentacion/
    └── Marco_Procesamiento_Emergencias_123.pdf
```

> Los archivos de datos (`raw/`, `processed/` y `curated/`) no se suben al repositorio; el cuaderno los descarga y genera automáticamente en cada ejecución.

## Instrucciones de ejecución

### Google Colab
1. Abrir `notebooks/pipeline_end_to_end_123.ipynb` en Google Colab.
2. Ejecutar las celdas en orden desde la primera. La celda inicial instala las dependencias necesarias (`pyspark==3.5.4`, `delta-spark==3.2.0`, `plotly`, `ipywidgets`, entre otras).
3. Autorizar el montaje de Google Drive cuando Colab lo solicite; el cuaderno guarda los archivos descargados y respalda las zonas `processed` y `curated` en `/content/drive/MyDrive/BigData_Emergencias_123_Final`.
4. Al finalizar, usar los filtros de rango de fechas, localidad y tipo de emergencia para explorar las seis visualizaciones del tablero.

### Databricks
1. En Databricks, ir a **Workspace → Import** y cargar `notebooks/pipeline_end_to_end_123.ipynb`.
2. Abrir el cuaderno importado desde el listado del Workspace.
3. Hacer clic en **Run all** (el entorno Serverless se conecta de forma automática). El cuaderno detecta Databricks, crea el volumen `workspace.default.emergencias_123_final`, procesa los 24 meses y habilita los filtros en la barra superior.

## Decisiones técnicas y optimizaciones

- **Estructura modular y manejo de errores:** cada etapa (ingesta, promoción Raw → Processed y promoción Processed → Curated) está separada en funciones con bloques `try-except`, registro mediante `logging` y reintentos automáticos (`retry_on_failure`) ante fallos temporales de conexión.
- **Broadcast Join:** al cruzar los incidentes con la tabla de referencia de localidades de Bogotá (22 filas), se utiliza `F.broadcast(df_dim_loc)` para distribuir el catálogo en memoria y evitar un shuffle de toda la tabla de hechos, lo cual se verifica con `BroadcastHashJoin` en el plan físico.
- **Particionamiento:** `spark.sql.shuffle.partitions` se ajusta dinámicamente entre 2× y 3× los núcleos disponibles (6 en Colab y 12 en Databricks) en lugar de usar las 200 particiones por defecto. En almacenamiento, la zona `Processed` se particiona por `year` y `month` con `repartition("year", "month")` para escribir un archivo Parquet Snappy por mes.
- **Memoria y proyección de columnas:** se seleccionan únicamente las columnas requeridas en cada lectura. El DataFrame limpio reutilizado por las cuatro tablas analíticas se persiste con `StorageLevel.MEMORY_AND_DISK` y se libera al finalizar con `unpersist()`.
- **Formatos y portabilidad:** la zona `Processed` utiliza Parquet Snappy y la zona `Curated` almacena las cuatro vistas agregadas (`temporal`, `geografico`, `clasificacion` y `eficiencia`) en Delta Lake con verificación de reconciliación del 100%. El parseo de fechas usa `try_to_timestamp` y `try_cast` para mantener compatibilidad con el modo ANSI de Databricks sin descartar meses con formatos irregulares.

## Resultados de ejecución (24 meses: nov 2024 – oct 2026)

| Indicador | Google Colab | Databricks (Serverless / Photon) |
| :--- | :---: | :---: |
| Meses procesados | 24 | 24 |
| Registros crudos leídos | 243,924 | 243,924 |
| Registros limpios (Processed) | 243,063 | 243,063 |
| Reconciliación 4 tablas Delta (Curated) | 100% (243,063) | 100% (243,063) |
| Particiones shuffle configuradas | 6 | 12 |
| Tiempo zona Processed (Parquet) | 64.55 s | 28.93 s |
| Tiempo zona Curated (Delta Lake) | 71.03 s | 12.23 s |
| Uso de RAM del sistema | 29.4% | 54.8% |

## Evidencias de ejecución

1. [Evidencias en Google Colab](evidencias/colab.md)
2. [Evidencias completas en Databricks](evidencias/databricks.md)

### Validación en Databricks (24 meses, 4 tablas Delta `OK 100%`)
![Reconciliación y métricas en Databricks](evidencias/databricks/05_reconciliacion_y_metricas_databricks.png)
