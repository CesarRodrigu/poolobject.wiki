## Conclusiones intervalos de medidas y valores anómalos del grupo 1

Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...) 


## Conclusión de general convergencia

Analizar los datos en común 



**¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?**


**¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**
Sí, ya que si los valores estadísticos calculados del proyecto difieren de los umbrales de referencia para ese proyecto, se puede detectar automáticamente las métricas que no están dentro de los valores esperados. Teniendo una evaluación parcial del proyecto, donde si todas las medidas están dentro de los valores esperados, se puede considerar que el proyecto tiene una calidad aceptable, y en caso contrario habría que analizar porqué dan valores anómalos, y en caso de que no tenga una justificación corregir el código relacionado.

**¿Los valores de las métricas pueden depender de los tipos de software?**
Sí, ya que dependiendo del tipo de software, el número de líneas de código puede variar, así como la complejidad del mismo, y la estructura interna entre otras cosas. Por lo que en cada proyecto hay que analizar los valores umbrales de cada métrica, aunque puede haber proyectos de referencia que nos ayuden a establecer esos valores más fácilemente.

**¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**
Sí, ya que si se introducen valores umbrales de las métricas muy ajustadas, o demasiado poco ajustadas, aumentaría mucho el tiempo del proceso de revisión de calidad, que podría llevar a retrasos o una calidad peor.

Sí, es tan importante como las métricas de producto, ya que si el proceso no es el adecuado, puede llevar a errores en el producto final. 

Por ejemplo la tasa de defactos, la velocidad de entrega, esfuerzo, la evolución de la covertura de pruebas.