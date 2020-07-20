# Funciones a utilizar

* ## .col()
Nos permite seleccionar una columna del data set, se pueden usar diferentes nomenclaturas para seleccionar la columna tal como el .col("") o el signo  ($"")<br>
`data.col("ingreso_laboral")`

* ## .select()
Nos permite seleccionar varias columnas del dataset<br>
`data.select(col("etnia"), col("area"), $"ingreso_laboral")`

* ## .sort()
Nos permite ordenar la información de un dataset de forma ascendente o descendente, por defecto se ordenan los valores ascendentemente<br>
`data.sort(col("ingreso_laboral"))`

* ## .desc
Se puede implementar de diferentes formas, pero su objetivo es mostrar la información de un dataframe de forma descedente.<br>
`data.sort(col("ingreso_laboral").desc);`

* ## .where()
Nos permite agregar una condición para la consulta<br>
`data.select("grupo_ocupacion").where($"grupo_ocupacion".isNotNull).count`

* ## .distinct
Nos devuelve los valores distintos que hay en la lista o columna<br>
`data.select("grupo_ocupacion").distict`

* ## .show()
Nos muestra los valores de la consulta<br>
`data.sort(col("ingreso_laboral").desc).show`

* ## .groupBy()
Nos permite agrupar los valores segun el contenido de una consulta<br>
`data.select("grupo_ocupacion","ingreso_laboral").groupBy("grupo_ocupacion")`

* ## .sum()
Nos permite sumar los valores de una columna<br>
`data.select("ingreso_laboral").sum("ingreso_laboral")`

* ## isNotNull
Nos regresa los valores en la columna que no sean nulos es decir que no esten vacios, generalmente usado dentro de un condicional, como lo es el _where()_<br>
`data.select("grupo_ocupacion").distinct.where($"grupo_ocupacion".isNotNull)`

* ## .count()
Nos permite contar los elementos que hay dentro de una columna<br>
`data.select("grupo_ocupacion","ingreso_laboral").groupBy("grupo_ocupacion").count`

* ## .summary()
Realiza un analisis estadistico de todas las columna<br>
`data.summary`

* ## .stat()
Permite acceder a funciones de estadísticas para los dataframes<br>
`data.stat`

* ## .stat.crosstab()
Calcula una tabla de frecuencias por pares de las columnas dadas.<br>
`data.stat.crosstab("anio", "genero").orderBy("anio_genero")`

* ## .pivot()
Al igual que el stat.crosstab esta también calcula una tabla de frecuencias por pares de las columnas dadas, tiene la particularidad de que permite realizar muchas operaciones con el uso de funciones como _avg(), sum(), max(), min()_ e incluso la implementación de algunas mas con el uso de agg(), al contrario del crosstab que solo permite contar. <br>
`data.groupBy("anio").pivot("genero").avg("edad").orderBy("anio").show`

* ## z.show()
Permite visualizar el contenido de un dataframe y configurar la visualizacion, _esta función solo esta disponible para Apache Zeppelin, ya que Spark no cuenta con una interfaz para visualizar los datos_<br>
`z.show(data)`