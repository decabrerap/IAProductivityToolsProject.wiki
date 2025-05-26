# Trabajo académico final - Herramientas de la IA
## Modelo predictivo sobre la productividad de desarrolladores de software 

### 1. Introducción   
Este proyecto construye un modelo predictivo que se encarga de estimar la productividad de los desarrolladores de software annalizando distintos factores como son: las horas de trabajo profundo, consumo de cafeína, horas de sueño, número de distracciones, commits, bugs reportados, horas de uso de herramientas de la IA y carga cognitiva. Para esto se aplicó las siguientes etapas: 
* Preprocesamiento de datos
* Separación en conjunto de entrenamiento (80%) y pruebas (20%)
* Configuración del algoritmo
* Entrenamiento del modelo
* Predicción
* Evaluación 

### 2. Marco teórico de las tecnologías/librerías usadas  
Para este proyecto se utilizaron las siguientes librerías:  
**Pandas:**  Permite la carga, manipulación y análisis de los datos de manera eficiente.  
**Matplotib y Seaborn:** Genera visualizaciones estadísticas a través de histogramas, gráficos de correlación y barras.  
**PyGWalker:** Permite la visualización interactiva para explorar los datos de forma dinámica desde el navegador.  
**Bokeh:** Permite la visualización interativa en la web presentanod gráficos que permiten explorar las relaciones entre variables.  
**Scikit-learn:** Provee el uso de un conjunto de herramientas de Machine Learning, que se utilizan para: dividir los datos entre entrenamiento y prueba (train_test_split), entrenar el modelo de regresión (RandomForestRegressor) y calcular las métricas para evaluar el modelo (MAE, MSE, R²).

### 3. Descripción del dataset usado  
Para este proyecto se utilizó el siguiente dataset: [https://www.kaggle.com/datasets/atharvasoundankar/ai-developer-productivity-dataset], proveniente de la plataforma Kaggle, el mismo que contiene las siguientes variables:  
**deep_work_hours:** contiene el número de horas de trabajo profundo por día.  
**distractions:** contiene el número de distracciones por día.  
**caffeine_intake:** contiene el consumo de cafeína en miligramos.  
**sleep_hours:** contiene el número de horas de sueño por día.  
**ai_usage_hours:** contiene el número de horas de usuario diario de herramientas de la IA.     
**productivity_score:** representa el puntaje de productividad (variable objetivo)  

En la etapa de preprocesamiento se verificó que los datos están completos y no tienen valores nulos.  

### 4. Descripción de los pasos realizados en el proyecto  
### 4.1. Carga y exploración de datos  
* Se importaron las librerías necesarias para el desarrollo de este proyecto.   
* Se cargó el dataset, se exploraron las primeras filas, estructura y estadísticas descriptivas.  
### 4.2. Visualización de datos  
* Visualización de correlaciones con Pearson (Seaborn y Matplotib)  
Muestra de forma visual y rápida las relaciones lineales entre las variables numéricas dentro del conjunto de datos (DataFrame).  
* Gráfico interactivo de Bokeh  
Muestra la relación entre deep_work_hours y productivity_score. Cada punto representa un desarrollador.  
* Exploración visual con PyGWalker  
Muestra una interfaz interativa para explorar el dataset dinámicamente y detectar patrones.  

**4.3. Preprocesamiento de datos**

Se validó que no existan filas con valores nulos y el resultado 0 (el dataset no contenía valores nulos), seguido se definieron las variables predictoras(x) y la variable objetivo(y).  

**4.4. Separación en conjunto de datos de entrenamiento y pruebas**

Se separó el dataset originarl "AI Developer Productivity Dataset" en 80% datos de para entrenamiento (training_data.csv) y el 20% de datos de prueba(test_data.db).  

**4.5. Entrenamiento del modelo**

Se utilizó un modelo de regresión Random Forest, entrenando con el 80% de los datos y validado con el 20% restante.  

**4.6. Evaluación del modelo**
 
Se consideraron las siguientes métricas:  

* MAE: 0.02 -> error promedio bajo.  
* MSE: 0.02 -> error cuadrático bajo.  
* R² Score: 0.91 -> excelente capacidad explicativa del modelo.  

**4.7. Importancia de variables**

Se visualizó la característica de cada variable sobre la predicción del modelo (puntaje de productividad del desarrollador). Esto ayudo a entender qué factores influyen o afectan más a la productividad.  

**5. Conclusiones**

* Las variables de: horas de trabajo profundo y el uso de herramientas de la IA están positivamente correlacionadas con la productividad.  
* El modelo Random Forest consiguió una predicción efectiva de 0.91, lo que significa que las variables seleccionadas son buenos predictores.  
* Las visualizaciones (Matplotib, Bokeh y PyGWalker) permitieron identificar patrones de comportamiento entre las variables.  
* En cuanto a mi área de desempeñoe, el análisis realizado en este proyecto puede utilizarse en empresas de desarrollo para identificar estrategias que permitan mejorar la productividad del equipo.  
* Desarrollar éste proyecto en base a los conocimientos adquiridos en ésta materia me llena de satisfacción y me permite asumir nuevos retos para mejorar mi conocimiento.  

**6. Bibliografía**

* Kaggle Dataset: AI Developer Productivity Dataset  
* Scikit-learn Documentation: https://scikit-learn.org/  
* Scikit-learn: Random Forest  
  https://scikit-learn.org/stable/modules/ensemble.html#random-forests  
* Bokeh Documentation: https://docs.bokeh.org/  
* PyGWalker: https://docs.kanaries.net/pygwalker/  
* https://www.youtube.com/watch?v=ONvrALWg7Og&ab_channel=PetEngS.A.%28FrancoSivila%29  
* Python Software Foundation. (n.d.). sqlite3 — DB-API 2.0 interface for SQLite databases.   
  Python.org. https://docs.python.org/3/library/sqlite3.html  


