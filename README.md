# TelecomX – Análisis de Churn de Clientes

## 📌 Propósito del Proyecto

El objetivo principal de este proyecto es **analizar y predecir la cancelación de clientes (Churn)** en una empresa de telecomunicaciones, utilizando técnicas de análisis exploratorio de datos (EDA) y modelos de machine learning.

A partir de variables relacionadas con el perfil del cliente, los servicios contratados, el tipo de contrato y los montos facturados, se busca identificar los factores que más influyen en la evasión y proponer **estrategias de retención basadas en datos**.

---

## 📂 Estructura del Proyecto

```text
telecomx-churn-analysis/
│
├── TelecomX_Churn_Analysis.ipynb   # Notebook principal con todo el análisis
├── README.md                       # Documentación del proyecto
└── data/
    └── TelecomX_Data.json          # Dataset original (opcional)
```
🧹 Preparación y Tratamiento de Datos
🔹 Clasificación de Variables

- Variables categóricas

Género

Tipo de contrato

Método de pago

Servicios contratados (Internet, Streaming, Seguridad, etc.)

Variable objetivo: Churn

- Variables numéricas

Antigüedad del cliente (tenure)

Cargo mensual (account.Charges.Monthly)

Cargo total (account.Charges.Total)

Cargo diario (Cuentas_Diarias, creada a partir del cargo mensual)

🔹 Codificación y Normalización

Aplicación de One-Hot Encoding para variables categóricas.

Normalización de variables numéricas para modelos sensibles a la escala (Regresión Logística).

Modelos basados en árboles (Random Forest) se entrenaron sin normalización, ya que no dependen de la escala.

🔹 Separación de Datos

- El conjunto de datos fue dividido en:

Entrenamiento: 70%

Prueba: 30%

- La variable objetivo (Churn) fue transformada a formato binario:

0 → No canceló

1 → Canceló

- Modelización y Justificación

Se construyeron y evaluaron dos modelos principales:

- Regresión Logística

Modelo lineal e interpretable.

Útil para entender la relación directa entre variables y la cancelación.

Sensible a la escala de los datos.

- Random Forest

Modelo no lineal basado en árboles.

Mejor desempeño predictivo.

Permite analizar la importancia de las variables.

La comparación entre ambos modelos permitió evaluar desempeño, interpretabilidad y capacidad de generalización.

📊 Análisis Exploratorio de Datos (EDA)

Durante el EDA se realizaron análisis como:

- Distribución de la variable Churn.

- Comparación de churn según:

  - Tipo de contrato

  - Servicio de internet

  - Método de pago

- Análisis de variables numéricas según cancelación:

  - Antigüedad del cliente

  - Cargos mensuales y totales

Visualizaciones con gráficos de barras, boxplots y tablas comparativas.

🔍 Principales Insights

- Clientes con menor antigüedad presentan mayor probabilidad de cancelar.

- Los contratos mensuales (Month-to-month) tienen las tasas más altas de churn.

- Un mayor gasto mensual y total está asociado a mayor riesgo de cancelación.

- El servicio de fibra óptica aparece consistentemente como una variable relevante.

- Los métodos de pago automáticos reducen la probabilidad de churn.

▶️ Instrucciones para Ejecutar el Proyecto

🔹 Requisitos

Asegúrate de tener instaladas las siguientes librerías:

pip install pandas numpy matplotlib seaborn scikit-learn

🔹 Ejecución

1. Clona este repositorio o descarga el notebook.

2. Abre TelecomX_Churn_Analysis.ipynb en Google Colab o Jupyter Notebook.

3. Carga el dataset según las instrucciones del notebook.

4. Ejecuta las celdas en orden para reproducir el análisis completo.
