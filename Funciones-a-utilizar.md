# Funciones a utilizar
Este apartado se centra especialmente en especificar las funciones o comandos que tuvieron lugar a lo largo del análisis de datos, realizado con las herramientas previamente mencionadas (Apache Spark y Apache Zeppelin).
## Columnas
### ¿Como se señala y se usa la información una columna?
Para seleccionar una columna, o mas astraidamente, mostrar la información de una columna, _Spark_ incluye el uso de funciones del motor de _SQL_, de aquí es posible usar la función select, primeramente hay que determinar cual es el comando o la nomenclatura propia de Spark para señalar una columna, Spark usa tres nomenclaturas para señalar una columna, las tres tendrán el mismo objetivo.
* **x.col()**
* **x.column()**
* **($"")**

He aquí un ejemplo de su uso: **`data.col("ingreso_laboral")`**<br>
Ahora que sabemos cual es la nomenclatura, podemos usar la función SELECT para realizar una consulta de la información de dicha columna, de la siguiente manera:<br>
**`data.select($"ingreso_laboral")`**

O si se desea mostrar la información de varias columnas al mismo tiempo:<br>
**`data.select(col("etnia"), col("area"), $"ingreso_laboral")`**

Hay que distinguir el significado de uso de las funciones _select()_ y _col()_, la diferencia es que _col_, permite señalar o apuntar a una columna, dicho señalamiento creara un objeto de tipo Column, en cambio con el select podemos con dicha columna, usar su información para tratarla con diferentes funciones a manera de consulta como en una base de datos SQL, esta creara un objeto de tipo DataFrame. De hecho, no es necesario usar la función _col_ dentro de un _select_, la facilidad de lenguaje Spark nos permite señalar directamente la columna usando solo comillas.<br>
**`data.select("ingreso_laboral")`**

## Funciones Básicas de una Columna
### Mostrar la Información de sentencias de una o varias columnas
Con el uso de la función _show()_, podemos denotar cual es el resultado de una sentencia, esto llega a ser útil y esencial por ejemplo escoger una columna para observar su información, o al escribir una sentencia para observar cual es el resultado, esta función se usa al final de una sentencia y como dato adicional se puede decir que: _no es necesario poner los paréntesis, el resultado sera igual_.<br>
**`data.select(col("ingreso_laboral").show`**

### Ordenamiento de la Información
Para ordenar la información, es posible usar la función _sort()_, esta nos permite mostrar la información de un dataframe de forma ascendente o descendente, según la especificación de una columna, por defecto se ordenan los valores ascendentemente <br>
**`data.sort(col("ingreso_laboral"))`**<br>
Al igual que SQL, también podemos usar la funcion _DESC_ para ordenar la información de un dataframe descendemente, la facilidad de lenguaje también permite usarlo de diversas formas, como por ejemplo: <br>
* **`data.sort(col("ingreso_laboral").desc)`**
* **`data.sort(desc("ingreso_laboral"))`**

### Filtrar información mediante Condiciones
Para evaluar condiciones, es necesario el uso de la función _where()_, esta nos permite agregar una condición para la consulta como en un lenguaje de programación ordinario, la única diferencia será que para una comparación de datos en igualdad, se usa triple signo igual(_===_) y para la desigualdad se usa (_=!=_) y de igual manera se podra usar los simbolos mayor y menor que y con su igualdad (_>, <,  <=, >=_)<br>
**`data.select("grupo_ocupacion").where($"grupo_ocupacion" === "1 Mestizo")`**

Esta función al igual que las otras se pueden complementar con distintas funciones, como lo es la de seleccionar los valores no nulos, incluirlos, no incluirlos, entre otras. Esto se permite mediante _isNotNull()_, esta devuelve los campos que se encuentren vacíos, generalmente usado dentro de una función de condicional, como lo es el _where()_, por ejemplo si desea encontrar cuales son los valores no nulos de una columna<br>
**`data.select("grupo_ocupacion").where($"grupo_ocupacion".isNotNull)`**<br>

Y en caso contrario, si se desea encontrar que valores son nulos<br>
**`data.select("grupo_ocupacion").where($"grupo_ocupacion".isNull)`**

### Agrupamiento de la información
Se hace uso de la función _groupBy()_, esta nos permite agrupar los valores según el contenido de una columna, muy útil si se desea encontrar la frecuencia de dichos valores, he aquí un ejemplo básico de agrupamiento<br>
**`data.select("grupo_ocupacion","ingreso_laboral").groupBy("grupo_ocupacion")`**

### Seleccionar los datos únicos
Para seleccionar los valores únicos o distintos de una columna es necesario hacer uso de la función _distinct_, la misma nos devuelve los valores dichos valores que hay en la lista o columna<br>
**`data.select("grupo_ocupacion").distinct`**

