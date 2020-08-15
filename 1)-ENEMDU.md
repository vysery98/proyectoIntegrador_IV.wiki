## ¿Qué es ENEMDU?

El Instituto Nacional de Estadística y Censos – INEC, entre sus Operaciones Estadísticas, cuenta con la Encuesta Nacional de Empleo, Desempleo y Subempleo-ENEMDU. Esta encuesta tiene como objetivo identificar a la población mayor de 10 años del país, que forma parte de la
población económicamente activa, considerando diversos perfiles entre los que
destacan: sexo, edad, grupo de ocupación, rama de actividad, categoría de
ocupación, y nivel de instrucción.

Normalmente para la aplicación de esta encuesta a nivel nacional se definen áreas para seleccionar muestras, según el documento de "Metodología del diseño muestral de la encuesta nacional de empleo y desempleo ENEMDU": 


>_"El proceso de estratificación consiste en la aplicación de técnicas multivariadas que
permiten asignar cada UPM del país en una de las categorías llamadas “estratos”. Estos estratos agrupan a su interior UPM “similares” con respecto a los indicadores elegidos previamente. El proceso de estratificación se sustenta en el algoritmo de las k-medias para variables continuas. Una vez definido el número óptimo de estratos para cada uno de los dominios establecidos, se ha caracterizado los estratos utilizando para ello las variables utilizadas en el proceso. El propósito es asociar las características de los estratos a un nivel determinado de bienestar en una escala categórica (bajo, medio, y alto)."_

Por lo tanto mediante esta discriminación de la población ecuatoriana mediante la creación de muestras, se puede obtener una cantidad de datos suficientemente grande para poder inferir la situación en ciertas áreas del Ecuador, por ejemplo varios de los datos obtenidos mediante la generación de esta encuesta se traducen al formato .csv (Comma Separated Values o CSV) para su fácil manejo y poder de esta manera compartirlo con otras instituciones mediante el Ministerio de Educación.

Gracias a este mecanismo hemos podido tener acceso a mas de  600 000 datos de personas encuestadas por el INEC con la encuesta ENEMDU, con esta información guardada en un archivo con formato CSV podemos hacer un Análisis Exploratorio de Datos o EDA por su siglas en inglés. 

Este EDA se va a realizar conforme los conocimientos adquiridos en el curso de Programación Avanzada en el lenguaje de programación Scala conjunto con el conocimiento del DSL para el mismo lenguaje el cual integra ayuda para el manejo de información del lenguaje SQL.

### Características
* **Nombre de la operación:** Encuesta Nacional de Empleo, Desempleo y Subempleo

* **Población Objetivo:** Personas de 5 años y más de edad, residentes en los hogares del Ecuador, exceptuando la población que reside en viviendas colectivas, viviendas flotantes y sectores con población indigente

* **Unidad de observación:** Todas las viviendas particulares ocupadas que se encuentran en territorio nacional

* **Unidad de análisis:** Personas de 15 años y más

* **Cobertura geográfica:** La cobertura de la ENEMDU es a nivel nacional, por área geográfica (urbano y rural) en todas las provincias del Ecuador.

* **Tipo de muestreo:** El muestreo es probabilístico y bi-etápico; la Unidad Primaria de Muestreo (UPM) es el conglomerado y la Unidad Secundaria de Muestreo (USM) son las viviendas ocupadas.

* **Desagregación de la información:** La información que genera la ENEMDU se desagrega a nivel geográfico por: área de residencia (urbano y rural), Quito Guayaquil, Cuenca, Machala y Ambato. Para las encuestas de diciembre desde 2007 a 2017 la información se desagrega también a nivel de provincias.

* **Comparabilidad de la serie histórica:** La información estadística de la ENEMDU es comparable desde junio 2007.

***

### Definiciones
**_PERSONAS CON EMPLEO:_** Personas de 15 años y más que, durante la semana de referencia, se dedicaban a alguna actividad para producir bienes o prestar servicios a cambio de remuneración o beneficios.

