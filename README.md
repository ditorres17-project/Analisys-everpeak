# Análisis Exploratorio y Limpieza de Datos — Caso EverPeak Retail

## ¿De qué trata este proyecto?
Este proyecto aborda el diagnóstico de calidad, limpieza y análisis exploratorio de datos (EDA) transaccionales de **EverPeak Retail** (`everpeak_retail.csv`, con 5,008 registros iniciales y 11 variables).

El objetivo principal es identificar y corregir inconsistencias que afectan la integridad de los datos comerciales —como valores centinela (`-999` en edad y `?` en categoría de producto), registros faltantes y fechas inválidas—, aplicar un pipeline reproducible de imputación según el mecanismo de ausencia (MCAR / MAR / MNAR) y analizar la distribución de precios, valores de orden, edades de clientes y frecuencias por categoría, método de pago y ubicación geográfica.

---

## ¿Qué contiene este repositorio?
* **`everpeak_analysis.ipynb`**: Notebook principal con todo el flujo de trabajo: exploración inicial, diagnóstico de nulos y centinelas, funciones modulares de limpieza (`reemplazar_sentinels_global`, `crear_flags`, `imputar_segun_diagnostico`, `clean_data`), exportación del dataset limpio y análisis estadístico/visual.
* **Dataset generado durante la ejecución (`everpeak_clean.csv`)**: Archivo procesado con 5,000 registros válidos y 14 columnas (incluyendo las banderas indicadoras `_missing_flag`), generado automáticamente al ejecutar el pipeline de limpieza.
* **Visualizaciones y análisis incluidos en el notebook**:
  * Histogramas comparativos de distribución con **media vs. mediana** para `price`, `order_value`, `customer_age` y `quantity`.
  * Gráfico comparativo de dispersión (rango y desviación estándar) entre grupos con medias similares (`Clase 1`, `Clase 2` y `Clase 3`).
  * Tablas de frecuencias absolutas y relativas para `product_category`, `payment_method`, `city` y `state`.

---

## ¿Cómo abrir el notebook en Google Colab?
Puedes abrir y ejecutar el notebook directamente en tu navegador sin instalar nada localmente haciendo clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ditorres17-project/Analisys-everpeak/blob/main/everpeak_analysis.ipynb)

**Pasos alternativos desde Colab:**
1. Ingresa a [Google Colab](https://colab.research.google.com/).
2. Selecciona la pestaña **GitHub** en la ventana emergente.
3. Pega la URL de este repositorio (`https://github.com/ditorres17-project/Analisys-everpeak`) y selecciona el archivo `everpeak_analysis.ipynb`.

---

## ¿Cómo reproducir el análisis?
1. **Orden de ejecución:**
   * Abre el notebook `everpeak_analysis.ipynb` desde Colab o tu entorno local.
   * Ejecuta todas las celdas en orden secuencial de arriba hacia abajo (`Entorno de ejecución > Ejecutar todas` / `Runtime > Run all`).
   * Al ejecutarse la función `clean_data()`, se generará automáticamente el archivo limpio `everpeak_clean.csv` en el directorio de trabajo.
2. **Carga de los datasets:**
   * El notebook ya incluye el código de carga mediante `pd.read_csv(...)` apuntando a las rutas del entorno original (`/datasets/everpeak_retail.csv` y `/datasets/math_class.csv`).
   * Si ejecutas el notebook en **Google Colab** o en un entorno local, asegúrate de subir los archivos CSV originales a una carpeta `/datasets/` en tu entorno (o actualizar la ruta en `pd.read_csv(...)` según donde los alojes) antes de correr todas las celdas.
3. **Librerías utilizadas:**
   * Python 3, `pandas`, `numpy`, `matplotlib` y `seaborn` (todas disponibles por defecto en Google Colab).
