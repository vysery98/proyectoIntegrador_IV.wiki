# Apache Spark
<br>
<p align="center"> <img src= https://databricks.com/wp-content/themes/databricks/assets/images/spark_logo.png?v=1592569354/>
</p>

## ¿Qué es Apache Spark?
Se puede definir a Apache Spark como un motor de análisis de datos, es decir es un framework de procesar data de propósito general, el mismo es Open Source y su flexibilidad permite la interconexión con otros módulos de Apache como _Hadoop, Hive o Kafka_ y a su vez esta también formado por varios API's que permiten la extensibilidad de uso a la mayoria de programadores. Sus características ofrecen soporte desde analizar datos con SQL hasta la creación de pipelines (Tuberias, una cadena de procesos conectados de forma tal que la salida de cada elemento de la cadena es la entrada del próximo) de machine learning y procesamiento de data en streaming. (Moraleja, 2018)

### ¿Quién creó Apache Spark?
La idea del proyecto Apache Spark fue desarrollada por Matei Zaharia, informático especializado en grandes volúmenes de datos, sistemas distribuidos, y la computación en la nube. Es co-fundador y jefe de tecnología de Databricks, y un profesor asistente de ciencias de la computación en la Universidad de Stanford.
Matei Zaharia desarrolló el código base en la  Universidad de California, Berkeley's AMPLab, después de esto decidió donar el código base de Spark a la Apache Software Foundation. 

Así también se destaca que Apache Spark es una "evolución" del framework Hadoop
> Algunas de las evoluciones que supone Spark frente a su predecesor son el procesamiento en memoria que disminuye las operaciones de lectura/escritura, la posibilidad de análisis interactivo con SQL  (similar a Hive en cierto modo) y la facilidad para interactuar con múltiples sistemas de almacenamiento persistente (Moraleja, 2018).

## ¿Cómo funciona Apache Spark?
Spark usa un sistema de grafos DAG y RDD.
* **DAG (Grafo Acíclico Dirigido):** Tipo de Grafo dirigido que no tiene ciclos, es decir para cada nodo del grafo, no hay camino que comience y finalice en el mismo nodo
* **RDD (Resilient Distributed Dataset):** Permite la operación de grandes cantidades de datos dentro de clusters ( granjas de computadoras unidos entre sí con una red de alta velocidad y que se comportan como si fuesen un único servidor), muchas veces es necesario usar dichos datos, es por ello que se crean objetos de tipo RDD dentro de la memoria cache para mejorar su efectividad y procesamiento (GeekyTheory, 2017).

En pocas palabras lo que da la funcionalidad a spark es que se basa específicamente en el procesamiento de datos evitando el guardado de datos en mayor parte para aumentar su eficiencia, al contrario de _Hadoop_ que era un motor de HDFS(almacenamiento persistente) y de procesamiento llamado MapReduce.


> Spark soporta el flujo de datos acíclico. Cada tarea de Spark crea un DAG de etapas de trabajo para que se ejecuten en un determinado cluster. En comparación con MapReduce, el cual crea un DAG con dos estados predefinidos (Map y Reduce), los grafos DAG creados por Spark pueden tener cualquier número de etapas. Spark con DAG es más rápido que MapReduce por el hecho de que no tiene que escribir en disco los resultados obtenidos en las etapas intermedias del grafo. MapReduce, sin embargo, debe escribir en disco los resultados entre las etapas Map y Reduce (GeekyTheory, 2017) 


## Características de Apache Spark

* Está integrado con Apache Hadoop.
* Trabaja en memoria, con lo que se consigue mucha mayor velocidad de procesamiento.
* También permite trabajar en disco. De esta manera si por ejemplo tenemos un fichero muy grande o una cantidad de información que no cabe en memoria, la herramienta permite almacenar parte en disco, lo que hace perder velocidad. Esto hace que tengamos que intentar encontrar el equilibrio entre lo que se almacena en memoria y lo que se almacena en disco, para tener una buena velocidad y para que el coste no sea demasiado elevado, ya que la memoria siempre es bastante más cara que el disco.
* Nos proporciona API para Java, Scala, Python y R.
* Permite el procesamiento en tiempo real, con un módulo llamado Spark Streaming, que combinado con Spark SQL nos va a permitir el procesamiento en tiempo real de los datos. Conforme vayamos inyectando los datos podemos ir transformándolos y volcándolos a un resultado final.
* Resilient Distributed Dataset (RDD): Usa la evaluación perezosa, lo que significa es que todas las transformaciones que vamos realizando sobre los RDD, no se resuelven, si no que se van almacenando en un grafo acíclico dirigido (DAG), y cuando ejecutamos una acción, es decir, cuando la herramienta no tenga más opción que ejecutar todas las transformaciones, será cuando se ejecuten. Esto es un arma de doble filo, ya que tiene una ventaja y un inconveniente. La ventaja es que se gana velocidad al no ir realizando las transformaciones continuamente, sino solo cuando es necesario. El inconveniente es que si alguna transformación eleva algún tipo de excepción, la misma no se va a detectar hasta que no se ejecute la acción, por lo que es más difícil de debuggear o programar.

