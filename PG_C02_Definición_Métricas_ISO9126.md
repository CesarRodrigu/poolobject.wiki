
| LEN                  	| Lenguaje de programación sobre los que trabajan            	|
|----------------------	|------------------------------------------------------------	|
| Propósito            	| ¿Cuantos lenguajes de programación soporta la herramienta? 	|
| Método de aplicación 	| Contar los distintos lenguajes que soporta.                	|
| Medición fórmula     	| **X = LENG**<br>**LENG** = número de lenguajes soportados   	|
| Interpretación       	| 0 <= X Mayor cantidad implica mejor compatibilidad.        	|
| Tipo escala          	| Escala Absoluta.                                           	|
| Tipo medida          	| LENG = Count                                                	|
| Fuente de medición   	| Documentación oficial de la herramienta.                   	|


| REP                  	| Integración con repositorios de gestión de proyectos                                              	|
|----------------------	|---------------------------------------------------------------------------------------------------	|
| Propósito            	| ¿Qué repositorios se pueden analizar en la herramienta?                                           	|
| Método de aplicación 	| Contar los distintos repositorios que que soporta la herramienta.                                 	|
| Medición fórmula     	| **X = REPO**<br>**REPO** = Número de proveedores de repositorios distintos compatible.                |
| Interpretación       	| 0 <= X <br>Mayor cantidad implica mayor compatibilidad con distintos proveedores de repositorios. 	|
| Tipo escala          	| Absoluta                                                                                          	|
| Tipo medida          	| REPO = Count                                                                                      	|
| Fuente de medición   	| Documentación oficial de la herramienta.                                                          	|


| IoC                  	| Herramienta independiente o sólo accesible desde servicio on cloud                                  	|
|----------------------	|-----------------------------------------------------------------------------------------------------	|
| Propósito            	| ¿La herramienta es sólo accesible desde el cloud?                                                   	|
| Método de aplicación 	| Comprobar si solo es accesible desde el cloud, o por el contrario, se puede acceder independiente.  	|
| Medición fórmula     	| **X = O_CLOUD**<br>**O_CLOUD** = Si es sólo accesible desde el cloud.                               	|
| Interpretación       	| X = (True or False) <br>True -> Si sólo es accesible desde el cloud.<br>False -> En caso contrario. 	|
| Tipo escala          	| Nominal                                                                                             	|
| Tipo medida          	| O_CLOUD = Bool(True/False)                                                                          	|
| Fuente de medición   	| Documentación oficial de la herramienta.                                                            	|


| NMC                  | Número de métricas de código que calcula					                 	|
|----------------------|--------------------------------------------------------------------------------------------------------|
| Propósito            | ¿Cuántas métricas de código calcula?                                                                   |
| Método de aplicación | Contar el número de métricas de código calculadas.                                                     |
| Medición fórmula     | **X = NUM_METR**<br>**NUM_METR**= Número de métricas de código.                                         |
| Interpretación       | 0 <= X <br>Mayor cantidad implica mayor número de métricas de código calculadas. 			|
| Tipo escala          | Absoluta                                                                                               |
| Tipo medida          | NUM_METR = Count                                                                                       |
| Fuente de medición   | Documentación oficial de la herramienta.                                                            	|


| NCHAR                | Número de características ISO/IEC 25000 					                 	|
|----------------------|--------------------------------------------------------------------------------------------------------|
| Propósito            | ¿Cuántas características del modelo de calidad ISO/IEC 25000 sigue?                                    |
| Método de aplicación | Contar las características que sigue.                                                                  |
| Medición fórmula     | **X = CHAR**<br>**CHAR** = Número de características.                                                  |
| Interpretación       | 0 <= X <= 8 <br>Mayor cantidad implica mayor número de características que sigue. 			|
| Tipo escala          | Absoluta                                                                                               |
| Tipo medida          | CHAR = Count                                                                                           |
| Fuente de medición   | La propia herramienta.                                                                          	|


| RIH                  | Configuración de reglas/issue/heurísticas de calidad						        |
|----------------------|--------------------------------------------------------------------------------------------------------|
| Propósito            | ¿Se puede configurar reglas, issues o heurísticas de calidad?                                          |
| Método de aplicación | Comprobar si se puede configurar alguna regla, issue o heurística.                                     |
| Medición fórmula     | **X = REG**<br>**REG** = Si permite configurar reglas.                                          	|
| Interpretación       | X = (True or False) <br>True -> Si permite configurar reglas.<br>False -> En caso contrario. 		|
| Tipo escala          | Nominal                                                                                             	|
| Tipo medida          | REG = Bool(True/False)                                                                          	|
| Fuente de medición   | Documentación oficial de la herramienta.                                                            	|

