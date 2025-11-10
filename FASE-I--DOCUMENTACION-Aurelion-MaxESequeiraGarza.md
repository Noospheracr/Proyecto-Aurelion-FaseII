# 📚 **PROYECTO AURELION : DOCUMENTACION DE BD Y CASOS DE USO** 
A continuación se presenta una **Documentación Detallada** de la base de datos multirelacional conformada por las cuatro tablas proporcionadas y posteriormente se presentan 3 casos de uso en los que la bd podria resolver problemas de negocio:

---

# **Documentación de la Base de Datos Multirelacional**

## 🧩 **1. Descripción General**

La base de datos está compuesta por **cuatro tablas relacionadas** que modelan un sistema de ventas minoristas. Cada tabla representa una entidad clave del negocio:
- **Clientes**: información de los clientes registrados.
- **Productos**: catálogo de productos disponibles.
- **Ventas**: cabecera de cada transacción (una venta por cliente y fecha).
- **Detalle_ventas**: desglose de los productos incluidos en cada venta.

La estructura sigue un modelo **estrella (star schema)** simplificado, donde `Ventas` es la tabla de hechos principal y se relaciona con `Clientes` (dimensión) y con `Detalle_ventas` (detalle de hechos), la cual a su vez se vincula con `Productos`.

---

## 🔗 **2. Relaciones y Cardinalidades**

| Relación | Cardinalidad | Tipo de relación | Clave foránea (FK) → Clave primaria (PK) |
|--------|--------------|------------------|------------------------------------------|
| **Clientes → Ventas** | 1 : N | Un cliente puede tener muchas ventas, pero cada venta pertenece a un solo cliente. | `Ventas.id_cliente` → `Clientes.id_cliente` |
| **Ventas → Detalle_ventas** | 1 : N | Una venta puede contener muchos productos, pero cada línea de detalle pertenece a una sola venta. | `Detalle_ventas.id_venta` → `Ventas.id_venta` |
| **Productos → Detalle_ventas** | 1 : N | Un producto puede aparecer en muchos detalles de venta, pero cada línea de detalle se refiere a un solo producto. | `Detalle_ventas.id_producto` → `Productos.id_producto` |

> ✅ **Notas**:
> - No hay relación directa entre `Clientes` y `Productos`.
> - Todas las relaciones son **obligatorias** (no hay nulos en las claves foráneas según los datos observados).
> - Las claves primarias son **enteros únicos autoincrementales**.

---

## 🗂️ **3. Descripción Detallada por Tabla**

---

### 📌 **Tabla: Clientes**

| Atributo | Tipo de dato (Python/SQL) | Tipo de variable | Valores típicos / Dominio | Descripción |
|--------|----------------------------|------------------|----------------------------|-------------|
| `id_cliente` | `int` | Cualitativa nominal | 1, 2, ..., 100 | Identificador único del cliente (PK). |
| `nombre_cliente` | `str` | Cualitativa nominal | "Mariana Lopez", "Tomas Acosta" | Nombre completo del cliente. |
| `email` | `str` | Cualitativa nominal | "mariana.lopez@mail.com" | Correo electrónico del cliente. |
| `ciudad` | `str` | Cualitativa nominal | "Córdoba", "Río Cuarto", "Alta Gracia", etc. | Ciudad de residencia del cliente. |
| `fecha_alta` | `date` (str en CSV) | Cuantitativa continua (temporal) | "2023-01-01" | Fecha en que el cliente se registró. |

> 🔐 **Clave primaria**: `id_cliente`  
> 🌍 **Dominio de `ciudad`**: 6 ciudades únicas (Carlos Paz, Río Cuarto, Córdoba, Villa María, Alta Gracia, Mendiolaza).

---

### 📌 **Tabla: Productos**

| Atributo | Tipo de dato | Tipo de variable | Valores típicos / Dominio | Descripción |
|--------|--------------|------------------|----------------------------|-------------|
| `id_producto` | `int` | Cualitativa nominal | 1, 2, ..., 100 | Identificador único del producto (PK). |
| `nombre_producto` | `str` | Cualitativa nominal | "Coca Cola 1.5L", "Papas Fritas Clásicas 100g" | Nombre comercial del producto. |
| `categoria` | `str` | Cualitativa nominal | "Alimentos", "Limpieza" | Categoría del producto. |
| `precio_unitario` | `int` | Cuantitativa discreta | 272, 4982, etc. | Precio en unidades monetarias (ej: pesos argentinos). |

> 🔐 **Clave primaria**: `id_producto`  
> 📦 **Observación**: Aunque la categoría parece lógica, hay errores de clasificación (ej: "Pepsi 1.5L" está en "Limpieza", cuando debería ser "Alimentos"). Esto podría indicar un problema de calidad de datos.

---

### 📌 **Tabla: Ventas**