**1. Empleo adecuado/Pleno:** Personas con empleo que, durante la semana de referencia, perciben ingresos laborales iguales o superiores al salario mínimo, trabajan igual o más de 40 horas a la semana, independientemente del deseo y disponibilidad de trabajar horas adicionales. También forman parte de esta categoría, las personas con empleo que, durante la semana de referencia, perciben ingresos laborales iguales o superiores al salario mínimo, trabajan menos de 40 horas, pero no desean trabajar horas adicionales.

**2. Subempleados:** Personas con empleo que, durante la semana de referencia, percibieron ingresos inferiores al salario mínimo y/o trabajaron menos de la jornada legal y tienen el deseo y disponibilidad de trabajar horas adicionales. Es la sumatoria del subempleo por insuficiencia de tiempo de trabajo y por insuficiencia de ingresos.

* **1. Subempleo por insuficiencia de tiempo de trabajo:** Son personas con empleo que, durante la semana de referencia, trabajan menos de 40 horas efectivas a la semana, y perciben ingresos laborales iguales, superiores o inferiores al salario mínimo y desean y están disponibles para trabajar horas adicionales. 
* **2. Subempleo por insuficiencia de ingresos:** Son personas con empleo que, durante la semana de referencia, perciben ingresos laborales inferiores al salario mínimo, trabajan igual o más de 40 horas, y desean y están disponibles para trabajar horas adicionales.

**3. Empleo no remunerado:** Lo conforman aquellas personas con empleo que, durante la semana de referencia, no perciben ingresos laborales. En esta categoría están los trabajadores no remunerados del hogar, trabajadores no remunerados en otro hogar y ayudantes no remunerados de asalariados/jornaleros.

**4. Otro empleo no pleno:** Son personas con empleo que, durante la semana de referencia, percibieron ingresos inferiores al salario mínimo y/o trabajaron menos de la jornada legal y no tienen el deseo y disponibilidad de trabajar horas adicionales.

**5. Empleo no clasificado:** Son aquellas personas empleadas que no se pueden clasificar como empleados adecuados, inadecuados, o no remunerados por falta de información en los factores determinantes. Se construye como residuo del resto de categorías.

**_DESEMPLEADOS:_** Personas de 15 años y más que, en el período de referencia, no estuvieron Empleados y presentan ciertas características: i) No tuvieron empleo, no estuvieron empleados la semana pasada y están disponibles para trabajar; ii) buscaron trabajo o realizaron gestiones concretas para conseguir empleo o para establecer algún negocio en las cuatro semanas anteriores.

**1. Desempleo abierto:** Personas sin empleo, que no estuvieron empleados en la semana pasada y que buscaron trabajo e hicieron gestiones concretas para conseguir empleo o para establecer algún negocio en las cuatro semanas anteriores a la entrevista

**2. Desempleo oculto:** Personas sin empleo, que no estuvieron empleados la semana pasada, que no buscaron trabajo y no hicieron gestiones concretas para conseguir empleo o para establecer algún negocio en las cuatro semanas por alguna de las siguientes razones: tiene un trabajo esporádico u ocasional; tiene un trabajo para empezar inmediatamente; espera respuesta por una gestión en una empresa o negocio propio; espera respuesta de un empleador o de otras gestiones efectuadas para conseguir empleo; espera cosecha o temporada de trabajo o piensa que no le darán trabajo o se cansó de buscar.

## BIBLIOGRAFÍAS
ENEMDU – Ministerio de Educación. (2018). Ministerio de Educación. https://educacion.gob.ec/enemdu/

METODOLOGÍA DEL DISEÑO MUESTRAL DE LA ENCUESTA NACIONAL DE EMPLEO Y DESEMPLEO ENEMDU. (2019). https://www.ecuadorencifras.gob.ec/documentos/web-inec/EMPLEO/archivos_ENEMDU/Metodologia_Disenio_Muestral-ENEMDU.pdf