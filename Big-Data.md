En el presente proyecto se centra en el Big Data, pero primeramente debemos entender a qué nos referimos con Big Data.

## Historia

Los orígenes de los grandes conjuntos de datos se remontan a las décadas de los 70 que es donde se empezaron a formar los primeros centros de datos así como el desarrollo de bases de datos relacionales, es decir los conjuntos de entidades con las mismas propiedades. Eso se podría definir como los inicios, sin embargo la cantidad de datos generados se vio en gran aumento especialmente en la redes sociales por la cantidad de datos generadas por los usuarios respectivamente e incluso en otros servicios online.

A partir de esa problemática fue necesario desarrollar Hadoop con el objetivo de poder almacenar y analizar los datos recopilados, actualmente incluso se emplea Spark. Estos marcos de código facilitan el uso de los datos y más aún en la actualidad donde la tecnología es una herramienta indispensable tanto para la comunicación como para la investigación o el entretenimiento por lo que la cantidad de datos recopilados es mucho mayor.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/bigData_redesSociales.png?raw=true" width = "500"> </p>

Esto se puede evidenciar por ejemplo en la plataforma YouTube, en donde inicialmente al usuario le aparece recomendaciones generales pero conforme el usuario realiza búsquedas, visualiza videos, reacciones y comentarios realizados a los mismos la página de inicio se ve afectada en el sentido de que cada que el usuario vuelve a acceder a la plataforma las sugerencias son realizadas en base al historial del usuario, es decir en base a las interacciones y los datos recopilados del usuario incluso para la publicidad mostrada al mismo

***

## Definición

Se hace referencia a una cantidad enorme de datos existentes dentro de un dataset que por lo tanto no es posible capturar o procesar su análisis mediante herramientas convencionales como lo son las bases de datos relacionales, paquetes de visualización, etc. Normalmente el tamaño para considerar al conjunto de datos no está definido, adicionalmente se considera que respecto al tamaño va desde los 30 - 50 Terabytes a varios Petabytes aunque eso no se encuentra definido.

Su complejidad radica en gran parte por los datos generados que se encuentran de forma no estructurada y puede ser necesario complementarlo con datos estructurados para poder procesarlos. Todos estos datos son proporcionados especialmente , como por ejemplo un dataset de una red social como Twitter, Facebook, información brindada por dispositivos, etc. Según la empresa Gartner (s.f) el big data "[...] son activos de información de gran volumen, alta velocidad y/o gran variedad que exigen formas innovadoras y rentables de procesamiento de información que permiten obtener información mejorada, la toma de decisiones y la automatización de procesos".

### Las cinco V del Big Data

La mayoría de los expertos definen el big data mediante estos cinco criterios:

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/V_BigData.png?raw=true" width = "600"> </p>

* **VOLUMEN**: El tamaño para ser considerado Big no está definido por lo tanto respecto al volumen es considerado cuando ya no es posible trabajarlo mediante herramientas convencionales.
* **VELOCIDAD**: Hace referencia al aumento constante de los datos generados con cierta frecuencia y que requieren de una respuesta en tiempo real.
* **VARIEDAD**: Los diferentes formatos en los que se encuentran los datos.
* **VERACIDAD**: Hace referencia a la confiabilidad de los datos
* **VALOR**: El análisis de los datos permite generar estrategias que beneficien a las empresas.

### Herramientas

Aquí se muestra algunas de las herramientas empleadas hasta la actualidad para realizar análisis de Big Data, inicialmente mencionaremos a Hadoop al ser una de las herramientas no convencionales para tratar esta cantidad de datos.

* **HADOOP:** Herramienta de código abierto que permite gestionar, analizar y procesar los datos. Emplea MapReduce, un modelo de programación que da soporte a la computación paralela.
* **NoSQL:** Compensa su falta de garantía sobre la integridad de los datos mediante su escalabilidad y rendimiento.
* **SPARK:** Framework de computación en clúster de código que permite trabajar en diferentes lenguaje, como es el caso de este proyecto que emplea Java, Scala y SQL; también da soporte para Python y R.
* **STORM:** Sistema de código libre que permite procesar flujos ilimitados de datos en tiempo real en cualquier lenguaje de programación.
* **HIVE:** Infraestructura de Data WareHouse construida sobre Hadoop para facilitar la visualización y trabajo sobre los datos contenidos mediante SQL.
* **R:** Lenguaje de programación empleado para el análisis de datos de forma estadística, permite generar gráficos y puede ser integrado con otras bases de datos.
* **D3.js:** Como su extensión lo indica .js pertenece a JavaScript, esta biblioteca emplea visualizaciones interactivas con el usuario sobre datos en navegadores web, mediante HTML, SVG y CSS.

### Funcionamiento

