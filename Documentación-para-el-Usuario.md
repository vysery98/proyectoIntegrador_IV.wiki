# Introducción
En esta página de la documentación se detallará el proceso que se siguió para la obtención de las respuestas y gráficas presentadas en la página web _*proyectopavanzada.wordpress.com*_ obtenidas desde el csv con la información de la encuesta ENEMDU registrada desde el año 2015 hasta el año 2019.

## Proceso para leer la información
Después de haber accedido a [Apache Spark](https://github.com/Jorgeflowers18/proyectoPAvanzada/wiki/Apache-Spark) mediante Databricks o descarga, se proceden a importar las librerias necesarias para realizar el análisis de datos mediante Spark SQL, ya que Spark maneja la información mediante una estructura abstracta llamada dataframes se procede a cargar los datos con una estructura específica, la cual ayudará a la máquina a cargarlos mas rápido. Si se siente atraído a el manejo de Spark revise los siguientes enlaces [ Sentencias de programación con Spark](https://github.com/Jorgeflowers18/proyectoPAvanzada/wiki/Sentencias-de-programación), [Spark SQL](https://github.com/Jorgeflowers18/proyectoPAvanzada/wiki/Spark-SQL). Después de haber obtenido el dataframe se procede a separar por áreas para así obtener 2 dataframes para reducir el trabajo por área, además para obtener un resultado más claro y más interesante.

## Generación de consultas
Sabiendo la pregunta que nos interese o para saciar alguna duda que se tenga se puede iniciar una consulta con Spark, se tiene que tener en cuenta realizar estas consultas es bastante sencillo, ya  que en si las palabras utilizadas para consultas no difieren mucho de las palabras que se usan comúnmente.

## Consultas realizadas
* *¿Cuál es la población económicamente activa registrada en el área rural y en la urbana en los años 2015 al 2019?*

Para esta consulta lo que se hace es obtener la columna del año, luego se agrupa, es decir se van contando los valores que no se repiten y se ven juntando, luego de esto se cuentan todas las filas que se juntaron por cada valor único.

* *¿En que área, se encuentra la mayor concentración de ciudadanos sin ningún tipo de instrucción?* 

Esto se obtiene mediante la discriminación de la columna que contiene los tipos de instrucción, ya que nos interesa saber cuantas personas no poseen ningún tipo de instrucción se debe ordenar a la máquina que busque coincidencias con el texto _"01 - Ninguno"_ ya que así es como se registra los que no poseen ningún tipo de instrucción. Y luego se cuenta cuantos registros coinciden con estos en cada gráfica.

* *¿Cuál es el porcentaje de personas que registran mensualmente ingresos superiores a 1 000 dólares por área?*

Para obtener los porcentajes simplemente se realiza una discriminación, revisando que personas han obtenido ingresos mayores a 1 000 dólares y luego de eso a esos datos se los cuenta y se los divide por el total de los datos por área, es decir para cada área, con esa fórmula simple, la cual es una regla de tres, se obtiene el promedio y se lo puede presentar.

* *¿En qué grupo de ocupación se concentra la mayor cantidad de personas sin ningún tipo de preparación?*

En esta consulta se da un poco más de trabajo a la máquina, debido a que se debe seleccionar la columna de grupos de ocupación en cada una de las áreas y luego de eso comparar cuales son las filas coincidentes en la columna nivel de instrucción con el texto _"01 - Ninguno"_. Después de haber filtrado estos datos se necesita agruparlos por los valores únicos de la columna grupo de ocupación para contarlos y luego ordenarlos por la cantidad obtenida del conteo para una respuesta más clara.

* *¿Cuál es el nivel de instrucción que registra en promedio más ingresos a través de los años?*

Para realizar esta consulta se eleva un poco más el nivel de complejidad, ya que primero se realiza un agrupamiento por la columna  de año, para que se agrupe de manera abstracta por cada valor único de esa columna, luego con una palabra propia del DSL, es decir el lenguaje que se diseñó propio para Scala de SQL, se realiza una acción que mezclará el agrupamiento con la columna escogida la cual será nivel de instrucción, la palabra reservada es .pivote Después de realizar eso se obtiene un objeto diferente a lo que conocemos como dataframes, se obtiene un dataset, por lo tanto es necesario realizar una acción propia de los datasets, la cual en este caso es _*agg*_, para agregar una nueva columna y poder ser ordenada, ya que con esa sentencia ya se creó de manera normal un dataframe.