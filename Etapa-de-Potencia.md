## [Esquemáticos](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Placa%20Proyecto%20Final) 

Para el diseño de la placa que contiene la etapa de potencia del sistema de riego se utilizó el software KiCad. Cada uno de los esquemáticos de los circuitos, así como la placa final, se encuentran a continuación:


### Esquema Circuito de Potencia

El esquema general del sistema se encuentra a continuación. A su izquierda se encuentra el conector RJ45 que se utiliza para recibir las 5 señales de control de las bombas (3) y las electroválvulas (2) junto con su respectiva tierra, señales que vienen directamente de la unidad de procesamiento central. Cabe resaltar que dicha tierra es una tierra digital debido a la naturaleza de datos que se están transmitiendo por el cable. Además, al ser señales de on/off no es necesario emplear ningún protocolo para transmitir la información a través de dicho cable.

En la parte derecha se encuentran las entradas de alimentación del sistema, las cuales corresponden a un puerto jack para la alimentación de 12 voltios de las electroválvulas y una bornera para la alimentación de 5 voltios que utilizan todos los circuitos internos. Cabe destacar que estos 5 voltios se obtienen de un [conversor de 12 a 5 voltios](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/wiki/Materiales-Requeridos#conversor-dc-dc-de-12-a-5v).

En la parte superior se encuentra la parte correspondiente a las bombas peristálticas, en la cual se reciben las 3 señales de control y su tierra digital, por un lado, y por el otro la alimentación con su respectiva tierra analógica. A la salida se obtiene la orden de activación de las bombas, la cual se obtiene por medio de una bornera para cada bomba. El esquema del circuito interno se muestra en la siguiente sección. En la parte inferior se encuentra la parte correspondiente a las electroválvulas, en la cual se reciben las 2 señales de control y su tierra digital, por un lado, y por el otro la alimentación con su respectiva tierra analógica. A la salida se obtiene la orden de activación de las electroválvulas, la cual, al igual que con las bombas, se obtiene por medio de una bornera para cada electroválvula. Cabe aclarar que el esquema del circuito interno es muy similar al utilizado para las bombas, con la adición del voltaje de alimentación de 12 voltios.

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197425743-cb650f3c-61ca-4d2b-af2c-48ac843c3ac8.jpg" width="900">
</p>


### Esquema Circuito Para el Uso de las Bombas

En este caso, el circuito utilizado para gestionar el estado de las bombas se compone de una etapa de switcheo, una etapa de protección y una etapa que indica el estado del actuador. La etapa de switcheo es un circuito básico que utiliza una resistencia, un transistor y un diodo para conmutar un relé por medio de la señal de control de entrada. La etapa de protección consiste en una bobina en la entrada de alimentación, cuyo objetivo es mitigar el ruido que se transmite por dicha entrada. La última etapa se compone de una resistencia con un led, que simplemente indican si el actuador se encuentra encendido o apagado. A la salida del relé se obtiene la señal de activación, cuya tierra analógica se conecta con la tierra analógica de la alimentación y con la tierra digital de las señales de control.

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197425764-a8f135b1-7f05-44e1-8ca2-d6d17a59b81d.jpg" width="700">
</p>


### Esquema Circuito Para el Uso de las Electroválvulas

En este caso, el circuito utilizado para gestionar el estado de las electroválvulas es muy similar al utilizado para gestionar el estado de las bombas, con la inclusión de una alimentación de 12 voltios en lugar de la alimentación de 5 voltios en el relé que acciona el actuador.

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197425783-bc8c6708-cdd7-4991-b937-0017db75d060.jpg" width="700">
</p>



## [Ruteo](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Placa%20Proyecto%20Final/gerbers)

Por medio de la herramienta "Editor de Placas" del software KiCad se diseñó la PCB del sistema de riego, ruteando todos sus componentes según los requerimientos de corriente y siguiendo las [normas respectivas](##Normas). El resultado se ilustra a continuación:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197425882-251289a8-79d3-453d-9b71-fce43b517c08.jpg" width="700">
</p>


## [Placa 3D](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Placa%20Proyecto%20Final) 

Una vez listo el ruteado de la PCB, se obtiene una representación más real de la misma por medio de la herramienta "Visor 3D". El resultado a continuación:

### Cara Frontal

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197425895-835d0465-fa53-4c47-b64e-e62ee4ce149b.jpg" width="700">
</p>


### Cara Posterior

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197425909-4b884258-ebf3-411e-b300-0e64de1a9fc6.jpg" width="700">
</p>


## [Normas](https://github.com/jsilva09/Riego-Gabiente-de-Cultivo-Interactivo/tree/main/Riego_potencia) 

**Normas para la Construcción de la Placa**

Teniendo en cuenta las normas que se encuentran en [[1]](https://drive.google.com/file/d/1sRoVv3UpkkW9lRWvpXItrszYJ7POOIxs/view), se configuraron los siguientes parámetros en KiCad:

<p align="center">
<img src="https://user-images.githubusercontent.com/82488285/197365333-e2715385-4ac4-428b-9279-3780a871fb53.jpg" width="500">
</p>




## Pruebas

## Referencias

[1]   IPC Designer Certification CID, "IPC PCB Designers Certification - Study Guide", Designers Council, 2016. Disponible en: https://drive.google.com/file/d/1sRoVv3UpkkW9lRWvpXItrszYJ7POOIxs/view
