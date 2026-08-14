# Predicción de Retención de Talento

## Problema de negocio
El objetivo de este proyecto es desarrollar un modelo predictivo robusto para identificar a los empleados con alto riesgo de abandono. La retención de talento es crucial para las organizaciones, y la capacidad de anticipar qué empleados podrían dejar la empresa permite implementar estrategias de retención proactivas y reducir los costos asociados con la rotación de personal.

## Descripción de los datos
Se utilizó un conjunto de datos que contiene información de empleados, incluyendo:
*   satisfaction_level: Nivel de satisfacción del empleado.
*   last_evaluation: Calificación de la última evaluación de rendimiento.
*   number_project: Número de proyectos en los que ha trabajado el empleado.
*   average_montly_hours: Promedio de horas trabajadas mensualmente.
*   time_spend_company: Antigüedad en la empresa (años).
*   Work_accident: Si el empleado ha tenido un accidente laboral (0=No, 1=Sí).
*   left: Si el empleado dejó la empresa (0=No, 1=Sí) - **Variable objetivo**.
*   promotion_last_5years: Si el empleado fue promovido en los últimos 5 años (0=No, 1=Sí).
*   department: Departamento al que pertenece el empleado.
*   salary: Nivel salarial (low, medium, high).

Los datos fueron preprocesados para manejar variables categóricas (One-Hot Encoding) y estandarizar características numéricas (MinMaxScaler). Se identificó un desbalance en la variable objetivo, que fue abordado con técnicas de sobremuestreo y submuestreo (SMOTETomek).

## Resultados y hallazgos
Se desarrolló un modelo de Red Neuronal Multicapa (MLP) optimizado para maximizar la métrica de *recall*, que es crítica para identificar correctamente a los empleados que abandonarán la empresa.

**Métricas del Modelo Final (en el conjunto de prueba):**

|           | Precision | Recall | F1-score | Support |
|-----------|-----------|--------|----------|---------|
| **Clase 0** | 0.98      | 0.93   | 0.95     | 2286    |
| **Clase 1** | 0.80      | 0.94   | 0.86     | 714     |
| **Accuracy**|           |        | 0.93     | 3000    |
| **Macro Avg**| 0.89      | 0.93   | 0.91     | 3000    |
| **Weighted Avg**| 0.94      | 0.93   | 0.93     | 3000    |

El modelo final alcanzó un *recall* del 94% para la clase positiva (empleados que abandonan), lo que indica una excelente capacidad para identificar a la mayoría de los empleados que se irán. La precisión para esta clase fue del 80%, lo que significa que el 80% de las predicciones de abandono fueron correctas. La precisión general (*accuracy*) fue del 93%.


## Limitaciones
*   El modelo fue entrenado con un conjunto de datos específico. Su generalización a otras empresas o contextos podría requerir un reentrenamiento o ajuste.
*   Aunque SMOTETomek ayudó a manejar el desbalance de clases, es posible que introduzca cierto ruido en los datos, lo que podría afectar la interpretabilidad de las predicciones en casos individuales.
*   La selección de características se basó en las columnas disponibles. Podrían existir otros factores no incluidos en los datos que influyan en la retención de empleados.

## Próximos pasos
*   **Interpretabilidad del modelo:** Explorar técnicas como SHAP o LIME para entender qué características son más influyentes en las predicciones del modelo y obtener insights adicionales sobre la retención de empleados.
*   **Despliegue del modelo:** Integrar el modelo en un sistema de producción para realizar predicciones en tiempo real y alertar a los equipos de RRHH sobre empleados en riesgo.
*   **Monitoreo y reentrenamiento:** Implementar un sistema de monitoreo continuo del rendimiento del modelo y establecer un proceso para reentrenarlo periódicamente con nuevos datos para mantener su relevancia y precisión.
*   **Exploración de otros modelos:** Investigar otros algoritmos de aprendizaje automático o profundo, así como arquitecturas de redes neuronales, para comparar su rendimiento y robustez.
```
