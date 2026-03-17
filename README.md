# 🏠 Proyecto de Data Science: Predicción de Precios de Viviendas

## 📌 Descripción

En este proyecto se desarrolla un modelo de Machine Learning para predecir el valor medio de viviendas (`median_house_value`) utilizando un dataset de housing de California.

El objetivo principal es aplicar un flujo completo de trabajo en Data Science, incluyendo limpieza de datos, selección de variables, entrenamiento de modelo y evaluación de resultados.

---

## ⚙️ Proceso realizado

### 1. Limpieza de datos
- Eliminación de la variable categórica `ocean_proximity`
- Tratamiento de valores nulos en `total_bedrooms` mediante imputación con la mediana

### 2. Feature Engineering
Se crearon nuevas variables para mejorar la calidad del análisis:
- `rooms_per_household`
- `bedrooms_per_room`
- `population_per_household`

Estas variables permiten representar relaciones más significativas que los valores absolutos.

---

### 3. Feature Selection
Se seleccionaron las variables más relevantes para el modelo:

- `median_income`
- `rooms_per_household`
- `latitude`
- `longitude`

La variable `median_income` resultó ser la más influyente, lo cual es consistente con su relación directa con el poder adquisitivo de los habitantes.

---

### 4. Modelo utilizado

Se utilizó un modelo de:

👉 **Regresión Lineal**

---

### 5. Evaluación del modelo

Se evaluó el rendimiento utilizando métricas como:

- MAE (Error Absoluto Medio)
- RMSE (Raíz del Error Cuadrático Medio)
- R² (Coeficiente de determinación)

Además, se generaron gráficos para visualizar:

- Predicciones vs valores reales
- Distribución de errores

---

## 📊 Resultados

El modelo logra capturar la tendencia general de los datos, aunque presenta cierta dispersión, especialmente en valores más altos.

La distribución de errores se encuentra centrada en cero, lo que indica que no hay un sesgo significativo en las predicciones.

---

## 📈 Conclusiones

- `median_income` es la variable más relevante en la predicción del precio de viviendas.
- Las variables creadas (feature engineering) aportan información más útil que los valores originales.
- La regresión lineal funciona como una buena primera aproximación, aunque existen relaciones no lineales que podrían explorarse con modelos más avanzados.

---

## 🚀 Posibles mejoras

- Probar modelos más complejos (Random Forest, Gradient Boosting)
- Incluir más variables relevantes
- Aplicar técnicas más avanzadas de feature selection
- Escalar variables para mejorar el rendimiento del modelo

---

## 📁 Estructura del proyecto
Proyecto_ParteIII_Gabriel.ipynb
data/
└── housing.csv




## 🧠 Autor

Gabriel  
Proyecto realizado como práctica de Data Science