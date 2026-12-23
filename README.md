# Proyecto final: análisis de ventas de bebidas, enero 2016

Leandro Jesús Medina Ramírez

Herramientas básicas para el Análisis de Datos

Cohorte 186376

Dataset: "Inventory Analysis Case Study" de Kaggle: https://www.kaggle.com/datasets/bhanupratapbiswas/inventory-analysis-case-study


Para este trabajo se utilizó SalesFINAL12312016.csv

- El archivo está truncado en 1.048.575 filas, el límite de Excel.

- La descripción de Kaggle no coincide con los datos reales, que son ventas de bebidas alcohólicas.


Se tomó solo enero de 2016 para hacer el análisis, lo que redujo el dataset a 937.596 filas, 79 tiendas y 116 proveedores. 
Se excluyó febrero porque tiene solo datos de 11 de las 79 tiendas totales.

En cuanto a la limpieza de datos: 

- Se convirtió SalesDate a formato fecha.

- Se eliminaron espacios en blanco de la columna VendorName.

- Búsqueda de duplicados y nulos.

- Revisión de outliers en SalesPrice.

- Se realizaron cuatro análisis en google colab.

- Dashboard en Power BI.


A partir del análisis se determinó que:

- 18 de 116 proveedores concentran el 80% de las ventas.

- El proveedor Diageo tiene el 14,47% de las ventas del mes.

- Viernes y sábado concentran cerca del 50% de la facturación.

- 9 de los 10 productos más facturados son botellas de 1.75L, mientras que las de 50 mL lideran por unidades.


El repositorio está compuesto por data/raw, notebooks y el dashboard.


El dashboard se hizo con Power BI, tiene 3 indicadores: ventas totales, unidades totales y cantidad de proveedores, 4 gráficos y un filtro por tienda, todo sobre enero. Se cargó en .pbix y PDF.


Para reproducirlo:

1. Descomprimir data/raw/SalesFINAL12312016.zip.

2. Abrir notebooks/proyecto_final_curso_datos.ipynb en Google Colab y cambiar la ruta de lectura del CSV (apunta a un Drive personal).

3. Abrir el .pbix con Power BI Desktop.


Limitaciones:

Solo cubre un mes y no incluye costos ni márgenes, por lo que no mide rentabilidad ni se pueden saber las causas del patrón de consumo.


Citas:

Dataset: Inventory Analysis Case Study (Kaggle). Licencia del dataset: Apache 2.0. Herramientas: Python (pandas, matplotlib, seaborn), Google Colab y Microsoft Power BI Desktop.
