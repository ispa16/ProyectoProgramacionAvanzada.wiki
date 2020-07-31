# Funciones a utilizar
Este apartado se centra especialmente en especificar las funciones o comandos que tuvieron lugar a lo largo del análisis de datos, realizado con las herramientas previamente mencionadas (Apache Spark y Apache Zeppelin).
## Columnas
### ¿Como se señala y se usa la información una columna?
Para seleccionar una columna, o mas astraidamente, mostrar la información de una columna, _Spark_ incluye el uso de funciones del motor de _SQL_, de aquí es posible usar la función select, primeramente hay que determinar cual es el comando o la nomenclatura propia de Spark para señalar una columna, Spark usa tres nomenclaturas para señalar una columna, las tres tendrán el mismo objetivo.
* **x.col()**
* **x.column()**
* **($"")**

He aquí un ejemplo de su uso: **`data.col("ingreso_laboral")`**<br>
Ahora que sabemos cual es la nomenclatura, podemos usar la función SELECT para realizar una consulta de la información de dicha columna, de la siguiente manera:
**`data.select($"ingreso_laboral")`**

O si se desea mostrar la información de varias columnas al mismo tiempo:
**`data.select(col("etnia"), col("area"), $"ingreso_laboral")`**

Hay que distinguir el significado de uso de las funciones Select y _col()_, la diferencia es que col(), permite señalar o apuntar a una columna, dicho señalamiento creara un objeto de tipo Column, en cambio con el select podemos con dicha columna, usar su información para tratarla con diferentes funciones, esta creara un objeto de tipo DataFrame.
De hecho, no es necesario usar la función _col_ dentro de un _SELECT_, la facilidad de lenguaje Spark nos permite señalar directamente la columna usando solo comillas.
**`data.select("ingreso_laboral")`**

## Funciones Básicas de una Columna
### Mostrar la información de una o varias columnas
Con el uso de la función _show()_, podemos denotar cual es el resultado de una sentencia, esto llega a ser útil y esencial por ejemplo escoger una columna para observar su información, o al escribir una sentencia para observar cual es el resultado, esta función se usa al final de una sentencia y como dato adicional se puede decir que no es necesario poner los paréntesis, el resultado sera igual.<br>
**`data.sort(col("ingreso_laboral").desc).show`**

### Ordenamiento de la Información
Para ordenar la información, es posible usar la función _sort()_, esta nos permite mostrar la información de un dataframe de forma ascendente o descendente, según la especificación de una columna, por defecto se ordenan los valores ascendentemente <br>
**`data.sort(col("ingreso_laboral"))`**<br>
Al igual que SQL, también podemos usar la funcion _DESC_ para ordenar la información de un dataframe descendemente, la facilidad de lenguaje también permite usarlo de diversas formas, como por ejemplo: <br>
* **`data.sort(col("ingreso_laboral").desc)`**
* **`data.sort(desc("ingreso_laboral"))`**

### Analizar información mediante Condiciones
Para evaluar condiciones, es necesario el uso de la función _where()_, esta nos permite agregar una condición para la consulta como en un lenguaje de programación ordinario, la única diferencia será que para una comparación de datos en igualdad, se usa triple signo igual(_===_) y para la desigualdad se usa (_=!=_) y de igual manera se podra usar los simbolos mayor y menor que y con su igualdad (_>, <,  <=, >=_)<br>
**`data.select("grupo_ocupacion").where($"grupo_ocupacion" === "1 Mestizo")`**

Esta función al igual que las otras se pueden complementar con distintas funciones, como lo es la de seleccionar los valores no nulos, incluirlos, no incluirlos, entre otras. Esto se permite mediante _isNotNull()_, esta devuelve los campos que se encuentren vacíos, generalmente usado dentro de una función de condicional, como lo es el _where()_<br>
**`data.select("grupo_ocupacion").distinct.where($"grupo_ocupacion".isNotNull)`**

### Agrupamiento de la información
Se hace uso de la función _groupBy()_, esta nos permite agrupar los valores según el contenido de una columna<br>
**`data.select("grupo_ocupacion","ingreso_laboral").groupBy("grupo_ocupacion")`**

### Seleccionar los datos distintos
Para 
Nos devuelve los valores distintos que hay en la lista o columna<br>
**`data.select("grupo_ocupacion").distict`**

## Funciones Matemáticas y Estadísticas
### Conteo de datos
Se puede decir de manera básica que un conteo no es mas que una función que suma uno a cada fila de una columna, se podría usar simplemente una funcion de suma pero existe la funcion _count()_, la cual nos permite sin mayor complicación contar los datos  que existe en el una columna, o incluso en el mismo dataset.
**`data.count()`**<br>
**`data.select("grupo_ocupacion").count`**

### Suma de datos
Es posible usar la información de un dataframe para realizar sumas<br>
`data.select("ingreso_laboral").sum("ingreso_laboral")`



* ## summary()
Realiza un analisis estadistico de todas las columna<br>
`data.summary`

* ## stat()
Permite acceder a funciones de estadísticas para los dataframes<br>
`data.stat`

* ## stat.crosstab()
Calcula una tabla de frecuencias por pares de las columnas dadas.<br>
`data.stat.crosstab("anio", "genero").orderBy("anio_genero")`

* ## pivot()
Al igual que el stat.crosstab esta también calcula una tabla de frecuencias por pares de las columnas dadas, tiene la particularidad de que permite realizar muchas operaciones con el uso de funciones como _avg(), sum(), max(), min()_ e incluso la implementación de algunas mas con el uso de agg(), al contrario del crosstab que solo permite contar. <br>
`data.groupBy("anio").pivot("genero").avg("edad").orderBy("anio").show`

* ## z.show()
Permite visualizar el contenido de un dataframe y configurar la visualizacion, _esta función solo esta disponible para Apache Zeppelin, ya que Spark no cuenta con una interfaz para visualizar los datos_<br>
`z.show(data)`