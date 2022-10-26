Para la implementación del sistema se utilizarán 3 bombas peristálticas y 2 electroválvulas, cuyas características se ilustran a continuación:

### Electroválvula


Voltaje de operación: | 12V
-- | --
 Corriente de operación: | 200mA
 Presión: | 0.02-0.8Mpa

### Bomba Peristaltica

 Voltaje de operación: | 3 a 5V
-- | --
Corriente de operación: | 100 a 200mA
 RPM: | 450 RPM/ Min
 Caudal Max: | 20 a 27 mL / s

## Elementos usados en la etapa de potencia

### Transistor 2N2219
2N2219 es un transistor tipo NPN , por lo tanto el colector y el emisor se dejarán abiertos (En polarización inversa)cuando la base se mantenga en tierra y esté cerrado (En polarización directa) cuando la señal entra por la base. Este transistor  puede amplificar pequeñas corrientes a tensiones pequeñas o medias; por lo que se puede usar como parte de un sistema para variar la velocidad de motores pequeños o para la activación de válvulas.
Las caracteristicas del  2N2219 son las siguientes[[2]](https://www.vistronica.com/index.php?controller=attachment&id_attachment=426):


Polaridad del transistor: | NPN
-- | --
Voltaje colector emisor (Vceo): | 30V
Voltaje colector base (Vcbo): | 75V
Voltaje emisor base (Vebo): | 6V
Voltaje saturación colector emisor: | 1V
Corriente máxima colector: | 0.6A
Disipación de potencia: | 225 mW
Montaje: | SMD
Empaquetado: | SOT-23-3
Temperatura de trabajo: | -55º C a 150º C

### Diodo 1N4004
Este diodo es ideal para implementarze como rectificador de fuente de alimentación o como supresor de picos de corriente en bobinas o relés. Las caracteristicas del  Diodo 1N4004 son las siguientes[[1]](https://es.aliexpress.com/item/1005003929879288.html?spm=a2g0o.productlist.main.7.27bd1358WYyePC&algo_pvid=a388bb80-0f37-444d-a220-9d499f896af8&algo_exp_id=a388bb80-0f37-444d-a220-9d499f896af8-3&pdp_ext_f=%7B%22sku_id%22%3A%2212000027492429281%22%7D&pdp_npi=2%40dis%21COP%214908.88%214407.98%21%21%214157.52%21%21%402102176616664957239725622d0770%2112000027492429281%21sea&curPageLogUid=zQ6XA5UT31Is):

Tipo de producto: |tubo rectificador
-- | --
Modelo: | 1N4007 M7
Propósito: | diodo Schottky
Voltaje de resistencia: | 1000V
Corriente eléctrica: | 1A
Características: | diodo para contacto puntual
Estructura: | diodo de contacto puntual

### Relay JQC-3F-1C
Un relay es un dispositivo que principalmente se usa en sistemas que requieran controlar una carga o usar un interruptor que pueda ser controlado eléctricamente.  En particular las características del  relay jqc 3f 1c  son las siguientes[[4]](https://electronica-jm.com/product/rele-12v-10a-jqc-3f-1c-12vdc/):

Código: | JQC-3F-1C-12VDC
-- | --
Nombre del producto: | Power PCB Relay
Marca: | LTonic
Modelo: | JQC-3F-1C
Voltaje de la bobina: | DC 12 V
Carga nominal: | 7A 240VAC 10A 28VDC 10A 125VAC 10A 28VDC
Número de pines: | 5
Tamaño (aprox.): | 1.9×1.5×1.5cm / 0.7 “x 0.6” x 0.6 “(L * W * H)

## Modulo Lm2596 Dc-dc Convertidor Reductor
El convertidor DC-DC LM2596 es un regulador de tipo conmutado reductor (Step-Down o Buck) el cuenta con un nivel muy eficiente de conversión,  además de una excelente regulación de línea y un bajo voltaje de rizado. Así mismo, es importante mencionar que  este módulo reduce al mínimo el uso de componentes externos con el fin de  simplificar el diseño de fuentes de alimentación. Asegurando valores de salida de entre 1.23 V y 37 V , si tiene valores de voltaje de entrada entre 4.5 V y 40V. Las características de este módulo son las siguientes[[5]](https://naylampmechatronics.com/conversores-dc-dc/196-convertidor-voltaje-dc-dc-step-down-3a-lm2596.html):
Convertidor DC-DC Buck | LM2596
-- | --
Voltaje de entrada | 4.5V a 40V DC
Voltaje de salida | 1.23V a 37V DC
Potencia de salida | 25W
Eficiencia de conversión | 92%
Regulación de carga | S (I) ≤ 0.5%.
Regulación de voltaje | S (u) ≤ 0.5%.
Frecuencia de Trabajo | 150KHz
Ripple en la salida |  30mV (máx.) 20M bandwidth
Protección de sobre-temperatura | SI (apaga la salida)
Protección de corto circuito | SI (hasta 5A)
Protección limitadora de corriente | SI
Protección frente a inversión de polaridad | NO
Dimensiones | 43mm X 21mm X 13mm

## Conectores
### RJ45
RJ45 es un conector que se utiliza para conectar a redes dispositivos mediante un cable que puede ser de hasta 8 hilos en su interior, el conector posee estos 8 pines, aunque no siempre se utilizan todos. El conector RJ45 puede ser macho o hembra, aunque lo más común es ver el macho en cables de red de ordenadores, también para conectar a una pared y hacer la conexión más cómoda se puede usar un conector hembra, estos conectores también están en switch de tipo doméstico o empresarial para conectar varios cables RJ45, [el QNAP QGD-1600P analizado aquí](https://www.geeknetic.es/Review/1699/Review-Switch-QNAP-QGD-1600P.html) posee 16 conexiones RJ45 para hasta 16 dispositivos.[[3]]( https://www.geeknetic.es/RJ45/que-es-y-para-que-sirve)


<p align="center">
<img src="https://user-images.githubusercontent.com/83550103/197370349-d7f8730c-1ae4-4c83-a2c9-f9fe6be4c438.png" width="300">
</p>

### Bornera de 2 puestos

Este es un tipo de terminal altamente utilizado en PCBs, protoboards, etc. El cual permite acoplar y ajustar Cables de  Calibre 14AWG a 26AWG, asegurando de esta manera una mayor sujecion entre los terminales y los cables de conexión. Las caracteristicas de este dispositivo son las siguientes [[6]](https://www.zamux.co/bornera-de-2-pines-azul-con-tornillos):

Bornera | 2 Pines Azul (T-Block)
-- | --
Voltaje Maximo Soportado | 300VAC
Corriente Maxima | 10A
Separacion entre pines | 5mm
Tipo de Tornillo | M3


## Referencias
[1] Aliexpress (no date) Kit surtido de diodos Schottky de conmutación rápida, SMD de 100 piezas, M7, 1N4007, M4, 1N4004, M1, 1N4001, M2, 1N4002, juego de diodos Schottky, Aliexpress. Aliexpress. Available at: [source 1](https://es.aliexpress.com/item/1005003929879288.html?spm=a2g0o.productlist.main.7.27bd1358WYyePC&amp;algo_pvid=a388bb80-0f37-444d-a220-9d499f896af8&amp;algo_exp_id=a388bb80-0f37-444d-a220-9d499f896af8-3&amp;pdp_ext_f=%7B%22sku_id%22%3A%2212000027492429281%22%7D&amp;pdp_npi=2%40dis%21COP%214908.88%214407.98%21%21%214157.52%21%21%402102176616664957239725622d0770%2112000027492429281%21sea&amp;curPageLogUid=zQ6XA5UT31Is) (Accessed: October 26, 2022).


[2] [Source 2](https://www.vistronica.com/index.php?controller=attachment&id_attachment=426)


[3]  ¿Qué es rj45 y para qué sirve? - definición (no date) GEEKNETIC. Available at: [source 3](https://www.geeknetic.es/RJ45/que-es-y-para-que-sirve) (Accessed: October 26, 2022). 



[4] Rele 12V-10A JQC-3F-1C-12VDC (2022) Electronica J&amp;M. Available at: [source 4](https://electronica-jm.com/product/rele-12v-10a-jqc-3f-1c-12vdc/) (Accessed: October 26, 2022). 



[5] Convertidor voltaje DC-DC step-down 3A LM2596 (no date) Naylamp Mechatronics - Perú. Available at: [Source 5](https://naylampmechatronics.com/conversores-dc-dc/196-convertidor-voltaje-dc-dc-step-down-3a-lm2596.html) (Accessed: October 26, 2022). 


[6] Bornera de 2 Pines Azul Con Tornillos (no date) Zamux Electrónica. Available at: [Soruce 6](https://www.zamux.co/bornera-de-2-pines-azul-con-tornillos) (Accessed: October 26, 2022). 