### Asignar un Alias a una columna
La función _as()_ nos permite usar un alias para una columnas, ojo: _esta función no cambia el nombre de dicha columna del data-set, solo establece un indicador para ella como lo es un alias_<br>
**`data.select(col("grupo_ocupacion").as("gp")).show`**

## Funciones Matemáticas y Estadísticas
### Conteo de datos
Se puede decir de manera básica que un conteo no es mas que una función que suma uno a cada fila de una columna, se podría usar simplemente una funcion de suma pero existe la función _count()_, la cual nos permite sin mayor complicación contar los datos  que existe en el una columna, o incluso en el mismo dataset.<br>
**`data.count()`**<br>
**`data.select("grupo_ocupacion").count`**

### Encontrar el valor Máximo
Podemos hacer uso de la función _max()_ que ofrece la capacidad de evaluar las filas de una columna y de ellas determinar el máximo valor entre todos ellos, por ejemplo si queremos evaluar la persona con mayor edad, basta usar:<br>
**`data.select(max("edad"))`**

### Encontrar el valor Mínimo
Al igual que existe la función para encontrar el valor máximo, existe la función para encontrar el valor mínimo _min()_ y funciona de la misma manera que el máximo, por ejemplo usando el mismo ejemplo anterior, si buscamos la persona con menor edad de un dataset:<br>
**`data.select(min("edad"))`**

### Promedio de datos
Existen dos formas de sacar el promedio o la media de una columna, Spark incorpora la función _mean()_, y  también gracias a su lenguaje de integración, se puede usar la función _avg()_ de MySql, las dos ofrecerán el mismo resultado. por ejemplo con avg():<br>
**`data.select(avg("edad"))`**<br>
Y en caso de querer usar mean:<br> 
**`data.select(mean("edad"))`**

### Suma de datos
Es posible usar la información de un dataframe para realizar una operación matemática como lo son las sumas, esta función por obviedad solo funciona con columnas que contengan datos numéricos<br>
**`data.select("ingreso_laboral").sum("ingreso_laboral")`**

### Análisis estadístico
En Spark es posible usar un análisis estadístico sin la necesidad de escribir cada función que deseamos encontrar, para ello usamos la función _summary()_, que es una recopilación de dichas funciones, por defecto al usarla muestra conteo de datos, valor máximo, valor mínimo, la media, desviación estándar, 25% de datos, 50% de datos y el 75% de datos. Para usarla hay que tener en cuenta que esta función no se aplica a todo el dataFrame, si se realiza esta funcion de esta manera nos provocara un error en el que mostrara todos los resultados como nulos: <br>
> ERROR: **`data.summary`**<br>

Para la consulta correcta hay que especificar las columnas en la que deseamos que realice dicho análisis:<br>

> CORRECTO: **`data.select("anio").summary()`**<br>

Esta, ademas ofrece la posibilidad de  usarla como una función multicolumna, es decir realizar el análisis para varias columnas simultáneamente, y la posibilidad de realizar este análisis para columnas que no sean numéricas, por ejemplo si seleccionamos la columna "genero" con este análisis solo ofrecerá tres resultados, el conteo, el mínimo (mediante la información alfabética) y el máximo (mediante la información alfabética), así también la posibilidad de solo seleccionar campos específicos del summary. Por ejemplo:<br>
* Multicolumna: **`data.select("anio", "genero").summary()`**<br>
* Campos Específicos del Summary: **`data.select("anio", "genero").summary("count", "min")`**

### Análisis de Pares de columnas
Existe la función _stat_, esta permite acceder a funciones estadísticas del dataframe, pero si se usa simultáneamente con la función _crosstab_, permitirá calcular una tabla de frecuencias por pares de las columnas seleccionadas.<br>
**`data.stat.crosstab("anio", "genero")`**

### Tablas Dinámicas (Pivote)
Al igual que el _stat.crosstab_ esta función también calcula una tabla de frecuencias por pares de columnas, pero esta ademas tiene la particularidad de que permite realizar muchas operaciones con el uso de funciones como _avg(), sum(), max(), min()_ e incluso la implementación de algunas mas con el uso de agg(), al contrario del crosstab que solo nos permite contar. <br>
**`data.groupBy("anio").pivot("genero").avg("edad")`**

## Otras Funciones
### Mostrar los resultados de una sentencia (z.show)
Permite visualizar el contenido de un dataframe y configurar la visualización a manera gráfica, existen diversas alternativas como gráficas de pastel, gráficas lineales, gráficas de punto, entre otras, cabe recalcar que: _esta función solo esta disponible para Apache Zeppelin, ya que Spark no cuenta con una interfaz para visualizar los datos_<br>
**`z.show(data)`**

# Bibliografía
Apache Spark(2020). _Class functions._ Recuperado de: https://spark.apache.org/docs/latest/api/java/org/apache/spark/sql/functions.html <br>
Apache Spark(2020). _Scala Doc._ Recuperado de: https://spark.apache.org/docs/latest/api/scala/org/apache/spark/sql/Column.html
