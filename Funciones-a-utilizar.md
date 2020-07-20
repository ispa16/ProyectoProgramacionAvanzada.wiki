# Funciones a utilizar

* ## .col() :
Nos permite seleccionar una columna del data set<br>
`data.col("ingreso_laboral")`

* ## .select() :
Nos permite seleccionar varias columnas del data set<br>
`data.select(col("etnia"), col("area"), $"ingreso_laboral")`

* ## .sort() :
Nos permite ordenar un dataset de forma ascendente o descendente<br>
`data.sort(col("ingreso_laboral").desc);`

* ## .where():
Nos permite agregar una condicion para la consulta<br>
`data.select("grupo_ocupacion").where($"grupo_ocupacion".isNotNull).count`

* ## .distinct :
Nos devuelve los valores distintos que hay en la lista o columna<br>
`data.select("grupo_ocupacion").distict`

* ## .show():
Nos muestra los valores de la consulta<br>
`data.sort(col("ingreso_laboral").desc).show;`

* ## .groupBy()
Nos permite agrupar los valores segun el contenido de una consulta<br>
`data.select("grupo_ocupacion","ingreso_laboral").groupBy("grupo_ocupacion")`

* ## .sum()
Nos permite sumar los valores de una columna<br>
`data.select("ingreso_laboral").sum("ingreso_laboral")

* ## isNotNull
Nos regresa los valores en la columna que no sean nulos es decir que no esten vacios
`data.select("grupo_ocupacion").distinct.where($"grupo_ocupacion".isNotNull)`

* ## .count()
Nos permite contar los elementos que hay dentro de una columna<br>
`data.select("grupo_ocupacion","ingreso_laboral").groupBy("grupo_ocupacion").count`
* ## .summary()
Realiza un analisis estadistico de todas las columna<br>
`data.summary`

* ## .stat()
Permite acceder a funciones de estadistidaca para los dataframes<br>
`data.stat`
* ## .stat.crosstab()
Calcula una tabla de frecuencias por pares de las columnas dadas.
`data.stat.crosstab("anio", "genero").orderBy("anio_genero")`
* ## .pivot()
Agrupa datos procedentes de otro data frame de mayor tamaño
`data.groupBy("anio").pivot("genero").avg("edad").orderBy("anio").show`
* ## z.show()
Permite visualizar el contenido de un data frame y configurar la visualizacion
`z.show(data)`