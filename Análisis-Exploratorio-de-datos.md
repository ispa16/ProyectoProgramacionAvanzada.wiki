# Análisis Exploratorio de datos (EDA)

El análisis exploratorio tiene como objetivo identificar el modelo teórico más adecuado para representar la población de la cual proceden los datos muestrales. Dicho análisis se basa en gráficos y estadísticos que permiten explorar la distribución identificando características tales como: valores atípicos o outliers, saltos o discontinuidades, concentraciones de valores, forma de la distribución, etc. Por otra parte, este análisis se puede realizar sobre todos los casos conjuntamente o de forma separada por grupos. En este último caso los gráficos y estadísticos permiten identificar si los datos proceden de una o varias poblaciones, considerando la variable que determina los grupos como factor diferenciador de las poblaciones. También permite comprobar, mediante técnicas gráficas y contrastes no paramétricos, si los datos han sido extraídos de una población con distribución aproximadamente normal.
<p align="center">
  <img src=https://miro.medium.com/max/1130/1*3sr-fMg4S_yEncGsIjyG9A.png width="400" height="300"/>
</p>

## ¿Como realizar un correcto análisis de datos?
### Medición y descripción de los datos tecnológicos y dimensiones, por medio de la Estadística descriptiva.
Aquí tenemos, por un lado, las medidas de tendencia central (promedios que, en una sola cifra, resumen todos los valores de una muestra: media, mediana y moda son las más habituales) y, por otro, las medidas de dispersión (que calculan hasta qué punto la muestra se agrupa o no en torno a esos promedios). Dentro de este apartado, se ha de procurar, además, calibrar la confianza de las muestras a través de tres estadímetros básicos: la desviación estándar de la muestra, la curtosis y la asimetría.

### Comparación de los caracteres de una muestra, o de varias muestras diferentes por medio de la Estadística inferencial.
Las pruebas más frecuentemente utilizadas comienzan por las más sencillas comparaciones visuales —a través de gráficas como la campana de Gauss, nubes de dispersión o diagramas de caja y arbotantes—, pasando por las socorridas tablas de contingencia (incluido la prueba del χ2), y por los típicos Análisis de Varianza (que no es más que una confrontación muy precisa de los promedios de varias muestras), hasta llegar a los más complejos análisis multivariantes de conglomerados.

Los cálculos estadísticos orientan sobre la fiabilidad de las muestras usadas, aunque no son infalibles, e indican si los resultados obtenidos al calcular las pruebas inferenciales son aceptables, es lo que llamamos nivel de confianza (se debe procurar que éste nunca sea inferior al 95% = 0,95).

<p align="center">
  <img src=https://miro.medium.com/max/400/1*hFJ-LI7IXcWpxSLtaC0dfg.png width="300" height="300" />
</p>


## Definiciones en el análisis de datos
**¿Qué es una variable?** <br>
Una variable es una cantidad, cualidad o característica mesurable, es decir, que se puede medir.<br>

**¿Qué es un valor?** <br>
Un valor es el estado de la variable en el momento en que fue medida. El valor de una variable puede cambiar de una medición a otra.<br>

**¿A qué se denomina una observación en un análisis de datos?** 

Una observación es un conjunto de mediciones realizadas en condiciones similares (usualmente todas las mediciones de una observación son realizadas al mismo tiempo y sobre el mismo objeto). Una observación contiene muchos valores, cada uno asociado a una variable diferente. En algunas ocasiones nos referiremos a una observación como un punto específico (data point en inglés).

**¿A qué se denomina datos tabulares?** 

Los datos tabulares (tabular data en inglés) son un conjunto de valores, cada uno asociado a una variable y a una observación. Los datos tabulares están ordenados si cada valor está almacenado en su propia “celda”, cada variable cuenta con su propia columna, y cada observación corresponde a una fila.

## DataSet y DataFrame 
### ¿Qué es un Dataset?
El término dataset en sí es un término extranjero, un anglicismo, que hemos incorporado a nuestra lengua como un término más en los países hispanohablantes. Su traducción a nuestra lengua sería conjunto de datos y es una colección de datos habitualmente tabulada. 

