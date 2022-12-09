# Riego-Gabiente-de-Cultivo-Interactivo

## Integrantes

- James Mauricio Daza Obando
- Julián Andrés Silva Cuadros
- Ivan Leonardo Tamayo Pérez

## Introducción

El grupo de riego es el encargado de suministrar agua a la planta según sus requerimientos específicos, así como también se encarga de proporcionar los nutrientes básicos necesarios para el correcto desarrollo y crecimiento de la misma.

Se llevará a cabo el método de fertirriego, el cual consiste en suministrar los fertilizantes requeridos por la planta en conjunto con el agua de riego [[1]](https://www.gob.mx/siap/articulos/el-fertirriego). Este método presenta varias ventajas, entre las cuales se encuentran [[2]](https://www.fao.org/3/a1374s/a1374s02.pdf):

- Se aprovecha un 90% - 95% del agua.
- El agua no se extiende más allá de los límites, como con el uso de aspersores.
- Es más fácil adaptar el sistema a las dimensiones del gabinete propuesto.
- Reduce las enfermedades del follaje y de los frutos al no mojar la planta.
- La aplicación conjunta de los nutrientes con el agua de riego disminuye las pérdidas por lixiviación, incrementa la disponibilidad de los nutrientes y economiza la mano de obra requerida para la aplicación de los fertilizantes.

De manera general, la planta necesita 3 nutrientes esenciales: Nitrógeno, Fósforo y Potasio. Las cantidades y proporciones se ilustran de mejor manera a continuación [[3]](https://growithjane.com/es/nutrientes-cannabis-plantas/):

<p align="center">
<img src="https://user-images.githubusercontent.com/83550103/196980023-6099449b-d413-4aeb-ad55-e0dc73fded72.png" width="300">
</p>

## Diagramas

### Diagrama Físico

El siguiente diagrma consta de 3 tanques pequeños para el almacenamiento de fertilizantes, un tanque principal en el cual se almacenara la mezcla entre agua y dosis de fertilizante, 3 bombas peristalticas las cuales permitiran hacer una dosificacion mas precisa de los fertilizantes, y 2 electrovalvulas las cuales permitiran el llenado del tanque principal y la activación del riego por goteo.

#### Ubicación de las PCBs y Actuadores

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197365798-eb05c0c2-0d9e-4455-b4ed-67e99c3083cf.jpg" width="800">
</p>

#### Distribución Tanques de Riego y Fertilizantes

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197365835-40954c4b-5103-446d-bd2d-cad29684ef59.jpg" width="800">
</p>


### Diagrama Funcional

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197366864-a2e8c7bf-1ff4-4403-8b10-509d1a9333b7.jpg" width="800">
</p>



### Diagrama de Flujo

El diagrama de flujo construido resume la rutina para aplicar el fertilizante y realizar el regado de  la planta respectiva. Es importante mencionar que la activación de esta rutina depende directamente del orquestador principal de todo el gabinete de cultivo, y que además esta rutina tiene como entradas el nivel de agua necesario y el fertilizante que necesita la planta. Esta rutina de una manera general consiste de cuatro partes principales, una de confirmación, una de selección de fertilizante, una de activación de goteo y por último una de llenado de tanque. 

En primer lugar define si es necesario realizar el resto de la rutina o esperar hasta un siguiente día y luego define si es necesario aplicar fertilizante y de qué tipo. En segundo lugar la función de seleccionar fertilizante agrega el fertilizante al tanque principal según lo definido por la entrada. En tercer lugar, la función activar goteo realiza el goteo completo de la mezcla que se halla en el tanque principal. Y por último, la función   Activado llenado de tanque, se encarga de que el tanque quede con un nivel de agua desaseado al final de la rutina.

Para una visualización general de todo el sistema del gabinete se recomienda entrar en el siguiente [enlace](https://prezi.com/view/4d9pep3KKW4OjUml6vt5/).


## Gestión de Tiempos
A continuación se presenta el diagrama de Gant donde se ilustra la gestión de tiempos del sistema de riego por goteo.

<p align="center">
<img src="https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/blob/b136ca19fd5e220421e10f5fd53422f8ebc9c9c9/Imagenes/Gant_2.png" width="800">
</p>

**Humedad límite y dosificación de macronutrientes**

Los macro-nutrientes esenciales para la planta de cannabis son el nitrógeno, potasio y magnesio como se ilustra a continuación con su respectiva cantidad [[4]](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiyrdPK2Jj7AhWuRTABHSD2B5YQFnoECAwQAQ&url=http%3A%2F%2Fwww.drcalderonlabs.com%2FCultivos%2FCannabis%2FLineamientos%2520en%2520Nutricion%2520para%2520el%2520Cultivo%2520de%2520Cannabis.pdf&usg=AOvVaw1CYOLgIoI6Ftimq9Ajh8cU).

<p align="center">
<img src="https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/blob/1dc95ed2e3b1853ab07893cc2a35e99fb163e02c/Imagenes/macronutrientes.png" width="800">
</p>


Por ende, De acuerdo con las necesidades de Carbonato de Calcio y Magnesio, dadas en la demanda nutricional de las plantas, con un consumo promedio de 2 lts de agua por metro cuadrado día, necesitaremos 0.8 gr de Dolomita por mt2/día, lo cual para 120 días de ciclo de
cultivo representa 96 gr/mt2, es decir 960 kg/ha para el ciclo de 120 días [[5]](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiyrdPK2Jj7AhWuRTABHSD2B5YQFnoECAwQAQ&url=http%3A%2F%2Fwww.drcalderonlabs.com%2FCultivos%2FCannabis%2FLineamientos%2520en%2520Nutricion%2520para%2520el%2520Cultivo%2520de%2520Cannabis.pdf&usg=AOvVaw1CYOLgIoI6Ftimq9Ajh8cU).

<p align="center">
<img src="https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/blob/1dc95ed2e3b1853ab07893cc2a35e99fb163e02c/Imagenes/dosis.png" width="800">
</p>

## Normas

**Normas para Sistemas de Riego**

- Los fertilizantes y su uso. (FAO,ifa)
- Manual de normas técnicas colombianas para sistemas de riego y drenaje adoptado en la res. 00132 de 2021 del ministerio de agricultura.

## Conclusiones de funcionamiento

* Para lograr una mayor exactitud en la dosificacion de los fertilizantes, se debe hacer uso de una bomba peristaltica.
* Se debe mejorar la integración del modulo del reloj de tiempo real, de tal manera que sea posible llamar a la función de riego cada 24 horas.
* Se debe asegurar una mejor distribución y mayor protección  en las conexiones entre la tarjeta y las bombas, es posble realizar esto a traves de la implementacion de canaletas en los respectivos cables.

## Referencias

[1]    Servicio de Información Agroalimentaria y Pesquera, “El fertirriego”, Gobierno de México, 2016. Disponible en: [https://www.gob.mx/siap/articulos/el-fertirriego](https://www.gob.mx/siap/articulos/el-fertirriego)

[2]	Anónimo, “Manual Técnico Buenas Prácticas Agrícolas –Bpa– en La Producción De Tomate Bajo Condiciones Protegidas”, sF. Disponible en: [https://www.fao.org/3/a1374s/a1374s02.pdf](https://www.fao.org/3/a1374s/a1374s02.pdf)

[3]    Alicia, “Nutrientes para las plantas de cannabis: guía para principiantes”, Grow With Jane, 2021. Disponible: [https://growithjane.com/es/nutrientes-cannabis-plantas/](https://growithjane.com/es/nutrientes-cannabis-plantas/)

[4]    Marschner H (1995) Mineral Nutrition of Higher Plants, 2nd Ed.; New York, NY: Academic Press.

[5]   Hoagland, D.R. and Arnon, D.I. (1950) The Water-Culture Method for Growing Plants without Soil.
California Agricultural Experiment Station, Circular-347.


