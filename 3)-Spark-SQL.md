## Spark SQL
Debido al éxito de Apache Spark desde el año 2013 cuando pasó a ser parte del proyecto Apache se ingeniaron varias ideas para poder seguir incrementando la eficacia de Spark en el manejo de Big Data a través de clusters. 
Por eso para facilitar el manejo de archivos de Big Data se desarrolló un Lenguaje Específico de Dominio o DSL por sus siglas en inglés.

#### Funcionamiento de Spark SQL

Los DataFrames son conjuntos de datos distribuidos y organizados por columnas que pueden ser construidos a partir de diversas fuentes de datos como Cassandra, HIVE, Elastic Search, JDBC, ficheros csv, json, avro, etc. o directamente desde un RDD ya existente. Por explicarlo de una forma más sencilla, los DataFrames son conceptualmente equivalentes a las tablas de una base de datos relacional. Los DataFrames en Spark tienen las mismas capacidades que los RDDs, como por ejemplo su inmutabilidad, en memoria, resilientes, computación distribuida. Además, le aplica una estructura llamada esquema a los datos. La mayor diferencia entre los DataFrames y los RDDs es que los DataFrames, al tener más información sobre la estructura de los datos, permite un mayor nivel de abstracción y técnicas de optimización que no serían posibles con los RDDs.

La API de Spark SQL permite la conexión a las fuentes de origen, obteniendo así los datos y pasando a ser gestionados en memoria mediante Spark.
La mayor abstracción en la API de Spark SQL es el DataFrame. A partir de la versión de Spark 2.0, se fusionaron en una sola API los DataFrames y Datasets, unificando así sus capacidades en el procesamiento de datos a través de sus librerías.

#### ¿Qué ventajas provee Spark SQL?
SQL Spark nos brinda soporte del lenguaje SQL a Spark, con el cual se facilita el manejo abstracto de DataFrames, entonces a través de esto el usuario puede trabajar con el DataFrame en un nivel de abstracción superior creando solicitudes a modos de consultas para que las búsquedas y requerimientos sean mucho más fáciles mezclando comandos para análisis de grandes cantidades de datos de manera más sencilla. 
En si Spark SQL brinda: 
> * El importe de información relacional a través de archivos Parquet o tablas Hive.
> * Hacer consultas SQL en información importada y estructuras de datos abstractas existentes como RDD's.
> * Crear fácilmente RDD's y transformarlos a tablas Hives y archivos Parquet.


## Spark SQL Catalyst Optimizer

### ¿Qué es Catalyst?
Spark SQL fue diseñado con un optimizador llamado Catalyst basado en la programación funcional de Scala. Sus dos propósitos principales son: primero, añadir nuevas técnicas de optimización para resolver algunos problemas con “big data” y segundo, permitir a los desarrolladores ampliar y personalizaran las funciones del optimizador. (Riaza, 2019)
<p align=center>

<img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/catalyst.PNG?raw=true">

</p>

### Componentes de Catalyst
Catalyst posee 2 componentes básicos:
> * Trees
> * Rules

### Tree
El tipo de datos principal en Catalyst son los tree. Cada tree está compuesto por nodes, y cada node tiene un nodetype y cero o más hijos. Estos objetos son inmutables y pueden ser manipulados con lenguaje funcional.
Como ejemplo se muestra el uso de los siguientes nodes:

`Merge(Attribute(x), Merge(Literal(1), Literal(2))`

Donde:

* Literal(value: Int): un valor constante
* Attribute(name: String): un atributo como fila de entrada
* Merge(left: TreeNode, right: TreeNode): mezcla de dos expresiones

### Rules
Los trees pueden ser manipulados usando reglas, que son funciones de un tree a otro tree. El método de transformación aplica la función pattern matching recursivamente en todos los nodos del tree transformando cada patrón al resultado.  A continuación se muestra un ejemplo de regla aplicada a un tree.

`tree.transform {
 case Merge(Literal(c1), Literal(c2)) => Literal(c1) + Literal(c2)
}`
***
## BIBLIOGRAFÍA

What is Spark SQL? (2020, 18 junio). Databricks. https://databricks.com/glossary/what-is-spark-sql

Graña, D. (2017, 28 abril). Apache Spark: Introducción a Spark Sql | | Future Bites. Future Bites. https://bites.futurespace.es/2017/04/28/apache-spark-introduccion-a-spark-sql/

Riaza, M. (2019, 4 diciembre). Spark SQL: Optimizador Catalyst. BI Geek Blog. https://blog.bi-geek.com/spark-sql-optimizador-catalyst/