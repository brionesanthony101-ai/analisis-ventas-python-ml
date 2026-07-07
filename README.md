# 🐍 Análisis de Ventas Comerciales con Python y Machine Learning

Proyecto de análisis exploratorio y modelado predictivo sobre un dataset 
de 2,000,000 de transacciones comerciales, ejecutado en Databricks 
con Python y scikit-learn.

---

## 🎯 Objetivo

Analizar el comportamiento de ventas por sucursal, categoría y período, 
e implementar un modelo de regresión lineal para predecir ventas 
semanales por punto de venta.

---

## 📦 Dataset

| Campo | Descripción |
|---|---|
| `id_transaccion` | Identificador único |
| `fecha` | Fecha de la transacción |
| `sucursal` | Punto de venta (Quito, Guayaquil, Ambato, Cuenca, Manta) |
| `categoria` | Hogar, Alimentos, Limpieza, Cuidado Personal |
| `ventas` | Monto de venta |
| `precio_unitario` | Precio por unidad |
| `promo` | Indicador de promoción (0/1) |
| `descuento_pct` | Porcentaje de descuento aplicado |

**Registros:** 2,000,000 transacciones  
**Período:** Enero – Diciembre 2025

---

## 🔍 Análisis realizados

- Carga y exploración inicial del dataset
- Limpieza de datos: imputación de nulos en `descuento_pct`
- Agrupación semanal de ventas por sucursal (`pd.Grouper`)
- Análisis estadístico con pruebas de hipótesis (Welch's t-test)
- Visualizaciones con Seaborn y Matplotlib
- Modelo de Regresión Lineal con scikit-learn
- Evaluación del modelo: MSE, MAE, R²

---

## 🤖 Modelo de Machine Learning

**Algoritmo:** Regresión Lineal  
**Split:** Train / Test con `train_test_split`  
**Métricas:** MSE · MAE · R²

**Hallazgo principal:** El modelo aplana predicciones en el rango 
alto (505k–545k), generando valores casi idénticos en lugar de 
diferenciar correctamente. Se recomienda recalibrar con más datos 
distribuidos en todo el espectro de valores antes de usar en producción.

---

## 🛠️ Stack tecnológico

- Python (pandas, numpy, scipy, scikit-learn)
- Seaborn + Matplotlib (visualización)
- Databricks (ejecución en la nube)
- Apache Spark (procesamiento a escala)

---

<img width="1507" height="1007" alt="image" src="https://github.com/user-attachments/assets/319cb6fc-307b-49a2-8392-5f632c8efb6c" />