| EXP                   | Exportación de resultados (CSV/HTML/XML)                                                  |
|---------------------- |-------------------------------------------------------------------------------------------|
| Propósito             | ¿En qué formatos se pueden exportar los resultados?                                       |
| Método de aplicación  | Verificar si la herramienta permite exportar resultados en los formatos mencionados.      |
| Medición fórmula      | **X = EXP_FORMATS**<br>**EXP_FORMATS** = Número de formatos de exportación soportados.    |
| Interpretación        | 0 <= X <br>Mayor cantidad implica mayor flexibilidad en la exportación de resultados.     |
| Tipo escala           | Absoluta                                                                                   |
| Tipo medida           | EXP_FORMATS = Count                                                                       |
| Fuente de medición    | Documentación oficial de la herramienta.                                                  |

| IND                   | Número de indicadores gráficos con los que trabaja                                        |
|---------------------- |-------------------------------------------------------------------------------------------|
| Propósito             | ¿Cuántos tipos de indicadores gráficos utiliza la herramienta?                            |
| Método de aplicación  | Contar el número de indicadores gráficos que se pueden visualizar en la herramienta.      |
| Medición fórmula      | **X = GRAPH_IND**<br>**GRAPH_IND** = Número de indicadores gráficos soportados.           |
| Interpretación        | 0 <= X <br>Mayor cantidad implica mayor capacidad de análisis visual.                     |
| Tipo escala           | Absoluta                                                                                   |
| Tipo medida           | GRAPH_IND = Count                                                                         |
| Fuente de medición    | Documentación oficial de la herramienta.                                                  |

| TDEB                  | ¿Analiza la deuda técnica?                                                                 |
|---------------------- |-------------------------------------------------------------------------------------------|
| Propósito             | ¿La herramienta es capaz de analizar la deuda técnica del código?                         |
| Método de aplicación  | Verificar si la herramienta tiene funcionalidad para analizar la deuda técnica.           |
| Medición fórmula      | **X = TECH_DEBT**<br>**TECH_DEBT** = Si permite el análisis de deuda técnica.             |
| Interpretación        | X = (True or False) <br>True -> Si permite el análisis.<br>False -> En caso contrario.     |
| Tipo escala           | Nominal                                                                                     |
| Tipo medida           | TECH_DEBT = Bool(True/False)                                                               |
| Fuente de medición    | Documentación oficial de la herramienta.                                                  |


| GRM     | ¿Gestiona las revisiones manuales y falsos positivos detectados por la aplicación?|
|----------------------|--------------------------|
| Propósito            | ¿La herramienta permite gestionar revisiones manuales y marcar falsos positivos?|
| Método de aplicación | Comprobar si la herramienta tiene funciones para revisión manual y gestión de falsos positivos. |
| Medición fórmula     | **X = GRM**<br>**GRM** = (True/False)                         |
| Interpretación       | X = True → Sí, permite gestionar revisiones y falsos positivos.<br>X = False → No, no permite gestionar revisiones ni falsos positivos. |
| Tipo escala          | Nominal         |
| Tipo medida          | GRM = Bool (True/False)                    |
| Fuente de medición   | Documentación oficial de la herramienta.             |

| LTI | ¿Qué tipo de licencia tiene la aplicación? |
|----------------------|--------------------------|
| Propósito            |  ¿Bajo qué tipo de licencia se distribuye la herramienta?                        |
| Método de aplicación | Consultar la documentación oficial o el repositorio del proyecto para identificar el tipo de licencia (GPL, MIT, Apache, etc.).                         |
| Medición fórmula     | **X = LTI**<br>**LTI** = Tipo de licencia (ej. MIT, GPL, Apache, etc.)                         |
| Interpretación       | Se clasifica según la licencia identificada. Algunas licencias permiten uso y modificación libre, mientras que otras pueden tener restricciones.                         |
| Tipo escala          |Categórica                          |
| Tipo medida          | LTI = String (Nombre de la licencia)                         |
| Fuente de medición   | Documentación oficial de la herramienta o archivo de licencia en el repositorio.                         |
