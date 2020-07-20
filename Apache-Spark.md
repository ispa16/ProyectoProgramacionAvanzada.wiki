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
* **DAG (Grafo Acíclico Dirigido):** Tipo de Grafo dirigido que no tiene ciclos, es decir para cada nodo del grafo, no hay camino que comience y finalice en el mismo nodo
* **RDD (Resilient Distributed Dataset):** Permite la operación de grandes cantidades de datos dentro de clusters ( granjas de computadoras unidos entre sí con una red de alta velocidad y que se comportan como si fuesen un único servidor), muchas veces es necesario usar dichos datos, es por ello que se crean objetos de tipo RDD dentro de la memoria cache para mejorar su efectividad y procesamiento (GeekyTheory, 2017).

En pocas palabras lo que da la funcionalidad a spark es que se basa específicamente en el procesamiento de datos evitando el guardado de datos en mayor parte para aumentar su eficiencia, al contrario de _Hadoop_ que era un motor de HDFS(almacenamiento persistente) y de procesamiento llamado MapReduce.


> Spark soporta el flujo de datos acíclico. Cada tarea de Spark crea un DAG de etapas de trabajo para que se ejecuten en un determinado cluster. En comparación con MapReduce, el cual crea un DAG con dos estados predefinidos (Map y Reduce), los grafos DAG creados por Spark pueden tener cualquier número de etapas. Spark con DAG es más rápido que MapReduce por el hecho de que no tiene que escribir en disco los resultados obtenidos en las etapas intermedias del grafo. MapReduce, sin embargo, debe escribir en disco los resultados entre las etapas Map y Reduce (GeekyTheory, 2017) 


### Ejecución de un Programa
Según GeekyTheory (2017) se puede describir la ejecución de un programa normal de la siguiente manera:

1. Se empieza usando una variable de entorno llamada _context_, la misma se crea como un objeto RDD usándolo como lectura de datos de fichero, bases de datos o cualquier otra fuente de información disponible para el sistema.

2. Una vez creado el RDD inicial se realizan transformaciones para crear más objetos RDD a partir del primero. Dichas transformaciones se expresan en términos de programación funcional y no modifican o eliminan el objeto RDD original, sino que crean uno nuevo.

3. Tras realizar las acciones y transformaciones necesarias sobre los datos, los objetos RDD deben converger para crear el RDD final. Este RDD puede ser almacenado.

4. Cuando el programa comienza su ejecución crea un grafo similar al de la figura siguiente en el que los nodos son objetos RDD y las uniones entre ellos son operaciones de transformación. El grafo de la ejecución es un DAG y, cada grafo es una unidad atómica de ejecución. En la figura siguiente, las líneas rojas representan transformación y las verdes operación.

<p align="center"> <img src= https://geekytheory.com/wp-content/uploads/2015/07/rddproceso.png width="200" height="300"/> </p>

### Transformaciones de datos

Muchas veces es necesario realizar la convergencia de datos hacia los objetos RDD, spark dentro de su codificación contiene dos tipos de transformaciones:

* **Narrow transformation:** Este tipo de transformación se utiliza cuando los datos que se necesitan tratar se encuentran en la misma partición del RDD y no existe la necesidad de realizar una mezcla de dichos datos para obtenerlos todos, esta transformación son comúnmente usadas por las funciones _filter(), sample(), map() o flatMap()_.

* **Wide transformation:** Spark utiliza esta transformación cuando la lógica de la aplicación necesita datos que se encuentran en diferentes particiones de un RDD y es necesario mezclar dichas particiones para agrupar los datos necesarios en un RDD determinado. Estas funciones son ejemplificadas por lo general con _groupByKey() o reduceByKey()_. (GeekyTheory, 2017)

<p align="center"> <img src= https://geekytheory.com/wp-content/uploads/2015/07/wide-narrow-transformacion-spark-apache.png width="450" height="300"/> </p>



## ¿Cuáles son los características principales de Apache Spark?
* Integración de diferentes módulos de Apache como Hadoop
* Trabaja en Memoria, ofrece mayor velocidad de procesamiento
* Trabaja en Disco, si el fichero es muy grande para trabajarlo en la memoria, se reparte una parte del almacenamiento dentro del disco.
* Proporciona API para lenguajes de programacion extendidos, como _JAVA, PYTHON, R, SCALA_
* Procesamiento en tiempo real 
* Uso de funcionalidades como los grafos acíclicos DAG y de RDD, con una evaluacion "perezosa" lo que consigue es que las transformaciones que vamos realizando sobre los RDD, no se resuelven, si no que se van almacenando en un grafo acíclico. (Requena, 2018)


## ¿Cuáles son los componentes que integran Apache Spark?
Los componentes principales que integran a Apache Spark son:
### Spark Core
Es el núcleo del framework. Mediante interfaces de programación Java, Python, Scala y R centradas en la abstración de RDDs. (Calvo, 2018)
### Spark SQL
Módulo que permite el procesamiento de datos que se encuentran estructurados y semi-estructurados. Con este módulo vamos a poder transformar y realizar operaciones sobre los RDD o los dataframes. (Requena, 2018)
### Spark Streaming
Permite la obtención de datos en tiempo real. Con este módulo podemos ingestar los datos de esa fuente y volcarlos a un destino produciendose una serie de transformaciones en el proceso.
### Spark MLLib
Librería que contiene numerosos algoritmos de Machine Learning, tanto de clusterización, clasificación, regresión, etc. Nos permite poder utilizar algoritmos de Machine Learning con una mayor flexibilidad.
### Spark Graph
Es la capa de procesamiento gráfico. Permite el procesamiento de grafos (DAG), es decir usar los grafos, con sus nodos y aristas, e ir realizando operaciones. (Requena, 2018)
<p align="center">
  <img src=https://databricks.com/wp-content/uploads/2019/02/largest-open-source-apache-spark.png width="400" height="300"/> 
</p>



# Bibliografía

Miguel, Moraleja (2018). _Apache Spark: Introducción, qué es y cómo funciona._ Recuperado de: https://www.icemd.com/digital-knowledge/articulos/apache-spark-introduccion-que-es-y-como-funciona/

GeekyTheory (2017). _Apache Spark: qué es y cómo funciona._ Recuperado de: https://geekytheory.com/apache-spark-que-es-y-como-funciona

Diego, Calvo (20 Junio 2018). _Componentes de Apache Spark._ Recuperado de: https://www.diegocalvo.es/componentes-de-apache-spark/

Abraham, Requena (2018). _Qué es Apache Spark._ Recuperado de: https://openwebinars.net/blog/que-es-apache-spark/