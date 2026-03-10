Telecom X – Predicción de Churn de Clientes
📌 Descripción

Este proyecto busca predecir la probabilidad de cancelación de servicios (Churn) en clientes de Telecom X. Con los resultados, la empresa puede diseñar estrategias de retención personalizadas y reducir la pérdida de clientes.

Se estructura en dos fases:

Análisis Exploratorio de Datos (EDA): Detectar patrones, analizar la distribución de clientes y evaluar factores que impactan la cancelación.

Modelado Predictivo: Entrenar modelos de machine learning para clasificar clientes en riesgo de churn y determinar las variables más influyentes.

🧰 Tecnologías y Librerías

Python 3.x

pandas, numpy → manipulación de datos

matplotlib, seaborn → visualización

scikit-learn → preprocesamiento, modelado y métricas

imbalanced-learn → manejo de desbalanceo de clases (opcional)

⚙️ Preparación de Datos

Carga del dataset TelecomX_Clean.csv.

Eliminación de columnas no predictivas (customerID).

Conversión de variables categóricas a One-Hot Encoding.

Normalización de columnas numéricas (tenure, Charges.Monthly, Charges.Total) para modelos sensibles a la escala.

Revisión y balanceo de clases en la variable objetivo Churn.

📊 Análisis Exploratorio

Distribución de clientes activos vs. cancelados.

Correlación de churn con variables categóricas: tipo de contrato, método de pago, género, servicios adicionales.

Relación de churn con variables numéricas: tiempo de contrato, gastos mensuales y totales.

Identificación de segmentos de riesgo y variables relevantes para la predicción.

🧠 Modelos Entrenados
Regresión Logística

Accuracy: 80%

ROC-AUC: 0.845

Variables clave: InternetService_Fiber optic, Charges.Total, PaperlessBilling

Random Forest

Accuracy: 79%

ROC-AUC: 0.823

Variables clave: InternetService_Fiber optic, Charges.Total, PaperlessBilling

Insight: Los clientes con Internet de fibra óptica, altos gastos y facturación electrónica presentan mayor riesgo de cancelación.
