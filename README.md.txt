Proyecto de Predicción de Cancelación de Clientes (Churn) – Telecom
Descripción

Este proyecto tiene como objetivo analizar los factores que influyen en la cancelación de clientes (churn) en una compañía de telecomunicaciones y construir modelos predictivos para anticipar clientes que podrían abandonar el servicio.

Se trabajó con un conjunto de datos que incluye información del cliente, servicios contratados, historial de pagos y comportamiento de uso.

Contenido del Proyecto

TelecomX_Data.json – Archivo original con los datos de clientes, estructurado en varios diccionarios anidados.

telecom_churn_limpio.csv – Archivo procesado y limpio listo para análisis y modelado.

TelecomX_2.ipynb – Notebook con todo el flujo de trabajo:

Carga y limpieza de datos

Transformación de variables

Análisis exploratorio

Visualización de correlaciones y patrones

Modelado predictivo

Evaluación de modelos

Interpretación de resultados

Procesamiento de Datos

Se desanidaron los diccionarios de las columnas customer, phone, internet y account.

Se eliminaron valores nulos en Churn y Charges.Total.

Se codificaron variables categóricas y se mantuvieron variables numéricas para análisis.

Se verificó la distribución de la variable objetivo Churn:

73.4% clientes activos

26.6% clientes que cancelaron

Análisis Exploratorio

Se visualizó la correlación entre variables numéricas y la cancelación (Churn):

tenure: correlación negativa (-0.35) → clientes con menos tiempo de contrato cancelan más.

Charges.Total y Charges.Monthly: correlaciones moderadas con cancelación.

Se exploraron variables categóricas como Contract y PaymentMethod para identificar patrones de cancelación.

Modelos Predictivos

Se entrenaron al menos dos modelos:

Regresión Logística (normalización requerida)

Accuracy: ~0.80

ROC-AUC: 0.845

Las variables con mayor contribución: tenure, Charges.Total, Cuentas_Diarias, tipo de contrato, y método de pago.

Random Forest (no requiere normalización)

Accuracy: ~0.78

ROC-AUC: 0.82

Variables más importantes:

Charges.Total

tenure

Cuentas_Diarias

Charges.Monthly

Tipo de contrato y método de pago

Estrategias de Retención Basadas en Resultados

Incentivar clientes con contratos cortos o mes a mes a que pasen a contratos más largos.

Revisar clientes con altas tarifas mensuales (Charges.Monthly) y pagos pendientes (Charges.Total) para ofrecer planes más atractivos.

Prestar atención a clientes que usan activamente los servicios (Cuentas_Diarias), ofreciendo beneficios personalizados.

Optimizar métodos de pago y comunicación, especialmente para clientes que usan pagos electrónicos.

Requisitos

Python 3.x

Librerías: pandas, numpy, matplotlib, seaborn, scikit-learn

Instalación de dependencias:

pip install pandas numpy matplotlib seaborn scikit-learn

Uso

Cargar el dataset limpio:

import pandas as pd
df = pd.read_csv('telecom_churn_limpio.csv')


Continuar con análisis exploratorio, visualizaciones y modelado predictivo usando el notebook.