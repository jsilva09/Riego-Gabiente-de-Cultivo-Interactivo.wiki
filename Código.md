En cuanto al desarrollo del código que permite el riego automático de la planta, se diseñó y construyó lo siguiente:
## Deficion de las funciones a utilizar:
```
#include <stdio.h>
#include "driver/gpio.h"
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"

//////////////////PINES ESP32/////////////////////7
#define bom1 25
#define bom2 26
#define bom3 27
#define elec1 32
#define elec2 33


uint8_t humedad = 0; 
uint8_t fertlizante_0 = 2;
float level_0 = 0.01 ; 

void setLevel(int lev){
     level_0 = lev;
}

float getLevel(){
    return level_0;
}

void setFertlizante(int fer){
     fertlizante_0 = fer;
}

float getFertilizante(){
    return fertlizante_0;
}

void setHumedad(int hum){
 humedad =hum;
}
float getHumedad(){
 return humedad;
}
   

// La funcion init_GPIO se encarga de inicializar los 5 pines de proposito general como pines de salida de datos //

esp_err_t init_GPIO(void)
{
    gpio_reset_pin(bom1);
    gpio_set_direction(bom1,GPIO_MODE_OUTPUT);

    gpio_reset_pin(bom2);
    gpio_set_direction(bom2,GPIO_MODE_OUTPUT);

    gpio_reset_pin(bom3);
    gpio_set_direction(bom3,GPIO_MODE_OUTPUT);

    gpio_reset_pin(elec1);
    gpio_set_direction(elec1,GPIO_MODE_OUTPUT);

    gpio_reset_pin(elec2);
    gpio_set_direction(elec2,GPIO_MODE_OUTPUT);

    return ESP_OK;
}



esp_err_t riego(uint8_t fertlizante, uint8_t level )
{    // Las siguientes variables con la cual se compararn los datos del ultrasonido//
    float highLevel = 0.1 ; // 50mm = 5cm Simboliza el nivel de agua mas alto que se puede perminitir
    float lowLevel = 0.01 ; // 10mm = 1cm Simboliza el nivel de agua minimo que se puede perminitir
    int Tiempo_docificado = 3000; // Tiempo en el que se abren las bombas (Docificacion del fertilizante)


        if (fertlizante != 0)   // En caso de que no haya ninguna entrada para fertilizante, se asume que la planata no necesita ninguna
        {// En caso de que haya una entrada para fertlizante, se seleeciona el fertlizante deseado 
            printf("Aplica fertilizante: %u\n", fertlizante);
            switch (fertlizante)  {
                    case 1:
                    // Se activa la bomba correspondiente al fertlizante deseado, y se mantiene activa durante el tiempo especifcado
                    // en la variable tiempo de docificado, una vez acabo ese tiempo, se procede a pagar la bomba
                        gpio_set_level(bom1,1);
                        vTaskDelay(Tiempo_docificado/portTICK_PERIOD_MS);
                        gpio_set_level(bom1,0);
                        break;

                    case 2:
                        gpio_set_level(bom2,1);
                        vTaskDelay(Tiempo_docificado/portTICK_PERIOD_MS);
                        gpio_set_level(bom2,0);
                        break;

                    case 3:
                        gpio_set_level(bom3,1);
                        vTaskDelay(Tiempo_docificado/portTICK_PERIOD_MS);
                        gpio_set_level(bom3,0);
                        
                        break;
                        
                    default:
                        break;
                    }
        }
    
    // Una vez que el proceso de fertlizante haya finalizado, 
    // se procede a activar la electrovalvula de regado(goteo) elec2,
    // elec2 se mantendra activo hasta que los niveles de agua detectados por el ultrasonido (level)
    // esten por debajo del minimo (low level), y entonces  procedera a apagarse la electrovalvula de riego


   printf("Activar goteo\n");
    while ((0.18 - level ) > lowLevel )
    {
        gpio_set_level(elec2,1); // activa goteo
       
    }
    gpio_set_level(elec2,0);

// Una vez que el regado haya terminado y los niveles de agua en el tanque este por debajo del minimo
// Se procede a llenar el tanque (se activa la electrovalvula elec 1), y se mantiene activa hasta que 
// el nivel del agua (level) se mayor a High level.


    printf("Activar llenado tanque\n");
    while ((0.18 -level )<= highLevel )
    {
        gpio_set_level(elec1,1);  // activa llenado
    }
    gpio_set_level(elec1,0);

// Luego de que el tanque de agua esta lleno, se da por terminado el proceso
    return ESP_OK;

}
```
## Implementación en el codigo principal:
```

#include <stdio.h>
#include "driver/gpio.h"
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "riego/bomba.h"



esp_err_t init_GPIO(void);
esp_err_t riego(uint8_t fertlizante, uint8_t level );

void app_main(void){
    init_GPIO(); // Se inicializan los gpio de salida a utilizar

    // Cada 24 horas dependiendo de la variable de humedad almacenada, se decide si comenzar el proceso de riego o esperar.
    if (getHumedad()==1)
    {
        printf("Humedad: Delay_24H\n");
    }
    else
    {
        riego(getFertilizante(), getLevel() );
    }  
}
```
