# telecom_x_2


Telecom X: Análisis y Predicción de Evasión (Churn) - Parte 2
Este repositorio contiene la segunda fase del desafío de Telecom X, donde se aplicaron técnicas de Estadística y Machine Learning para anticipar el riesgo de pérdida de clientes.

 Objetivo del proyecto
Construir un modelo predictivo capaz de identificar a los clientes con alta probabilidad de abandonar la compañía, permitiendo la toma de decisiones estratégicas proactivas.

 Tecnologías utilizadas
lenguaje :Python

-Pandas & Numpy: Para la manipulación y limpieza de datos.

-Scikit-Learn: Para la creación del modelo de Regresión Logística.

-Matplotlib & Seaborn: Para el análisis de correlación y visualización de métricas.

-Resultados del modelo
Tras realizar la limpieza de valores nulos y el procesamiento de variables categóricas, el modelo de regresión logística obtuvo los siguientes resultados:

Precisión (accuracy): 77.68%

Análisis de correlación: Se identificó que el tipo de contrato mensual y los cargos elevados son los factores que más impulsan la evasión.

Matriz de confusión: El modelo logró identificar correctamente a 186 clientes en riesgo real de fuga (verdaeros positivos), permitiendo enfocar los esfuerzos de retención.



- Cómo ejecutar el proyecto
Clona este repositorio o abre el archivo .ipynb directamente en Google Colab.

Ejecuta las celdas de Extracción y Transformación para cargar los datos limpios (df_final).

Ejecuta la sección de Modelado para visualizar el entrenamiento y los resultados de la regresión.


GRACIAS
