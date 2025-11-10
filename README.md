# 🧠 Proyecto Fase II – Aurelion  
### Curso IBM–Guayerd | Noviembre 2025  

---

## 📘 Descripción General
Proyecto desarrollado como parte de la **Fase II del curso de Analítica e Inteligencia Artificial (IBM–Guayerd)**.  
Su objetivo fue construir un flujo completo de análisis de datos comerciales —desde la limpieza y validación, hasta el modelado RFM y pronósticos de ventas— con entrega final en un modelo listo para visualización en Power BI.

---

## 🧩 Etapas del Proyecto

### 🧹 **Etapa 1 – Limpieza y Validación de Datos**
- Lectura de las tablas base: `Ventas`, `Clientes`, `Detalle_ventas` y `Productos`.  
- Normalización de tipos (`Int64`, `Float64`, `datetime64`).  
- Cálculo seguro del campo **`importe`** y corrección de valores nulos.  
- Validación cruzada de integridad relacional (`id_cliente`, `id_producto`, `id_venta`).  
- QA automático de consistencia estructural entre las tablas.

---

### 🔍 **Etapa 2 – Análisis Exploratorio de Datos (EDA)**
- Estadísticas descriptivas para cada tabla (media, mediana, moda, desviación estándar).  
- Generación de **boxplots** para detectar *outliers*.  
- Consolidación de las cuatro tablas en un dataset unificado para análisis global.  
- **Mapa de correlación** entre todas las variables numéricas del conjunto.  
- Visualización con **seaborn** y **matplotlib** para interpretar relaciones entre ingresos, cantidades y categorías.  

---

### 🛒 **Etapa 3 – Productos Más Vendidos y Análisis por Categoría**
- Unión de `Detalle_ventas` y `Productos` para calcular unidades e ingresos totales.  
- Ranking de los **Top 10 productos** más vendidos por unidades e ingresos.  
- Sistema de **categorización automática** de productos mediante expresiones regulares.  
- Validación de categorías corregidas (`categoria_corregida`) para evitar sesgos de clasificación.  
- Gráficos de barras y heatmaps comparativos de ingresos por categoría.

---

### 💳 **Etapa 4 – Análisis de Ventas por Período, Ciudad y Medio de Pago**
- Integración de `Ventas` y `Clientes` para agregar contexto geográfico.  
- Cálculo de ventas mensuales, por ciudad y medio de pago.  
- Construcción de un gráfico de tendencia mensual con línea de proyección de ingresos para los próximos dos meses (modelo **Holt–Winters**).  
- Mapa de calor de ventas por ciudad y análisis de estacionalidad en la demanda.

---

### 👥 **Etapa 5 – Comportamiento de Clientes (RFM y Segmentación)**
- Integración de `Clientes`, `Ventas` y `Detalle_ventas` para calcular:
  - **Recency (R)** – última fecha de compra.  
  - **Frequency (F)** – número de compras.  
  - **Monetary (M)** – valor total gastado.  
  - **AOV** – ticket promedio.  
- Aplicación de quintiles y clasificación de clientes en segmentos:
  - Leales, Leales con riesgo, Potenciales, Nuevos, Durmientes, etc.  
- Visualizaciones: boxplots, scatterplots 3D y gráficos de distribución por segmento.

---

### 📊 **Etapa 6 – Preparación del Dashboard en Power BI**
- Exportación de datasets optimizados para Power BI:
  - `ventas_limpio`, `clientes_limpio`, `detalle_limpio`, `productos_limpio`, `RFM_resultados`, `forecast_ventas`.  
- Estructuración de vistas por:
  - Tendencias de ventas.  
  - Ranking de productos y categorías.  
  - Segmentación RFM.  
- El dashboard quedó estructurado en Power BI Desktop (pendiente de despliegue final).

---

## ⚙️ Librerías Utilizadas
```bash
pandas  
numpy  
matplotlib  
seaborn  
statsmodels  
openpyxl
````

---

## 🧭 Aprendizajes Clave

* Estructuración de entornos de trabajo reproducibles con `venv` en VS Code.
* Integración de análisis exploratorio, categorización textual y segmentación RFM.
* Modelado de series temporales con `statsmodels` y validación visual de proyecciones.
* Preparación de datos para visualización profesional en Power BI.

---

## 🚀 Próximos Pasos

1. Conectar el dataset final con Power BI y automatizar su actualización.
2. Implementar KPIs interactivos y vistas dinámicas por segmento.
3. Explorar optimización de modelo RFM con técnicas de clustering no supervisado (K-Means o DBSCAN).

---

## 👤 Autor

**Max Sequeira Garza**
Curso IBM Guayerd 2025 – Fase II
📁 Repositorio: [github.com/Noospheracr/DLAI-AGENTICAI-LABS](https://github.com/Noospheracr/DLAI-AGENTICAI-LABS)

