# Tendencias de videos de YouTube en México

Trabajo final de Fundamentos de Data Science de la Universidad Peruana de Ciencias Aplicadas. Ciclo 2026-02, sección 4878, Equipo de Trabajo 2, grupo 2.

## Objetivo

Aplicar CRISP-DM para analizar los registros históricos de YouTube en tendencia de México y aportar evidencia para seleccionar categorías y canales en pilotos de contenido. El ejercicio predictivo estima vistas acumuladas un día después de la primera captura, para videos con seguimiento disponible en la muestra.

## Integrantes

- Ángel David Cárdenas Cabrera · Ingeniería de datos.
- Paula Brenda Chavez Pino · Coordinación y análisis de datos.
- Yeissen Beckam Macalupu Marchan · Ciencia de datos y modelado.
- Elim Zabdi Quispe Valdez · Análisis de negocio y datos.

## Archivos

| Ruta | Contenido |
| --- | --- |
| [data/original](data/original) | CSV de México y JSON de categorías suministrados en el curso. |
| [data/preparada](data/preparada) | CSV limpio, con clave única de video y fecha. |
| [code](code) | Notebook de Python con el análisis completo y sus salidas. |
| [informe](informe) | Word editable, PDF de entrega y presentación ejecutiva. |
| [resultados](resultados) | Figuras, tablas de R1 a R9, bitácora, predicciones, métricas y resumen reproducible. |

El archivo original tiene 44.043 filas y 20 columnas. La base preparada tiene 39.885 apariciones de 33.512 videos, del 14/11/2017 al 14/06/2018. El estado es simulado y se utiliza únicamente en el ejercicio descriptivo R7. Los contadores son acumulados.

## Reproducción

1. Use Python 3.12. En la raíz del proyecto ejecute `python -m pip install -r requirements.txt`.
2. Abra `code/upc-2026-02-4878-2-tf.ipynb` en Jupyter o VS Code con el entorno anterior. Las rutas parten de la carpeta `code`. Si el entorno ejecuta el notebook desde la raíz del proyecto, cambie `ruta_proyecto` de `"../"` a `"./"` en la celda de carga.
3. Ejecute todas las celdas en orden. Se regeneran la base preparada, las figuras y las tablas.

## Resultados principales

- Entretenimiento concentró el 33,3 % de las apariciones y el 29,6 % de las vistas de última observación. Música presentó una mediana superior de vistas por video.
- La correlación de Pearson entre vistas y comentarios fue 0,662 para videos con comentarios habilitados y vistas positivas. Para comparar intensidad se usaron comentarios por cada 1.000 vistas.
- La regresión simple logró un MAE de 307.196 vistas en prueba frente a 416.342 de persistencia. El RMSE fue 1.343.503 frente a 1.329.354, lo que muestra el peso de errores grandes. Los resultados corresponden a videos con captura al día siguiente durante el periodo histórico.

## Licencia y datos de terceros

El conjunto original publicado por [dataSnaek en Kaggle](https://www.kaggle.com/datasets/datasnaek/youtube-new) figura como CC0. Los archivos incluidos corresponden a una versión modificada suministrada para la actividad. La licencia y las autorizaciones que correspondan a esa versión deben verificarse con su proveedor antes de una redistribución fuera del curso.

El informe, el notebook y la presentación se comparten para revisión académica del equipo. Los integrantes conservan sus derechos sobre los materiales de autoría propia.
