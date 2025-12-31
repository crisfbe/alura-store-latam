# alura-store-latam
Solucion Challenge Alura Store Latam
# Alura Store Latam

Este proyecto corresponde al análisis de datos de cuatro tiendas para ayudar al señor Juan a decidir cuál vender. Usando los datos históricos de ventas y evaluaciones, se analizaron distintos aspectos clave del rendimiento de cada tienda.

## Propósito del análisis

El objetivo principal fue evaluar la facturación total, las categorías más populares, la calificación promedio de los clientes, los productos más y menos vendidos y el costo de envío. A partir de estos indicadores se determinó qué tienda presentaba el desempeño más débil y por tanto era la candidata a ser vendida.

## Estructura del proyecto

- **AluraStoreLatam_resuelto.ipynb**: notebook con el análisis de datos. Contiene secciones para calcular la facturación total por tienda, ventas por categoría, calificación promedio, productos más y menos vendidos y costo promedio de envío.
- **Datos CSV**: ficheros `tienda_1.csv`, `tienda_2.csv`, `tienda_3.csv` y `tienda_4.csv` con las ventas de cada tienda. Estos archivos se deben cargar en el entorno antes de ejecutar el notebook.

## Ejemplos de insights

Algunos de los hallazgos obtenidos fueron:

- La **tienda 4** presentó la facturación total más baja (~1.038.375.700), pese a tener el costo de envío más barato.
- Las categorías **Muebles** y **Electrónicos** fueron las más populares en todas las tiendas; sin embargo, los productos electrónicos generan mayor facturación por su precio elevado.
- En cuanto a la calificación de los clientes, la tienda 3 obtuvo el promedio más alto (~4,05), mientras que la tienda 1 registró el más bajo (~3,98).
- El análisis de productos reveló cuáles artículos se venden constantemente bien y cuáles requieren estrategias de mejora.

## Instrucciones para ejecutar el notebook

1. Abre Google Colab y sube el archivo `AluraStoreLatam_resuelto.ipynb`.
2. Carga los archivos CSV de las tiendas (`tienda_1.csv` a `tienda_4.csv`) en el panel de archivos de Colab.
3. Ejecuta todas las celdas del notebook en orden (`Runtime` → `Run all`).
4. Revisa las salidas de cada sección para interpretar los gráficos y tablas. Al final encontrarás una recomendación de qué tienda vender basada en las métricas analizadas.
