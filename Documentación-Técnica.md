## Sentencias de programación

En el presente apartado se revisará superficialmente algunas de las sentencias empleadas para el análisis del data-set.

***

### var / val

* `var`: Variable de referencia, se le pueden asignar diferentes objetos siempre que sea del mismo tipo de dato con el que fue declarado var

`var x = 1;`

`x: Int = 1 `

* `val`: Es una referencia constante por lo que no se puede asignar un nuevo objeto a un val que ya se ha asignado.

`var y = 1;`

`y: Int = 1 `  _El valor de y no podrá ser reasignado después.

### import

El emplear esta palabra reservada permite una o más clases de paquetes diferentes, en este caso finalizamos la sentencia con `._` para importar todas las clases de los paquetes especificados.

* `import org.apache.spark.sql.types._`
* `import sqlContext.implicits._`
* `import org.apache.spark.sql.functions._`

### StructType

Objeto que puede ser usado gracias a la importación realizada previamente `org.apache.spark.sql.types._`. Recibe como parámetros los campos, en este caso dentro de `Array` para indicar su tipo de estructura y finalmente se establecerá el esquema dentro un objeto `StructField` que al mismo tiempo recibe tres parámetros, primero el nombre que se le va a asignar a ese campo, luego el tipo de dato a contener y finalmente indicar si puede recibir datos nulos (true/false).

`val Schema = StructType( Array( StructField("id_persona", DecimalType(26, 0), true), StructField("anio", IntegerType, true), StructField("mes", IntegerType, true), StructField("provincia", IntegerType, true), StructField("canton", IntegerType, true), StructField("area", StringType, true), StructField("genero", StringType, true), StructField("edad", IntegerType, true), StructField("estado_civil", StringType, true), StructField("nivel_de_instruccion", StringType, true), StructField("etnia", StringType, true), StructField("ingreso_laboral", IntegerType, true), StructField("condicion_actividad", StringType, true), StructField("sectorizacion", StringType, true), StructField("grupo_ocupacion", StringType, true), StructField("rama_actividad", StringType, true), StructField("factor_expansion", DoubleType, true) ));`

### spark

API de Spark en este caso empleado para manejar la data a través de sus funciones
* `.read`: Lectura del archivo, incluye `.schema` que a su vez recibe como parámetro un esquema, permitiendo enlazarlos.
* `.option`: Indicamos más detalles del documento dentro de los parámetros, por ejemplo `("header", "true")` para indicar que el documento posee encabezado y así mismo `("delimiter", "\t")` para especificar el separador.
* `.csv`: Incluye la ruta en la que se encuentra el documento que en este caso fue importado a los archivos de databricks.

`val data = spark.read.schema(Schema)
                .option("header", "true")
                .option("delimiter", "\t")
                .csv("/FileStore/tables/Datos_ENEMDU_PEA_v2-2.csv")`

### where

La cláusula where sirve como filtro en base a una condición establecida, empleando operadores de comparación como: >, <, <=, >=, ===, !=. En el ejemplo a presentar por ejemplo únicamente tomará en cuenta las fila del DataFrame en donde en base a la columna "área" pertenezcan solo al área Urbana o la Rural incluyendo más de una operación empleando los operadores and (`&&`) o empleando el or (`||`). Empleando el operador _and_ tiene que cumplir todas las condiciones mientras que en el operador _or_ será mostradas las columnas que cumplan cualquiera de las condiciones propuestas.

Añadimos la columna de la siguiente forma `$"area"` para volverla objeto de tal forma que sea manejable.
`val dataUrbano = data.where($"area" === "1 - Urbana" || $"area" === "1 - Urbana")`

### select

Selecciona en base al parámetro recibido, en este caso mostrará de las filas únicamente la columna indicada en el parámetro

`dataUrbano.select("anio")`

### groupBy()

Sirve para agrupar valores similares en base a un parámetro, en este caso las agrupa por año.

`dataUrbano.select("anio").groupBy("anio")`

### count()

Realiza un conteo secuencial de los datos existentes en base a un parámetro recibido, en este caso hace un conteo de cada agrupación por año.

`dataUrbano.select("anio").groupBy("anio").count()`

### orderBy()

Ordena el resultado en base al criterio que reciba, en es te caso en base a la columna _anio_, por defecto ordena de forma ascendente.

Ordenación ascendente:

`dataUrbano.select("anio").groupBy("anio").count().orderBy($"anio")`

Ordenación de forma descendente, se añade la sentencia `.desc`:

`dataUrbano.select("anio").groupBy("anio").count().orderBy($"anio".desc)`

### print

Imprime un resultado por consola, indicando los datos a presentar en la salida dentro de los paréntesis.

* `println("Hola mundo")` -> Imprime como salida **Hola mundo** y realiza un salto de línea al final.

* `printf("%s\t%s\n", "Hola", "mundo")` -> Este tipo de print puede ser usado para dar un formato más detallado a la salida, inicialmente se indica la salida mediante formato y después recibe como parámetros valores que sean del mismo tipo de dato indicado inicialmente.

%s: Cadena %d: Entero %f: Doble \n: Salto de línea \t: Tabulador

### Parsing de datos

Hace referencia a la conversión de un tipo de dato a otro, por ejemplo convertir un dato entero a un tipo doble

`dato.toDouble()`

### show 

Muestra en pantalla los datos obtenidos del DataFrame

`dataUrbano.select("anio").groupBy("anio").count().orderBy($"anio").show(false)`

Dejando únicamente show() no muestra el texto completo de algunos datos, al incluir como parámetro false mostrará el texto completo, si se desea visualizar más datos de los que permite por defecto se debe especificar la cantidad, por ejemplo `.show(30, false)`

### display

Databricks permite una variedad de visualizaciones además de un cuadro mediante la función `display`, permite elegir el tipo de salida, los colores así como permite la visualización de DataFrames, Imágenes, y Structured Streaming DataFrames.

Por ejemplo:

`diamonds_df = spark.read.csv("/databricks-datasets/Rdatasets/data-001/csv/ggplot2/diamonds.csv", header="true", inferSchema="true")`

`display(diamonds_df.select("color","price").groupBy("color").agg(avg("price")))`

### stat.crosstab

Permite la combinación de dos tablas del DataSet.

### pivot

Función similar a crosstab, diferenciándolo en que permite la combinación tanto de dos tablas o de más tablas del DataSet.

### agg

Función de agregación

### avg

Función para calcular el promedio de una columna

### max

Selecciona el valor cuantitativo más alto de una columna

`dataUrbano.max("ingreso_laboral")`

### min

Selecciona el valor cuantitativo más alto de una columna

`dataUrbano.min("ingreso_laboral")`
***
## Consultas SQL con Spark
Es posible realizar consultas SQL con las propias sentencias SQL pero en Spark, esto se puede gracias a la siguiente sentencia:

`spark.sql("""
   *Consulta en SQL*
""")
    .where ("*Condiciones del where SQL*")
    .show(false)`

Gracias a esta estructura se le da la posibilidad a una persona que tenga conocimientos en SQL sentirse más cómodo y realizar las consultas con mayor facilidad.
Para hacer esto primero se requiere haber cargado un dataframe, luego de tener el dataframe se lo tiene que convertir en una Vista o tabla para poder ser consultado con el intérprete de SQL, se utiliza la siguiente sentencia `*dataframe.CreateOrReplaceView("*NombreVista*")*`, de esta manera cuando escribamos las sentencias SQL se pondrá en el *FROM* el nombre de la vista que se creó. Se tiene que tomar en cuenta que la consulta realizada a través de este método ya no es un dataframe, es solo una salida.