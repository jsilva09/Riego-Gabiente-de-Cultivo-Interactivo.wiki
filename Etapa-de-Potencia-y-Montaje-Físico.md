## [Esquemáticos](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Placa%20Proyecto%20Final) 

Para el diseño de la placa que contiene la etapa de potencia del sistema de riego se utilizó el software KiCad. Cada uno de los esquemáticos de los circuitos, así como la placa final, se encuentran a continuación:


### Esquema Circuito de Potencia

El esquema general del sistema se encuentra a continuación. A su izquierda se encuentra el conector RJ45 que se utiliza para recibir las 5 señales de control de las bombas (3) y las electroválvulas (2) junto con su respectiva tierra, señales que vienen directamente de la unidad de procesamiento central. Cabe resaltar que dicha tierra es una tierra digital debido a la naturaleza de datos que se están transmitiendo por el cable. Además, al ser señales de on/off no es necesario emplear ningún protocolo para transmitir la información a través de dicho cable.

En la parte derecha se encuentran las entradas de alimentación del sistema, las cuales corresponden a una bornera para la alimentación de 12 voltios de las electroválvulas y una bornera para la alimentación de 5 voltios que utilizan todos los circuitos internos. Cabe destacar que estos 5 voltios se obtienen de un [conversor de 12 a 5 voltios](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/wiki/Materiales-Requeridos#conversor-dc-dc-de-12-a-5v). Además, se incluyó una bobina en las entradas de alimentación para mitigar el ruido.

En la parte superior se encuentra la parte correspondiente a las bombas peristálticas, en la cual se reciben las 3 señales de control y su tierra digital, por un lado, y por el otro la alimentación con su respectiva tierra analógica. A la salida se obtiene la orden de activación de las bombas, la cual se obtiene por medio de una bornera para cada bomba. El esquema del circuito interno se muestra en la siguiente sección. En la parte inferior se encuentra la parte correspondiente a las electroválvulas, en la cual se reciben las 2 señales de control y su tierra digital, por un lado, y por el otro la alimentación con su respectiva tierra analógica. A la salida se obtiene la orden de activación de las electroválvulas, la cual, al igual que con las bombas, se obtiene por medio de una bornera para cada electroválvula. Cabe aclarar que el esquema del circuito interno es muy similar al utilizado para las bombas, con la adición del voltaje de alimentación de 12 voltios.

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/200238082-e1ed5f7d-820f-4e3c-b002-efd0cdd8daae.jpg" width="900">
</p>




### Esquema Circuito Para el Uso de las Bombas

En este caso, el circuito utilizado para gestionar el estado de las bombas se compone de una etapa de switcheo, una etapa de protección y una etapa que indica el estado del actuador. La etapa de switcheo es un circuito básico que utiliza una resistencia, un transistor y un diodo para conmutar un relé por medio de la señal de control de entrada. La etapa de protección consiste en una bobina en la entrada de alimentación (ilustrada en el esquema general), cuyo objetivo es mitigar el ruido que se transmite por dicha entrada. La última etapa se compone de una resistencia con un led, que simplemente indican si el actuador se encuentra encendido o apagado. A la salida del relé se obtiene la señal de activación, cuya tierra analógica se conecta con la tierra analógica de la alimentación y con la tierra digital de las señales de control.

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/198364697-4edfa8e6-27ef-4e85-85a3-52f1d7ec7df5.jpg" width="700">
</p>


### Esquema Circuito Para el Uso de las Electroválvulas

En este caso, el circuito utilizado para gestionar el estado de las electroválvulas es muy similar al utilizado para gestionar el estado de las bombas, con la inclusión de una alimentación de 12 voltios en lugar de la alimentación de 5 voltios en el relé que acciona el actuador.

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/198364791-a65f42b7-5f01-4dc8-895c-63fe7b429793.jpg" width="700">
</p>




## [Ruteo](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Placa%20Proyecto%20Final/gerbers)

Por medio de la herramienta "Editor de Placas" del software KiCad se diseñó la PCB del sistema de riego, ruteando todos sus componentes según los requerimientos de corriente y siguiendo las [normas respectivas](##Normas). El resultado se ilustra a continuación:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/200239061-d921192b-60ad-463b-bd87-ea12781d4547.jpg" width="700">
</p>




## [Placa 3D](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Placa%20Proyecto%20Final) 

Una vez listo el ruteado de la PCB, se obtiene una representación más real de la misma por medio de la herramienta "Visor 3D". El resultado a continuación:

### Cara Frontal

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/200239141-6b2f5066-48df-41da-9dd0-409bb106cd67.jpg" width="700">
</p>



### Cara Posterior

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/200239193-d6e09762-4382-4057-a238-4b6b3e675e06.jpg" width="700">
</p>




### Diseño Caja Protectora

Haciendo uso del software Tinkercad se diseñó la caja ilustrada a continuación, la cual tiene como finalidad el brindar protección física a la PCB, aislandola de la humedad, la temperatura y de posibles golpes que afecten el desempeño de la misma.

<p align="center">
<img src="https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/blob/c6eee59fdbbf0b93dec6b71b44939596ab5bcbaf/Imagenes/geneal_2_medidas.png" width="700">
</p>

La vista general en donde se aprecia la tapa de esta caja se presenta a continuación.

<p align="center">
<img src="https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/blob/c6eee59fdbbf0b93dec6b71b44939596ab5bcbaf/Imagenes/general_1.png" width="700">
</p>

Se puede observar que en el fondo están los huecos donde entran el conector RJ45, el conector de 5Vdc y el conector de 12 Vdc.

<p align="center">
<img src="https://github.com/iltamayop/Riego-Gabiente-de-Cultivo-Interactivo/blob/ea9a2fe72ecbcb72b60ae4de8bb187a1b12e6066/Imagenes/vista%20final.png" width="700">
</p>

Enseguida, se presenta la caja de proteccion del módulo de riego junto a la del módulo de actuadores, las cuales quedan instaladas dentro del gabinete eléctrico.

<p align="center">
<img src="https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/blob/c6eee59fdbbf0b93dec6b71b44939596ab5bcbaf/Imagenes/carcasa_caja_elec.png" width="700">
</p>

Finalmente, se presenta a continuación La disposición de la caja eléctrica en el gabinete de autocultivo.

<p align="center">
<img src="https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/blob/c1252599fc22d406badafd860cbbe74a5e9a9735/Imagenes/gabinete_caja_electrica.png" width="700">
</p>

 ## [Normas](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Riego_potencia) 


**Normas para la Construcción de la Placa**

Teniendo en cuenta las normas que se encuentran en [[1]](https://drive.google.com/file/d/1sRoVv3UpkkW9lRWvpXItrszYJ7POOIxs/view), se configuraron los siguientes parámetros en KiCad:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197365333-e2715385-4ac4-428b-9279-3780a871fb53.jpg" width="500">
</p>


## Montaje Físico

Después de la etapa de diseño, se construyó la placa por medio del fabricante de prototipos [JLCPCB](https://jlcpcb.com/), el resultado parcial a continuación:

### Cara Frontal

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/206319704-4c7365ef-0e8a-4285-af9a-a71d5ec8e782.jpg" width="500">
</p>



### Cara Posterior

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/206321055-538d3133-548a-4a61-8f7b-c5e12f6647ff.jpg" width="500">
</p>



Se puede observar la cara superior de la placa con casi la totalidad de los componentes soldados, haciendo falta los diodos superficiales que se soldaron posteriormente. En el caso de la cara posterior, al momento de tomar la foto hacía falta soldar las borneras de entrada y salida, así como también el conector RJ45.


### Sistema de Riego

Haciendo uso de los [materiales requeridos](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/wiki/Materiales-Requeridos), se construyó el siguiente sistema de regado, con un tanque de agua, tres tanques de fertilizantes y las diferentes bombas y electroválvulas que controlan los suministros:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/204113271-28941eba-a892-4c42-bf27-3dac9c4736f6.jpg" width="500">
</p>

En el interior de los tanques de los fertilizantes se pueden evidenciar las bombas:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/204113352-23984126-31e1-4ed5-b51d-f2004b81b439.jpg" width="300">
</p>

### Ubicación de la Placa

Además, se ubicó la PCB diseñada y construida dentro del gabinete eléctrico dispuesto para ello. Cabe resaltar que en este gabinete no solo se encuentra dicha PCB, también se encuentra la PCB de la parte de actuadores, algunos conversores, entre otras cosas. El resultado a continuación:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/206318778-95950fff-97b3-4472-b8e1-57aa0aa2bc2d.jpg" width="500">
</p>

Cabe aclarar que la foto fue tomada antes de que los cables que no hacían parte de nuestra placa fueran organizados de una mejor manera.


### Montaje Final

Finalmente se ubicó el sistema de riego diseñado en el gabinete de autocultivo. El resultado a continuación:

<p align="center">
<img src="" width="300">
</p>

En este se ilustra la ubicación del gabinete eléctrico (encerrado por el círculo rojo) y la ubicación del sistema de riego (encerrado por el círculo verde).


## Referencias

[1]   IPC Designer Certification CID, "IPC PCB Designers Certification - Study Guide", Designers Council, 2016. Disponible en: https://drive.google.com/file/d/1sRoVv3UpkkW9lRWvpXItrszYJ7POOIxs/view