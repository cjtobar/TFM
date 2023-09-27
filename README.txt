Trabajo de Fin de Máster: Análisis de Datos de Medea Mind

Descripción

Este proyecto se centra en el análisis exploratorio de datos obtenidos a través del aplicativo desarrollado por la empresa Medea Mind. Dicho aplicativo está dirigido a profesionales de la salud especializados en la detección, prevención y tratamiento de trastornos de salud mental, proporcionando una evaluación integral del paciente considerando múltiples factores.

El proyecto tiene como objetivo reducir la dimensionalidad y modelar la presencia de problemas de salud mental (MH) en individuos utilizando características demográficas y de comportamiento. El análisis se lleva a cabo utilizando un modelo de regresión logística.

Índice
Datos
Contenido del Repositorio
Preprocesamiento
Modelado
Resultados
Conclusiones

Datos
El conjunto de datos utilizado en este proyecto incluye información demográfica, empleo, estado marital, nacionalidad, 

Contenido del Repositorio
TFM_Medea_Mind_Carlos_Julio_Tobar_Yager_1710591189.ipynb: Cuaderno Jupyter con el análisis exploratorio de datos, reducción de la dimensionalidad y aplicación del modelo.

BD MEDEA_TFM.xlsx: Base de datos original con la información recolectada a través del aplicativo de Medea Mind.
Otros archivos y recursos relacionados.

Descripción de algunas de las características:
Demográficas: Edad, nivel de estudios, sexo, empleo, estado marital, nacionalidad
Saludo mental: Antecedente personal y familiar de salud mental, antecedente de consumo de medicación.
Valoración total de las escalas aplicadas de salud mental.
Valoración total de las escalas de actividad física.

Preprocesamiento
Antes de modelar, se realizaron los siguientes pasos de preprocesamiento:

Conversión de Variables Categóricas: Las variables categóricas como Marital, Employment, Medication y Nationality se convirtieron en variables dummy utilizando pd.get_dummies().
Escalado de Características: Todas las características se escalaron utilizando StandardScaler de sklearn.

Modelado
Se empleó un modelo de regresión logística para predecir la variable objetivo MH. La división entre datos de entrenamiento y prueba fue del 80% y 20% respectivamente. Se realizaron dos modelos, uno utilizando las 32 variables más representativas, al que se le llamó modelo completo y otro con 10 variables que fueron escogidas mediante el método de selección de características SelectKBest, llamado método reducido.

Resultados
Las métricas obtenidas para evaluar el rendimiento del modelo completo son:

Accuracy: 91.76%
AUC: 0.91
Recall: 40.74%
F1-score: 0.4889

Las métricas obtenidas para evaluar el rendimiento del modelo reducido son:

Accuracy: 91.39%
AUC: 0.91
Recall: 18.52%
F1-score: 0.2941

Los dos modelos obtienen una buena puntuación de Accuracy y curva ROC, sin embargo, el Recall y F1-score es considerablemente mejor en el modelo completo. En el modelo completo el recall y el F1-score se ven algo afectados debido a que la variable objetivo presenta una desporporción considerable.

Conclusiones
Probar otras combinaciones de variables, por ejemplo, usar las variables Cutoff como categóricas.
Probar otros modelos como árboles de decisión.
La variable Time podría dar más información con una recolección de datos que se extienda en el tiempo