* * *

## ¿En donde se utiliza Apache Spark?

Apache Spark está desplazando por completo a Hadoop, aun más debido a que Spark se basa en Hadoop, Apache Spark es la solución líder en el campo del análisis y procesamiento de datos en Big Data y Machine Learning, posee más de mil contribuyentes de más de 250 organizaciones diferentes.

### Las principales ventaja de Apache Spark en Big Data son:

-Velocidad: su diseño se ha enfocado en optimizar el rendimiento en el procesamiento de datos a gran escala, aprovechando conceptos como el procesamiento en memoria y otras optimizaciones. Es una 100 veces más rápido que Hadoop y además consiguió el récord mundial de clasificación de datos a gran escala almacenados en disco.

-Facilidad de uso: dispone de APIs sencillas de utilizar para trabajar con grandes conjuntos de datos. Tiene más de 100 operadores para transformarlos y manipular datos semiestructurados.

-Motor unificado: viene empaquetado con bibliotecas de nivel superior, que incluyen soporte para consultas SQL, transmisión de datos, aprendizaje automático y procesamiento de gráficos. Estas bibliotecas estándar aumentan la productividad del desarrollador y se pueden combinar sin problemas para crear flujos de trabajo complejos.

***

## Instalación de Apache Spark

Primeramente vamos a indicar los requisitos para su instalación de forma local en nuestro computador:

### Requisitos

1. Para la ejecución de Apache Spark es necesario que tenga instalada la Máquina Virtual de Java (JVM, por sus siglas en inglés), según la documentación de Spark funciona con **Java 8 o superior**, para verificar si se tiene instalado y su versión únicamente se debe dirigir a consola y digitar `java -version`.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/verificacionJava.PNG?raw=true" width = "700"> </p>

En este caso empleamos la [versión 8 de Java](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html) y por la arquitectura de nuestro ordenador empleamos la versión de **64 bits**.

Recuerde verificar luego de la instalación que se encuentre disponible en el PATH, adicionalmente también es necesaria la variable de entorno JAVA_HOME apuntando correctamente a la carpeta de instalación de Java.

