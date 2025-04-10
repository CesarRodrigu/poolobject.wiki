## Conclusiones intervalos de medidas y valores anómalos del grupo 1

* El WMC (Weighted Methods per Class) de las clases se encuentra mayoritariamente por debajo de 10, lo cual nos indica que las clases no es que tengan una complejidad problemática y hace que las clases sean fáciles de mantener. Los valores obtenidos convergen y claramente se encuentran por debajo del valor umbral (115).
* Los cuartiles 1 y 3 del RFC (Response set For Class) no tienen valores excesivamente grandes por lo que facilitan la comprensión y las pruebas de las clases. Y convergen en 2 y 10 aproximadamente. También está por debajo del valor umbral (70) y convergen al ser iguales.
* El CBO (Coupling Between Object classes) se mantiene bajo con el tercer cuartil con valor de 3. Esto nos indica que no hay muchas clases acopladas entre sí. En este caso el valor umbral es 10 que está alejado.
* El CBOI (Coupling Between Object classes Inverse) tiene valores 0 en ambos cuartiles. Esta métrica indica el número de clases que dependen de la clase que se está midiendo. Es imposible que 0 clases dependan de la actual ya que conllevaría que nadie la está utilizando y que no es necesaria. Por lo tanto, concluimos que la herramienta no está calculando correctamente los resultados.
* El LCOM5 (Lack of Cohesion Methods 5) indica la carencia de cohesión entre las clases. Tenemos proyectos cuyos cuartiles se encuentran por debajo del umbral (1) y otros en los que el tercer cuartil es 2 sobrepasándolo. También encontramos un caso en el que los dos cuartiles tienen 1 como valor. Examinando los resultados vemos que hay clases con valores diferentes aunque una gran parte sea 1.
* El DIT (Depth Inheritance Tree) tiene 5 como valor umbral. No es un problema ya que los cuartiles tienen como valores 0 y 1. Esto nos indica que no hay muchos niveles de herencia y facilita la reutilización entre las clases.
* El NOC (Number of Children) tiene valores para ambos cuartiles de 0. Este valor está relacionado con el DIT ya que el hecho de que no haya muchos niveles de herencia hace que sea poco probable encontrar muchos hijos en el árbol de herencia. Examinando los resultados vemos que no siempre el valor es 0, aunque mayoritariamente lo es. El valor umbral es de 10, claramente por encima del obtenido.
* El TLLOC (Total Logical Lines of Code) en las clases nos indica el número de líneas de código. Los cuartiles con valores 9 y 58 nos indican que no son clases muy grandes por lo que son fáciles de comprender. El valor umbral para las clases es 960.
* El NPM (Number of Public Methods) es el número de métodos públicos. Encontramos un cuartil tercero con valor de 61 y el valor umbral es 45. El resto de los proyectos convergen. Este valor corresponde a uno de los proyectos con menos líneas.
* El NLM (Number of Local Methods) indica los métodos locales o no heredados. El valor umbral es 20 y los valores de los cuartiles convergen en 1 y 6 por lo que no hay problema.
* NPA (Number of Public Attributes), NLA (Number of Local Attributes), NLPA (Number of Local Public Attributes) y NA (Number of Attributes) son métricas que indican números de atributos, ya sean privados, locales, públicos o totales. En todos los casos se obtienen valores de 0 para los cuartiles y examinando los resultados obtenidos por la herramienta siempre son valores de 0. Ya que el número de atributos es imposible que sea 0, concluimos que la herramienta no está midiendo correctamente estos valores. Al NA de paquetes le ocurre el mismo problema.
* El NM (Number of Methods) es el número de métodos de la clase. En este caso en un proyecto encontramos un cuartil tercero con valor 68 en el proyecto con menos líneas de código que pasa el valor umbral de 60. Esto nos indica que tiene clases con demasiados métodos y puede hacer un mantenimiento complicado.
* El NOS (Number of Statements) es el número de sentencias de la clase. Los valores de los cuartiles son 2 y 22 en los casos más extremos que no representan muchas sentencias. El valor umbral es 900.

* El NCL (Number of Classes) es el número de clases que hay en un paquete sin incluir las de los subpaquetes. Los cuartiles van desde 1 a 9 y a pesar de no haber un valor umbral no son valores excesivamente grandes. 
* El NM (Number of Methods) es el número de métodos del paquete en este caso. Como es lógico, es considerablemente mayor que el de las clases. En este caso no convergen tanto como en la métrica de las clases debido a que son más grandes.

* Para los métodos tenemos valores para McCC (McCabe’s Cyclomatic Complexity) similares que convergen en 1. El valor umbral es de 10 por lo que vemos que los métodos no son muy complejos. Ya que no tiene sentido que las complejidades sean de 1 porque serían métodos muy simples, examinamos los resultados y vemos que hay métodos con complejidades con valores mayores. Simplemente hay muchas clases con baja complejidad.

## Conclusión de general convergencia



**¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?**
Los estadísticos Q1 y Q3 sí convergen en la mayoría de casos, siendo el umbral valores muy parecidos al de todos los proyectos. Un ejemplo de caso excepcional es el NPM que encontramos un valor de 61 donde el valor umbral es de 45.
Por lo general la media y mediana también convergen, aunque tienen valores mucho más dispares entre cada proyecto en comparación con los cuartiles.


**¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?**
Sí, ya que si los valores estadísticos calculados del proyecto difieren de los umbrales de referencia para ese proyecto, se puede detectar automáticamente las métricas que no están dentro de los valores esperados. Teniendo una evaluación parcial del proyecto, donde si todas las medidas están dentro de los valores esperados, se puede considerar que el proyecto tiene una calidad aceptable, y en caso contrario habría que analizar porqué dan valores anómalos, y en caso de que no tenga una justificación corregir el código relacionado.

**¿Los valores de las métricas pueden depender de los tipos de software?**
Sí, ya que dependiendo del tipo de software, el número de líneas de código puede variar, así como la complejidad del mismo, y la estructura interna entre otras cosas. Por lo que en cada proyecto hay que analizar los valores umbrales de cada métrica, aunque puede haber proyectos de referencia que nos ayuden a establecer esos valores más fácilemente.

**¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?**
Sí, ya que si se introducen valores umbrales de las métricas muy ajustadas, o demasiado poco ajustadas, aumentaría mucho el tiempo del proceso de revisión de calidad, que podría llevar a retrasos o una calidad peor.

Sí, es tan importante como las métricas de producto, ya que si el proceso no es el adecuado, puede llevar a errores en el producto final. 

Por ejemplo la tasa de defactos, la velocidad de entrega, esfuerzo, la evolución de la covertura de pruebas.

Link de la carpeta donde están los datos y el excel que calculan los cuartiles y la media y mediana de las metricas: 
[https://universidaddeburgos-my.sharepoint.com/:f:/g/personal/crv1002_alu_ubu_es/EsbtP1yS-cdEsniLBTU3HHUBoFzUhm5j-br1i3wC0oLZjg?e=rOITEB](https://universidaddeburgos-my.sharepoint.com/:f:/g/personal/crv1002_alu_ubu_es/EsbtP1yS-cdEsniLBTU3HHUBoFzUhm5j-br1i3wC0oLZjg?e=rOITEB)