Un conjunto de datos o dataset corresponde a los contenidos de una única tabla de base de datos o una única matriz de datos de estadística, donde cada columna de la tabla representa una variable en particular, y cada fila representa a un miembro determinado del conjunto de datos que estamos tratando. En un conjunto de datos o dataset tenemos todos los valores que puede tener cada una de las variables, como por ejemplo la altura y el peso de un objeto, que corresponden a cada miembro del conjunto de datos. Cada uno de estos valores se conoce con el nombre de dato. 
<p align="center"> <img src= https://github.com/ispa16/ProyectoProgramacionAvanzada/blob/master/codigoPrueba/old/descarga.jpg/> <img src= https://github.com/ispa16/ProyectoProgramacionAvanzada/blob/master/codigoPrueba/old/DatasetDiagram.png width="350" height="300"/> 
</p>

El conjunto de datos puede incluir datos para uno o más miembros en función de su número de filas. El dataset incluye también las relaciones entre las tablas que contienen los datos.
Si nos movemos en el contexto de Big Data, entendemos por dataset aquellos conjuntos de datos tan grandes que las aplicaciones de procesamiento de datos tradicionales no los pueden procesar debido a la gran cantidad de datos contenidos en la tabla o matriz. Podríamos definir un  dataset como una colección o representación de datos residentes en memoria con un modelo de programación relacional coherente e independientemente sea cual sea el origen de los datos que contiene. 

Una de las principales características de los datasets es que ya tienen una estructura, a diferencia de los RDD,  conocidos como conjuntos de datos desestructurados y definidos  como una colección de elementos tolerante a fallos y son capaces de  operar en paralelo.

### ¿Qué es un Dataframe?
<p align="center"> <img src= https://github.com/ispa16/ProyectoProgramacionAvanzada/blob/master/codigoPrueba/old/images.png/>
</p>
El término dataframe, al igual que el término dataset, es un término extranjero que hemos incorporado en nuestra lengua y que no tiene una traducción exacta. Podríamos como hoja de datos o marco de datos.  Los dataframes son una clase de objetos especial en el lenguaje de programación R. 

Este tipo de organización de datos se utiliza normalmente cuando se realiza un estudio estadístico sobre los objetos de una muestra, la información y los datos de la muestra se organizan en un dataframe. Se organizan en una hoja de datos, en los que cada fila corresponde a un objeto de la muestra y cada columna a una variable. Esta característica de organización de datos es la misma que en los datasets.

Si hablamos de la estructura de un dataframe es muy similar a la de una matriz. Pero en una matriz solamente se admiten valores numéricos, a diferencia de la matriz, en un dataframe se puede incluir también datos alfanuméricos en su contenido. 

### ¿Cual es la diferencia entre un Dataset y Dataframe?
Hemos visto ya que tanto un dataset como un dataframe son conjuntos de datos organizados en estructuras rectangulares en forma de tabla o matriz, que almacenan sus datos en filas y columnas y  con unas variables que corresponden a unos objetos. las principales diferencias que podemos denotar es:

* Un dataframe es un dataset que a la vez está organizado en columnas, de modo que en el dataframe tendremos los datos estructurados y cada columna con su nombre correspondiente. 
* Las matrices almacenan un único tipo de datos pero en las matrices del dataframe se aceptan valores alfanuméricos por lo que otra característica que les diferencia es que el dataframe puede contener distintos tipos de datos.

Esta organización nos facilitará y hará más sencillo consultar, modificar o transformar el conjunto de datos contenidos en la hoja de datos.

# Bibliografía
Grolemund, G., & Wickham, H. (2020). _7 Análisis exploratorio de datos (EDA)._ Recuperado de: https://es.r4ds.hadley.nz/an%C3%A1lisis-exploratorio-de-datos-eda.html

Altamirano, G. (2017). _ANÁLISIS EXPLORATORIO DE DATOS._ Recuperado de: http://www.ub.edu/aplica_infor/spss/cap2-3.htm

Balagueró Thaís(2018). _¿Qué son los datasets y los dataframes en el Big Data?._ Recuperado de:https://www.deustoformacion.com/blog/programacion-diseno-web/que-son-datasets-dataframes-big-data

Requena Abraham(2017). _Datasets y DataFrames en Apache Spark._ Recuperado de: https://openwebinars.net/blog/datasets-y-dataframes-en-apache-spark/