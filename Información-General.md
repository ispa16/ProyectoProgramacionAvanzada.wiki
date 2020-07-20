# Datos
El archivo a usar para un análisis exploratorio es un texto plano de tipo (.csv), proveído por el docente de la materia de Programación Avanzada, Jorge López. El mismo tiene un peso de aproximadamente 166 MB y con una cantidad total de filas de 622776.

## Origen o Proveniencia
El archivo "Datos_ENEMDU_PEA_v2.csv" fue descargado desde la base de datos de ENEMDU (Encuesta Nacional de Empleo, Desempleo y Subempleo) desarrollada por el INEC (Instituto Nacional de Estadística y Censos) con información acumulada y desarrollada hasta diciembre del año 2019. Siendo la mas actual al día de desarrollo de este proyecto.

## Autenticidad y Confiablidad

<p align="center">
  <img src=https://www.ecuadorencifras.gob.ec/wp-content/uploads/banner%20-INEC.png width="250" height="100"/> 
</p>

Los datos proveídos por el INEC son considerados como información proveniente de una fuente gubernamental constituida por expertos en el desarrollo de análisis estadísticos de la población. La misma ofrece el cumplimiento de decretos sociales de nuestro país y a su vez el cumplimiento de artículos de la constitución de 2008 referente a la la Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP), que garantizan el correcto desarrollo de la misma, contando con todas las firmas de aprobación necesarias para ser calificada como una información valida y consistente. <a href="https://www.ecuadorencifras.gob.ec/institucional/transparencia/">(Para mas información acerca de los controles de eficiencia y transparencia de la misma visite la pagina oficial del INEC)</a>

El INEC es una institución especializada en obtención, desarrollo, control y análisis de datos relevantes de la población ecuatoriana mediante estadísticas, especializada en factores sociales tales como educación, demografía, población, agricultura, entre otros. El análisis de este proyecto se centra en la data obtenida durante el desarrollo de la encuesta para determinar la tasa de empleo, desempleo y subempleo del país (ENEMDU), concretamente desde al año 2015-2019.

## ENEMDU 
La Encuesta Nacional de Empleo, Desempleo y Subempleo (ENEMDU) es una encuesta por muestreo probabilistico orientada a los hogares ecuatorianos con
el fin de "conocer el perfil social, demográfico y económico de la población del país y proporcionar a las autoridades, organizaciones, empleadores y al público en general información actualizada y periódica sobre datos e indicadores confiables relacionados al mercado laboral ecuatoriano". (INEC, 2019) 

Al ser una prueba de muestreo, el análisis de la misma debe ser respaldada por pruebas de significancia estadística para identificar si un valor variante es estadisticamente significativo o si es desechable, es decir es necesario probar una hipótesis planteada con anterioridad para establecer su veracidad.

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

# Bibliografía

INEC (2018). Pruebas de significancia estadística en la Encuesta Nacional de Empleo, Desempleo y Subempleo (ENEMDU). Instituto Nacional de Estadística y Censos, QuitoEcuador.

INEC (2019). _Guia de uso de base de datos homologadas EMENDU._ Recuperado de: https://www.ecuadorencifras.gob.ec/documentos/web-inec/EMPLEO/2019/Septiembre/Guia%20de%20usuario%20bases%20ENEMDU%20homologadas.pdf

INEC (2019). _Indicadores Laborales Marzo 2019._ Recuperado de: https://www.ecuadorencifras.gob.ec/documentos/web-inec/EMPLEO/2019/Marzo/032019_Mercado%20Laboral_final.pdf