| Atributo | Tipo de dato | Tipo de variable | Valores típicos / Dominio | Descripción |
|--------|--------------|------------------|----------------------------|-------------|
| `id_venta` | `int` | Cualitativa nominal | 1, 2, ..., 120 | Identificador único de la venta (PK). |
| `fecha` | `date` (str en CSV) | Cuantitativa continua (temporal) | "2024-06-19" | Fecha en que se realizó la venta. |
| `id_cliente` | `int` | Cualitativa nominal | 1, 5, 20, ..., 100 | FK → `Clientes.id_cliente` |
| `nombre_cliente` | `str` | Cualitativa nominal | "Guadalupe Romero" | Redundancia: se repite el nombre del cliente (debería evitarse en modelo normalizado). |
| `email` | `str` | Cualitativa nominal | "guadalupe.romero@mail.com" | Redundancia: también se repite el email. |
| `medio_pago` | `str` | Cualitativa nominal | "tarjeta", "qr", "transferencia", "efectivo" | Método de pago utilizado. |

> 🔐 **Clave primaria**: `id_venta`  
> 🔗 **Clave foránea**: `id_cliente` → `Clientes.id_cliente`  
> ⚠️ **Denormalización**: los campos `nombre_cliente` y `email` están duplicados respecto a la tabla `Clientes`. En un modelo normalizado, **no deberían estar aquí**.

---

### 📌 **Tabla: Detalle_ventas**

| Atributo | Tipo de dato | Tipo de variable | Valores típicos / Dominio | Descripción |
|--------|--------------|------------------|----------------------------|-------------|
| `id_venta` | `int` | Cualitativa nominal | 1, 2, ..., 120 | FK → `Ventas.id_venta` |
| `id_producto` | `int` | Cualitativa nominal | 1, 5, 39, ..., 100 | FK → `Productos.id_producto` |
| `nombre_producto` | `str` | Cualitativa nominal | "Helado Vainilla 1L" | Redundancia: nombre del producto (ya está en `Productos`). |
| `cantidad` | `int` | Cuantitativa discreta | 1, 2, 5, etc. | Número de unidades vendidas. |
| `precio_unitario` | `int` | Cuantitativa discreta | 469, 2559, etc. | Precio al momento de la venta (puede diferir del catálogo). |
| `importe` | `int` | Cuantitativa discreta | = `cantidad * precio_unitario` | Valor total de la línea (redundante, pero útil para análisis). |

> 🔗 **Claves foráneas**:  
> - `id_venta` → `Ventas.id_venta`  
> - `id_producto` → `Productos.id_producto`  
> ⚠️ **Denormalización**: `nombre_producto` y `precio_unitario` están duplicados. Esto permite **inmutabilidad del historial** (si el precio del producto cambia en el catálogo, las ventas anteriores conservan el valor original), lo cual **es aceptable y común en modelos de datos transaccionales**.

---

## 🔄 **4. Diagrama Lógico de Relaciones (Resumen Textual)**

```
Clientes (1) ────< Ventas (N)
                     │
                     │ (1)
                     ▼
               Detalle_ventas (N)
                     │
                     │ (N)
                     ▼
                 Productos (1)
```

- Cada **Cliente** → muchas **Ventas**.
- Cada **Venta** → muchos **Detalles**.
- Cada **Detalle** → un **Producto**.

---

## ✅ **5. Observaciones Finales**

1. **Modelo híbrido**: Combina normalización (relaciones limpias) con denormalización estratégica (datos redundantes en `Ventas` y `Detalle_ventas` para preservar el contexto histórico).
2. **Calidad de datos**: Hay errores en la clasificación de `categoria` en la tabla `Productos` (bebidas en "Limpieza", productos de limpieza en "Alimentos"). Esto afectaría análisis por categoría.
3. **Extensibilidad**: Fácil de ampliar (ej: agregar tabla de `Categorías`, `Proveedores`, etc.).

---

¡Perfecto! A continuación te presento **tres casos de uso bien estructurados**, cada uno alineado con un **problema de negocio clave** que se puede resolver con esta base de datos multirelacional:

---

# 📊 **Casos de Uso para la Base de Datos de Ventas**

A continuaciòn se presentan tres casos de uso que demuestran cómo la base de datos permitiria responder a preguntas estratégicas de negocio:

| Caso | Enfoque | Tablas clave | Métrica principal |
|------|--------|--------------|-------------------|
| 1. Análisis de ventas | Operativo / Táctico | Ventas + Clientes + Detalle_ventas | Ingresos por mes/ciudad/medio |
| 2. Comportamiento de clientes | CRM / Marketing | Las 4 tablas | Valor, frecuencia, recencia |
| 3. Productos más vendidos | Logística / Categorización | Productos + Detalle_ventas | Unidades e ingresos por producto |

> ✅ **Recomendación**:  
> Antes de ejecutar el Caso 3, **corregir la columna `categoria` en `Productos`** usando un mapeo lógico (ej: si el nombre contiene "Coca", "Jugo", "Helado", etc., → "Alimentos"). Esto mejorará drásticamente la calidad del análisis.
---

## 🎯 **Caso de Uso 1: Análisis de Ventas por Período, Ciudad y Medio de Pago**