Principalmente se toma en cuenta la cantidad de información acumulada sin olvidar que los datos son variados respecto a su tipo y a su origen según las aplicaciones de las cuales son extraídas. Este proceso consiste en:

* Incorporar los datos
* Procesar los datos
* Verificar que el formato de los datos sea el indicado
* Verificar la disponibilidad de los datos para su uso

Una vez que los datos son obtenidos se requiere de un lugar para su almacenamiento, por su peso es más eficiente almacenarlos en la nube por su compatibilidad con los requisitos tecnológicos actuales y todo esto según la preferencia y los motores de procesamiento necesarios para esta tarea.

Luego procedemos a realizar el análisis de los datos para tener una idea o una visión más completa sobre en que poder centrarse, mientras sea mayor la exploración de datos se puede descubrir más estrategias que implementar tanto para la mejora como para corrección de errores.

Finalmente es posible construir modelos de datos con aprendizaje automático e inteligencia artificial

***

## Tipos de Big Data

Los tipos se dan según su criterio

* Procedencia:
1. Web y Redes Sociales: Información generada por la actividad de los usuarios en las redes sociales o los buscadores.
2. Machine-to-Machine: Datos generados a partir de la comunicación entre sensores inteligentes integrados en objetos de uso cotidiano.
3. Transacciones: Registros de facturación, llamadas o transacción entre cuentas.
4. Biométricos: Generado por tecnología de identificación de personas mediante reconocimiento facial, huellos dactilares, reconocimiento de iris o mediante información genética.
5. Generados por personas: Mediante servicios de comunicación (mensajería o llamadas).
6. Generados por organizaciones: Datos relacionados con medioambiente, estadísticas gubernamentales sobre población, historial clínico, etc.

* Estructura:

1. Semiestructurados: Datos almacenados según una cierta estructura flexible y metadatos definidos, ej: json, csv, etc.
2. No estructurados: No tienen un formato específico, como ficheros de texto o contenido multimedia.

***

## Importancia

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/bigData_empresas.png?raw=true" width = "500"> </p>

Se lo emplea mayormente en empresas esto le permite solucionar problemas que antes no era posible debido a la incapacidad de analizar los datos que requerían, así mismo permite idear nuevas estrategias de negocios en base al análisis, en otras palabras la importancia del big data en las empresas radica en conducir a la decisión más óptima y movimientos de negocio estratégico.

Para tener una mejor idea de la cantidad de datos que deben ser tratados y la importancia de su análisis se puede ejemplificar mediante el área de la salud, específicamente en los hospitales.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/bigData_salud.png?raw=true" width = "500"> </p>

Generalizando, el proceso consiste en: La recolección de la mayor cantidad de datos posibles tantos los que provee el usuario inicialmente brinda para su historial clínico así como los datos que son recolectados de cada cita médica, la frecuencia de los mismos, enfermedades, diagnósticos. Específicamente el proceso es mucho más extenso, empezando por la codificación del material genético para tener un campo más amplio de los antecedentes médicos tanto del usuario como de sus predecesores para en base a este análisis poder identificar la mejor estrategia para prevenir enfermedades especialmente crónicas como es el cuidado de la dieta, identificar posibles alergias a variables del entorno mediante el monitoreo de los usuarios, analizando los datos brindados por los aparatos electrónicos de uso médico como el análisis de patrones de respiración.

<p align = "center"> <img src="https://github.com/Jorgeflowers18/proyectoPAvanzada/blob/master/imagesWiki/BigD_Conclusion.png?raw=true" width = "500"> </p>

En conclusión, el análisis de Big Data ayuda a las organizaciones a aprovechar sus datos para crear nuevas estrategias y abre más oportunidades a la misma ya que podría mejorar las ganancias de la empresa al reducir costos al emplear tecnologías basadas en la nube así mismo por la velocidad de estos software no convencionales permiten dar una respuesta más veloz volviendo a la decisión a tomar más eficaz y finalmente estos datos extraídos dan el aporte de la innovación al encontrar las necesidades de los clientes para permitir ideas nuevas ideas de productos o servicios.

## BIBLIOGRAFÍA

* PowerData, G. (s. f.). Big Data: ¿En qué consiste? Su importancia, desafíos y gobernabilidad. PowerData. https://www.powerdata.es/big-data

* Carisio, E. (s.f.). ¿Qué es Big Data y para qué sirve? Ejemplos de uso. https://blog.mdcloud.es/que-es-big-data-y-para-que-sirve/

* Oracle. (s.f.). ¿Qué es big data? https://www.oracle.com/es/big-data/what-is-big-data.html

* Gartner. (s. f.). Big Data. Glosario de Gartner. https://www.gartner.com/en/information-technology/glossary/big-data#:%7E:text=Big%20data%20is%20high%2Dvolume,decision%20making%2C%20and%20process%20automation.
