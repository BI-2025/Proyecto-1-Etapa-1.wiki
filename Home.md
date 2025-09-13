<details>

<summary>Grupo 20</summary>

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
    - **Tareas:** Asumió la responsabilidad de la gestión general del proyecto. Esto implicó organizar las reuniones de seguimiento, asegurarse de que las tareas se distribuyeran equitativamente y mantener el enfoque del grupo. También fue responsable de la implementación del modelo de Bayes Ingenuo, y de la realización de las conclusiones generales.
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

<details>
<summary>Metricas de calidad y modelo escogido</summary>
### Exactitud

Al comparar la exactitud de los tres modelos (KNN, Naive Bayes y Regresión Logística), la Regresión Logística se posicionó como el modelo con el mejor desempeño, alcanzando una exactitud de 96.7%. Esto indica que este modelo fue el que, en términos generales, realizó el mayor número de predicciones correctas en el conjunto de prueba. Sin embargo, la exactitud por sí sola puede ser una métrica engañosa en casos de desbalance de clases, por lo que es crucial complementar con otras métricas.

<img width="822" height="774" alt="image" src="https://github.com/user-attachments/assets/dbe1545b-77a7-4684-9578-b5d4ba4e5197" />

</details>

<details>
<summary>Descripción resultados</summary>

El proyecto de analítica de textos tiene como objetivo clasificar automáticamente las opiniones de ciudadanos y relacionarlas con los obejtivos de desarrollo sostenible (ODS) 1, 3 y 4. Para lograr esto, se evaluaron tres modelos de clasificación

K-Nearest Neighbors (KNN)
Naive Bayes
Regresión Logística
El análisis de las métricas de calidad (Exactitud, Precisión y F1-Score) arrojó resultados consistentes que permitieron la selección de un modelo óptimo para la organización:

Exactitud: La exactitud general de los modelos fue notablemente alta, superando el 94% en todos los casos. La Regresión Logística lideró con una exactitud del 96.7%, indicando que fue capaz de realizar la mayor cantidad de predicciones correctas entre todos los modelos.

Precisión: La precisión también mostró una ventaja para la Regresión Logística, con un valor de 96.5%. Esto es de gran utilidad para la organización, ya que garantiza que cuando el modelo clasifica una opinión en un ODS específico, la probabilidad de que esa clasificación sea correcta es muy alta.

F1-score: Siendo la métrica más importante para este proyecto, confirmó que el mejor modelo es Regresión Logística, con un valor de 96.4%. Este puntaje, que equilibra la precisión y el recall, asegurando que el modelo no solo es preciso, sino que también es robusto en la identificación de opiniones de todas las categorías, incluso si los datos están desbalanceados.

En conclusión, el modelo de Regresión Logística es la mejor elección para la organización. Esto dado su buen rendimiento en todas las métricas de calidad, lo convierte en una herramienta fiable y precisa para automatizar el proceso de clasificación de opiniones, ahorrando tiempo y recursos que, de no ser por el algoritmo, requerirían de una revisión manual.
</details>