### **Problema de negocio**
> La gerencia necesita entender **cómo evolucionan las ventas en el tiempo**, **dónde se concentran geográficamente** y **qué medios de pago son más populares**, para ajustar campañas promocionales y estrategias logísticas.

### **Objetivo**
Calcular métricas clave:
- Total de ventas por mes.
- Ventas por ciudad del cliente.
- Distribución de ventas por medio de pago.

### **Tablas utilizadas**
- `Ventas` → fecha, medio_pago, id_cliente  
- `Clientes` → ciudad (relacionada por `id_cliente`)

### **Pasos lógicos (SQL-like / lógica de análisis)**
1. **Unir** `Ventas` con `Clientes` usando `id_cliente`.
2. **Extraer el mes** de la columna `fecha`.
3. **Agrupar** por:
   - Mes → para tendencia temporal.
   - Ciudad → para segmentación geográfica.
   - Medio de pago → para preferencias de pago.
4. **Sumar** el importe total de cada venta (requiere `Detalle_ventas`).

> ⚠️ Nota: El total por venta **no está en la tabla `Ventas`**, sino que debe calcularse desde `Detalle_ventas` (suma del campo `importe` por `id_venta`).

### **Resultado esperado**
- Gráfico de líneas: evolución mensual de ingresos.
- Mapa de calor: ventas por ciudad.
- Gráfico de barras: participación de cada medio de pago.

### **Valor para el negocio**
- Detectar temporadas altas/bajas.
- Priorizar inversión en ciudades con mayor potencial.
- Ofrecer incentivos en medios de pago menos usados (ej: descuento por transferencia).

---

## 🎯 **Caso de Uso 2: Comportamiento de Clientes – Frecuencia, Valor y Lealtad**

### **Problema de negocio**
> El área de marketing quiere **segmentar a los clientes** para diseñar estrategias de fidelización: ¿quiénes son los más activos? ¿quiénes gastan más? ¿quiénes están inactivos?

### **Objetivo**
Calcular por cliente:
- Cantidad de compras (frecuencia).
- Valor total gastado (monetario).
- Última fecha de compra (recencia).

### **Tablas utilizadas**
- `Clientes` → información base del cliente.
- `Ventas` → fechas y relación cliente-venta.
- `Detalle_ventas` → importe total por línea.

### **Pasos lógicos**
1. **Unir** las tres tablas:  
   `Clientes` ← `Ventas` ← `Detalle_ventas`.
2. **Agrupar por `id_cliente`**.
3. Calcular:
   - `COUNT(id_venta)` → frecuencia.
   - `SUM(importe)` → valor total gastado.
   - `MAX(fecha)` → última compra.
4. Clasificar con reglas (ej: RFM simplificado):
   - **Alto valor**: top 20% en gasto.
   - **Frecuente**: ≥ 3 compras.
   - **Inactivo**: última compra > 90 días atrás.

### **Resultado esperado**
- Lista de clientes con segmento:  
  `Premium`, `Frecuente`, `Ocasional`, `Inactivo`.
- Ranking de los 10 clientes con mayor gasto.

### **Valor para el negocio**
- Enviar cupones personalizados a clientes inactivos.
- Ofrecer programa VIP a los de alto valor.
- Reducir churn mediante engagement proactivo.

---

## 🎯 **Caso de Uso 3: Productos Más Vendidos y Análisis por Categoría**

### **Problema de negocio**
> El equipo de compras necesita saber **qué productos generan más ingresos** y **cuáles tienen mayor volumen**, para optimizar inventario y detectar errores de clasificación (como los observados en la categoría).

### **Objetivo**
- Ranking de productos por:
  - Unidades vendidas (`SUM(cantidad)`).
  - Ingresos generados (`SUM(importe)`).
- Análisis por categoría (corrigiendo errores si es posible).

### **Tablas utilizadas**
- `Detalle_ventas` → cantidad, importe, id_producto.
- `Productos` → nombre, categoría.

### **Pasos lógicos**
1. **Unir** `Detalle_ventas` con `Productos` por `id_producto`.
2. **Agrupar por `id_producto`** (o por `categoria`).
3. Calcular:
   - Total unidades = `SUM(cantidad)`
   - Total ingresos = `SUM(importe)`
4. **Ordenar** por ingresos descendente.
5. **Validar categorías**: cruzar con conocimiento de dominio (ej: "Fernet" no es "Limpieza").

> 🔍 **Insight adicional**: identificar productos mal clasificados que aparecen en rankings altos (ej: bebidas en "Limpieza"), lo que distorsiona el análisis por categoría.

### **Resultado esperado**
- Top 10 productos por ingresos y por unidades.
- Ingresos totales por categoría (con advertencia sobre calidad de datos).
- Lista de productos con posible error de clasificación.

### **Valor para el negocio**
- Renegociar precios con proveedores de productos top.
- Corregir la base de productos para futuros análisis.
- Diseñar promociones cruzadas (ej: yerba + medialunas).

---