2. [Scala](https://www.scala-lang.org/download/) en donde igualmente como requisito necesita tener previamente Java 8 JDK instalado y se puede realizar su instalación según la documentación del vínculo enlazado, en este caso únicamente se realizó la descarga de [sbt](https://www.scala-sbt.org/download.html?_ga=2.79633245.895699545.1595206255-894039967.1595206169) que es una herramienta de compilación de código abierto para proyectos tanto de Scala y Java, similar a Maven.

Una vez descargados o instalados los requisitos podemos proceder a la instalación de Apache Spark.

### Instalación y ejecución

#### Instalación

La documentación respectiva respecto a Spark la podemos encontrar desde su [página web](https://spark.apache.org/), en este caso para su instalación debemos dirigirnos a la pestaña _Download_, vamos a fijarnos específicamente en:

![](https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/images/installSpark.PNG?raw=true)

Se deberá seleccionar la versión de su lanzamiento, recomendamos no usar algún versión que contenga la palabra **preview** ya que son versiones de prueba y puede no ser muy estable. Adicionalmente se debe elegir el paquete y podemos proceder al link generado según las especificaciones brindadas donde nos redirigirá al sitio web con el archivo a descargar.

#### Ejecución

Primeramente debemos seleccionar el directorio, ahí es donde procedemos a descomprimir el archivo WinRAR descargado y va a contener elementos como los siguientes según lo descargado que en este caso fue la versión de Spark 2.4.6 con el paquete Hadoop 2.7:

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/captura_carpetaSpark.PNG" width = "700"> </p>

Todo lo que necesitamos para ejecutar nuestra instalación de Apache Spark se encuentra dentro de su carpeta de instalación, específicamente en la carpeta 
denominada _bin_ que es donde se encuentra el archivo para ejecutar nuestro entorno.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/captura_binSpark.PNG" width = "700"> </p>

Procedemos a copiar la ruta del directorio de spark, de la carpeta bin específicamente y nos dirigimos a la misma desde consola con el comando cd, por ejemplo: `cd C:\Users\luisf\spark-2.4.6-bin-hadoop2.7\bin` una vez que nos encontremos en la carpeta digitamos `spark-shell.cmd` y verificamos que se abre correctamente mostrando lo siguiente:

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/ejecucionSpark.PNG" width = "700"> </p>

## Manejo

Como se pudo observar la ejecución de Apache Spark se lo realiza mediante consola por lo que el manejo del mismo funciona de la misma forma, primeramente debemos ejecutar el **spark-shell** desde consola y la ventaja de la misma es que podemos escribir aplicaciones rápidamente según el lenguaje ya que debemos tener en cuenta que Apache Spark puede trabajar en:

* Java
* Scala
* Python
* R
* SQL

Para el presente proyecto se emplea principalmente el lenguaje de programación [Scala](https://docs.scala-lang.org/#). En otras palabras al emplear al framework de Spark la sintaxis que se emplea será según el lenguaje de programación. Vamos a ejemplificar lo dicho, primeramente usaremos como base el dataset extraído del INEC sobre la encuesta ENEMDU.

1. Importamos las librerías, necesitamos de otras librerías para realizar ciertas consultas por lo tanto usamos la sentencia `import` para emplear funciones de tipo sql, en este caso:

* `import sqlContext.implicits._`
* `import org.apache.spark.sql.functions._`
* `import org.apache.spark.sql.types._`

2. Creamos el esquema a emplear declarando la variable mediante `val` e indicamos su estructura:

`val mySchema = StructType(
    Array(
        StructField("id_persona", DecimalType(26, 0), true), 
        StructField("anio", IntegerType, true), 
        StructField("mes", IntegerType, true), 
        StructField("provincia", IntegerType, true), 
        StructField("canton", IntegerType, true), 
        StructField("area", StringType, true), 
        StructField("genero", StringType, true), 
        StructField("edad", IntegerType, true), 
        StructField("estado_civil", StringType, true), 
        StructField("nivel_de_instruccion", StringType, true), 
        StructField("etnia", StringType, true), 
        StructField("ingreso_laboral", IntegerType, true), 
        StructField("condicion_actividad", StringType, true), 
        StructField("sectorizacion", StringType, true), 
        StructField("grupo_ocupacion", StringType, true), 
        StructField("rama_actividad", StringType, true), 
        StructField("factor_expansion", DoubleType, true)
    ));`

3. Leemos el dataset, indicando que tiene encabezado y el delimitador dentro de `.option`, indicamos el directorio de nuestro dataset dentro de `.csv` debido a que el dataset es un archivo separado por comas (csv) y lo relacionamos con el esquema mediante `.schema` indicando aquí el nombre de la variable que le asignamos previamente

`val data = spark
          .read
          .schema(mySchema)
          .option("header", "true")
          .option("delimiter", "\t")
          .csv("C:/Proyecto/Datos_ENEMDU_PEA_v2.csv")`

Y para ejemplificar una consulta dentro del dataset primero vamos a imprimir el esquema del mismo y finalmente consultar **¿CUÁL ES EL GRUPO ÉTNICO CON MENOR REMUNERACIÓN?**:

Luego de correr las sentencias respectivamente se presentan las salidas:

1. `data.printSchema`

![Esquema](https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/spark_ejemplo1.png?raw=true)

2. `data.groupBy("etnia").avg("ingreso_laboral").sort($"avg(ingreso_laboral)").show(1, false)`

![Esquema2](https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/spark_ejemplo2.png?raw=true)

Así mismo podemos usar otras sentencias de tipo Scala empleando el DSL (Domain Specific Language) de SQL, como por ejemplo:

* `.count()`
* `.select()`
* `.distinct()`
* `.desc()`

Esto con el objetivo de aumentar la precisión de las consultas.

# Bibliografía

Macías, M., Gómez, M., Tous, R., & Torres, J. (2016). Introducción a Apache Spark. Editorial UOC.

Apache Spark: una herramienta clave para Big Data. (2020, 7 mayo). unirRevista. https://www.unir.net/ingenieria/revista/noticias/apache-spark-big-data/549204985652/

Apache Spark. (n.d.). Apache Spark. Lightning-fast unified analytics engine. https://spark.apache.org/

