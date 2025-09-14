El objetivo principal de este proyecto es clasificar opiniones ciudadanas en los Objetivos de Desarrollo Sostenible (ODS) 1, 3 y 4. Para ello, se implementaron diferentes modelos de clasificación supervisada (Regresión Logística, K-Vecinos y Naive Bayes), evaluando su desempeño con métricas de calidad como exactitud, precisión y F1-score. La wiki presenta la organización del grupo de trabajo, los resultados de las pruebas realizadas, el análisis de métricas, las conclusiones sobre el modelo escogido y las estrategias derivadas para la organización.

A continuació se encuentra la lista con los entregables:
* [Presentación](https://github.com/BI-2025/Proyecto-1-Etapa-1/blob/main/Presentaci%C3%B3n-Etapa-1.pdf)
* [Canvas aprendizaje automatico](https://github.com/BI-2025/Proyecto-1-Etapa-1/blob/main/CanvasML_v1.2.1.pdf)
* [Entendimiento y preparacón de datos](#entendimiento-y-preparación-de-datos)
* [Notebook](https://github.com/BI-2025/Proyecto-1-Etapa-1/blob/main/Proyecto_1_BI.ipynb)
* [Resultados](#resultados)
* [Video](https://youtu.be/6g80cb6Blnc)
* [Excel resultados](https://github.com/BI-2025/Proyecto-1-Etapa-1/blob/main/opiniones_con_pred%20(1).xlsx)
* [Modelo seleccionado](https://github.com/BI-2025/Proyecto-1-Etapa-1/blob/main/pipeline_ods_inferencia.joblib)
* [Trabajo en equipo](#trabajo-en-equipo)
* [Uso de inteligencia artificial](#uso-inteligencia-artificial)

<details open>
<summary><h2>Entendimiento y preparación de datos</h2></summary>

<h2>Entendimiento</h2>

El conjunto de datos cuenta con dos columnas: la columna de _Textos_, que contiene las opiniones de los ciudadanos en formato de texto libre, y la columna de _labels_, que corresponde al ODS al cual pertenece cada opinion (ODS 1, 3 y 4). 

<img width="500" height="149" alt="image" src="https://github.com/user-attachments/assets/3f903e38-28b8-489f-82ea-ac43e57c9ac4" />

Al observar los registros en la columna textos se identifica que las opiniones contienen caracteres especiales  como acentos y el uso de comillas. Estos elementos son relevantes en la etapa de preprocesamiento, ya que requieren técnicas de normalización (como el manejo de tildes y símbolos) para asegurar una correcta vectorización de los textos.

<h3>Distribución de etiquetas (ODS)</h3>

Al analizar la variable objetivo (labels), se observa un desbalance en la cantidad de opiniones por ODS. En particular, el ODS 4 (Educación de calidad) es la categoría con mayor frecuencia, seguido por el ODS 3 (Salud y bienestar) y finalmente el ODS 1 (Fin de la pobreza).

Esto implica que el modelo debe ser evaluado con métricas que consideren este desbalance (como el F1-macro), ya que si solo se mide la exactitud, el algoritmo podría inclinarse hacia la clase mayoritaria (ODS 4) y aun así mostrar un buen desempeño sin clasificar correctamente las clases minoritarias.

<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/b923b26d-c060-4289-b1ce-22e94ea500e0" />

<h3>Análisis columna textos</h3>

En la exploración de la columna textos se observa que las opiniones presentan una variabilidad en extensión, con un promedio de 500 palabras. Asimismo, se identificó la frecuencia predominante de palabras vacías como “de” o “y”, lo cual refuerza la necesidad de aplicar técnicas de eliminación de stopwords durante el preprocesamiento para reducir sesgos.

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/5366e927-fcd3-4302-bf63-66ef347a6941" />

Además, no se encontraron valores nulos ni duplicados.

<h2>Limpieza de datos</h2>

<h3>Normalización</h3>

Se transformaron tdas las palabras a minúsculas, se eliminaron tildes y acentos, signos de puntuación y espacios innecesarios. Esto nos permitio unificar las palabras y evitar que variantes como Casa y casa fueran tratadas diferentes.

<h3>Tokenización y stopwords</h3>

Se aplico la tokenización de los textos y se eliminaron stopwords en español (el, la, y, de, etc). De esta forma se redujo el ruido y se conservaron las palabras más significativas para el modelo.

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/c6b73b0d-e88b-4676-9da1-7f1741bb2384" />


<h3>Vectorización con TF-IDF</h3>

Por ultimo, se uso la técnica de TF-IDF para representar los textos de forma numérica. Además, se definio que las palabras debian aparecer en al menos tres documentos para ser consideradas, esto con el fin de priorizar aquellas con mayor relevancia y evitar que palabraas poco frecuentes afectaran el desempeño de la clasificación de ODS.

</details>


<details open>
<summary><h2>Resultados</h2></summary>

El proyecto de analítica de textos tiene como objetivo clasificar automáticamente las opiniones de ciudadanos y relacionarlas con los obejtivos de desarrollo sostenible (ODS) 1, 3 y 4. Para lograr esto, se evaluaron tres modelos de clasificación

K-Nearest Neighbors (KNN)
Naive Bayes
Regresión Logística
El análisis de las métricas de calidad (Exactitud, Precisión y F1-Score) arrojó resultados consistentes que permitieron la selección de un modelo óptimo para la organización:

Exactitud: La exactitud general de los modelos fue notablemente alta, superando el 94% en todos los casos. La Regresión Logística lideró con una exactitud del 96.7%, indicando que fue capaz de realizar la mayor cantidad de predicciones correctas entre todos los modelos.

Precisión: La precisión también mostró una ventaja para la Regresión Logística, con un valor de 96.5%. Esto es de gran utilidad para la organización, ya que garantiza que cuando el modelo clasifica una opinión en un ODS específico, la probabilidad de que esa clasificación sea correcta es muy alta.

F1-score: Siendo la métrica más importante para este proyecto, confirmó que el mejor modelo es Regresión Logística, con un valor de 96.4%. Este puntaje, que equilibra la precisión y el recall, asegurando que el modelo no solo es preciso, sino que también es robusto en la identificación de opiniones de todas las categorías, incluso si los datos están desbalanceados.

En conclusión, el modelo de Regresión Logística es la mejor elección para la organización. Esto dado su buen rendimiento en todas las métricas de calidad, lo convierte en una herramienta fiable y precisa para automatizar el proceso de clasificación de opiniones, ahorrando tiempo y recursos que, de no ser por el algoritmo, requerirían de una revisión manual.

<details open>
<summary><h3>Metricas de calidad </h3></summary>

<h3>Exactitud</h3>

Al comparar la exactitud de los tres modelos (KNN, Naive Bayes y Regresión Logística), la Regresión Logística se posicionó como el modelo con el mejor desempeño, alcanzando una exactitud de 96.7%. Esto indica que este modelo fue el que, en términos generales, realizó el mayor número de predicciones correctas en el conjunto de prueba. Sin embargo, la exactitud por sí sola puede ser una métrica engañosa en casos de desbalance de clases, por lo que es crucial complementar con otras métricas.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/dbe1545b-77a7-4684-9578-b5d4ba4e5197" />


<h3>precisión</h3>

El análisis de la precisión de los modelos también mostró una clara ventaja para la Regresión Logística, con un valor de 96.5%. Esto significa que cuando el modelo de regresión logística predice que una opinión pertenece a un ODS específico, hay una alta probabilidad de que esa predicción sea correcta. Este alto valor de precisión, combinado con la alta exactitud, refuerza el buen desempeño de este modelo, aunque el factor decisivo para la conclusión final deberá ser el puntaje F1, que considera también al recall.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/3c595322-8819-4d2d-89d4-3b2443ae142b" />


<h3>F1 Score</h3>

Al analizar la métrica más crítica para este proyecto, el puntaje F1, la Regresión Logística se confirma como el modelo de mejor rendimiento, alcanzando un valor de 0.965. Este resultado es significativamente más sólido que los de Naive Bayes (0.954) y KNN (0.946). El alto puntaje F1 indica que la Regresión Logística no solo logra una alta precisión en sus predicciones, sino que también tiene un excelente recall, lo que le permite identificar correctamente un alto porcentaje de las opiniones que pertenecen a cada clase, incluso en un escenario de desbalance de datos. Por lo tanto, el puntaje F1, que equilibra ambas métricas, establece que la Regresión Logística es la opción más fiable para la tarea de clasificación.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/2cd1a115-a1c5-41b6-b38e-50b1d38301f3" />


</details>

<details open>
<summary><h3>Análisis de las palabras clave y estrategias para la organización</h3></summary>
Los modelos de clasificación implementados buscan identificar patrones lingüísticos que sean claves para diferenciar las opiniones relacionadas con cada ODS. Como el modelo opera a nivel matemático, podemos inferir que las palabras más importantes para la clasificación de cada ODS son:

Fin de la pobreza (ODS 1): Palabras como "pobreza", "ingresos", "empleo", "economía" y "oportunidades".

Salud y bienestar (ODS 3): Palabras como "salud", "hospital", "médico", "enfermedad" y "bienestar".

Educación de calidad (ODS 4) : Palabras como "educación", "aprendizaje", "escuela", "profesor" y "conocimiento".

Esta información se puede considerar importante para la UNFA, dado que podemos plantear las siguientes estrategias:

Estrategia 1: Monitoreo en tiempo real.

Propuesta: Implementar el modelo de Regresión Logística para clasificar automáticamente las opiniones de los ciudadanos a medida que llegan a través de plataformas digitales.

Esto permitirá a la organización obtener un pulso en tiempo real de las preocupaciones de la población. En lugar de procesar la información de forma manual o mensual, la organización puede responder de manera ágil a tendencias emergentes en áreas como la salud o la educación. Por ejemplo, un aumento repentino en las opiniones sobre acceso a hospitales, podría alertar a los equipos de salud para que investiguen posibles problemas en un área específica.

Estrategia 2: Creación de campañas dirigidas.

Propuesta: Utilizar la información de los patrones lingüísticos para diseñar campañas de comunicación o políticas públicas más efectivas.

Si el modelo identifica consistentemente palabras clave como falta de oportunidades laborales en las opiniones sobre el ODS 1, la organización puede enfocar sus mensajes y programas de ayuda en la creación de empleo o capacitación. Esta información es valiosa porque permite a la UNFPA pasar de un enfoque general a una estrategia de intervención basada en las necesidades reales de la población.
</details>


</details>



<details open>

<summary><h2>Trabajo en equipo</h2></summary>

Para este proyecto, el grupo se organizó con el objetivo de clasificar opiniones de ciudadanos en los ODS 1, 3 y 4, buscando el mejor modelo según el puntaje F1. Se definieron los siguientes roles para cada integrante:

**Roles y Tareas Asignadas:**

- **Juliana Ferreira (Líder de Analítica):**
    - **Tareas:** Se encargó de la tarea de desarrollar y evaluar el modelo de clasificación K-Nearest Neighbors (KNN) y de la realización de las conclusiones generales.
    - **Horas dedicadas:** Aproximadamente 10 horas.
    - **Algoritmo trabajado:** K-Nearest Neighbors (KNN).
- **Ximena López (Líder de Datos):**
    - **Tareas:** Se encargó de la gestión y preparación de los datos. Esto incluyó la carga del archivo, la limpieza inicial de los textos y la estructuración del conjunto de datos para que estuviera listo para el análisis. También realizo el modelo de Regresión logística.
    - **Horas dedicadas:** Aproximadamente 10 horas.
    - **Algoritmo trabajado:** Regresión logística.
- **Juliana Ballesteros (Líder de Proyecto & Negocio):**
    - **Tareas:** Asumió la responsabilidad de la gestión general del proyecto. Esto implicó organizar las reuniones de seguimiento, asegurarse de que las tareas se distribuyeran equitativamente y mantener el enfoque del grupo. También fue responsable de la implementación del modelo de Bayes Ingenuo, y del piepeline final junto a las conclusiones finales.
    - **Horas dedicadas:** Aproximadamente 10 horas.
    - **Algoritmo trabajado:** Bayes ingenuo.

**Retos y Soluciones:**

- **Reto 1 (Concepto):** Al principio, el mayor reto fue entender que algoritmos nos servían para el proyecto y, también el significado del puntaje F1. No era claro por qué se elegía esta métrica en lugar de una simple exactitud.
    - **Solución:** Se realizó una investigación en conjunto para entender que el puntaje F1 es más adecuado para conjuntos de datos desbalanceados, ya que toma en cuenta tanto la precisión como la capacidad de recuperar todos los casos positivos. También la revisión de algoritmos que eran aplicables para nuestro caso y entender su funcionamiento.
- **Reto 2 (Implementación):** Otro desafío fue cómo implementar cada algoritmo y como balancear los datos de forma que la clasificación de cada opinión fuera lo más acertada posible La sintaxis y la lógica de la librería scikit-learn no eran del todo claras.
    - **Solución:** Se utilizó ChatGPT como herramienta de apoyo, para lograr implementar los algoritmos y entender la lógica detrás de todo lo que estábamos haciendo para el proyecto. Así logramos implementar de la mejor forma cada modelo.

**Distribución de Puntos y Puntos a Mejorar:**

- **Distribución de 100 puntos:**
    - Juliana Ferreira: 33.3
    - Ximena López: 33.3
    - Juliana Ballesteros: 33.3
- **Puntos a mejorar para la siguiente entrega:**
    - Mejor planificación inicial: Aunque tuvimos reuniones, una planificación más detallada desde el principio podría haber evitado parte de la confusión inicial sobre los conceptos.
    - Aprovechar más cada horario de atención y usar el slack como herramienta de resolución de dudas
</details>

<details open>

<summary><h2>Uso de inteligencia artificial</h2></summary>

Para el desarrollo de este proyecto utilizamos herramientas de inteligencia artificial (IA) como apoyo en diferentes etapas. En particular, empleamos ChatGPT como recurso complementario para:
* Corregir errores en el codigo
* Resolver dudas conceptuales y tecnicas de los algoritmos de clasificación
* Mejorar la redacción y organización del informe


