# Apache Spark
<br>
<p align="center"> <img src= https://databricks.com/wp-content/themes/databricks/assets/images/spark_logo.png?v=1592569354/>
</p>

## ¿Qué es Apache Spark?
Se puede definir a Apache Spark como un motor de análisis de datos, es decir es un framework de procesar data de propósito general, el mismo es Open Source y su flexibilidad permite la interconexión con otros módulos de Apache como _Hadoop, Hive o Kafka_ y a su vez esta también formado por varios API's que permiten la extensibilidad de uso a la mayoria de programadores. Sus características ofrecen soporte desde analizar datos con SQL hasta la creación de pipelines (Tuberias, una cadena de procesos conectados de forma tal que la salida de cada elemento de la cadena es la entrada del próximo) de machine learning y procesamiento de data en streaming. (Moraleja, 2018)

Así también se destaca que Apache Spark es una "evolución" del framework Hadoop
> Algunas de las evoluciones que supone Spark frente a su predecesor son el procesamiento en memoria que disminuye las operaciones de lectura/escritura, la posibilidad de análisis interactivo con SQL  (similar a Hive en cierto modo) y la facilidad para interactuar con múltiples sistemas de almacenamiento persistente (Moraleja, 2018).

## ¿Cómo funciona Apache Spark?
Spark usa un sistema de grafos DAG y RDD.
* **DAG** (Grafo Acíclico Dirigido): Tipo de Grafo dirigido que no tiene ciclos, es decir para cada nodo del grafo, no hay camino que comience y finalice en el mismo nodo
* **RDD** (Resilient Distributed Dataset): Permite la operación de grandes cantidades de datos dentro de clusters ( granjas de computadoras unidos entre sí con una red de alta velocidad y que se comportan como si fuesen un único servidor), muchas veces es necesario usar dichos datos, es por ello que se crean objetos de tipo RDD dentro de la memoria cache para mejorar su efectividad y procesamiento (GeekyTheory, 2017).

Todo esto con funcionalidades en paralelo.
En pocas palabras lo que da la funcionalidad a spark es que se basa específicamente en el procesamiento de datos evitando el guardado de datos en mayor parte para aumentar su eficiencia, al contrario de _Hadoop_ que era un motor de HDFS(almacenamiento persistente) y de procesamiento llamado MapReduce.


> Spark soporta el flujo de datos acíclico. Cada tarea de Spark crea un DAG de etapas de trabajo para que se ejecuten en un determinado cluster. En comparación con MapReduce, el cual crea un DAG con dos estados predefinidos (Map y Reduce), los grafos DAG creados por Spark pueden tener cualquier número de etapas. Spark con DAG es más rápido que MapReduce por el hecho de que no tiene que escribir en disco los resultados obtenidos en las etapas intermedias del grafo. MapReduce, sin embargo, debe escribir en disco los resultados entre las etapas Map y Reduce (GeekyTheory, 2017) 

## ¿Cuáles son los características principales de Apache Spark?
* Integración de diferentes módulos de Apache como Hadoop
* Trabaja en Memoria, ofrece mayor velocidad de procesamiento
* Trabaja en Disco, si el fichero es muy grande para trabajarlo en la memoria, se reparte una parte del almacenamiento dentro del disco.
* Proporciona API para lenguajes de programacion extendidos, como _JAVA, PYTHON, R, SCALA_
* Procesamiento en tiempo real 
* Uso de funcionalidades como los grafos acíclicos DAG y de RDD, con una evaluacion "perezosa" lo que consigue es que las transformaciones que vamos realizando sobre los RDD, no se resuelven, si no que se van almacenando en un grafo acíclico. (Requena, 2018)

# Bibliografía

Miguel, Moraleja (2018). _Apache Spark: Introducción, qué es y cómo funciona._ Recuperado de: https://www.icemd.com/digital-knowledge/articulos/apache-spark-introduccion-que-es-y-como-funciona/

GeekyTheory (2017). _Apache Spark: qué es y cómo funciona._ Recuperado de: https://geekytheory.com/apache-spark-que-es-y-como-funciona

DataBricks (2017). _Apache Spark: qué es y cómo funciona._ Recuperado de: https://geekytheory.com/apache-spark-que-es-y-como-funciona

Abraham, Requena (2018). _Qué es Apache Spark._ Recuperado de: https://openwebinars.net/blog/que-es-apache-spark/