# Sistema de Monitoreo de Mezclas Industriales


![imagen1](https://user-images.githubusercontent.com/22506126/38586540-1f009cf4-3cec-11e8-816d-4f9d0176bf88.jpg)


* Daniel Morao Nishimura (13-10932)  
* Alejandro Rivas (13-11208)

## Objetivos del Proyecto:
El objetivo de este proyecto es el de aplicar los conocimientos de adquisición de señales digitales y analógicas empleando un microcontrolador, para su posterior procesamiento e impresión en una interfaz de usuario.  

## Justificación:
Tomando en cuenta las necesidades de las empresas de monitorear y controlar la calidad de sus productos, este proyecto surge como una iniciativa práctica y eficiente para cumplir con los requisitos de dicho problema. Brindando seguridad, control e información precisa a los usuarios de nuestra plataforma de monitoreo. 

![imagen2](https://user-images.githubusercontent.com/22506126/38586682-bc60f52a-3cec-11e8-9b3f-b5d3aec92511.jpg)

***
## Sensores y Adquisición

### Fotodiodo y Fotortransistor
Mediante el uso de fototransistores, nuestro sistema de monitoreo de mezclas industriales tiene la capacidad de medir el tiempo de flujo y la cantidad de sustancias añadidas a las mezclas. Lo que le permite mantener un registro de la pureza de las soluciones y variables de interés como masa, y densidad. 

![imagen3](https://user-images.githubusercontent.com/22506126/38587205-a863567e-3cee-11e8-8403-b4b8eda9b915.jpg)

### Detector de Llama de Arduino
Empleando detectores de llama, el sistema mide el tiempo de encendido de hornos industriales, fundidoras y todo tipo de procesos de ignición, a su vez proporcionando un sistema de alarma en caso de incendios. 

### Ultrasonido SRF04

Utilizando sensores de ultrasonido, el sistema de monitoreo mide la altura que ocupa el fluido dentro de su contenedor dentro de un rango de 0 a 40cm. A su vez calculando el volumen, densidad y presión que este ejerce dentro del tanque. 

![imagen4](https://user-images.githubusercontent.com/22506126/38587219-b3912c6a-3cee-11e8-860f-ea8a37c3083f.jpg)

### Sensor de Temperatura y Humedad DHT11

A través del sensor DHT11 el sistema de monitoreo recibe señales de humedad y temperatura en el rango de 0%-100% y 0ºC-50ºC respectivamente. Enviando pulsos de diracion de 55 microsegundos y 100 microsegundos para los valores de 0 y 1, permitiendo asi la obtención de valores de temperatura y humedad con una apreciación de 16 bits.

![imagen5 2](https://user-images.githubusercontent.com/22506126/38587313-053c78e4-3cef-11e8-91a4-fd4ca35f144f.jpg)


Dichos valores son recibidos por un microcontrolador Arduino Uno el cual se comunica como esclavo con el DEMOQE, enviando los valores enteros de humedad y temperatura desde su puesto Tx hasta el puesto RX del modulo maestro, mediante una conversion de los valores del rango de 0-5V a 0-3V.  

![imagen5](https://user-images.githubusercontent.com/22506126/38587323-115bc288-3cef-11e8-9890-988461d7e781.jpg)

La realización de nuestro proyecto implico el montaje y la adquisición de variables de interés de todo un sistema de control a lazo abierto. El cual posteriormente puede ser retroalimentado y controlado a través de motores de paso, válvulas, y un sistema de refrigeración. 

![imagen6](https://user-images.githubusercontent.com/22506126/38587342-1d17dfda-3cef-11e8-8bb9-e9ce3e20fa6a.jpg)

***
## Funcionamiento del Sistema de Monitoreo
![imagen7](https://user-images.githubusercontent.com/22506126/38587374-33f1e9da-3cef-11e8-8c4a-a804bc581e64.jpg)

En resumen el Sistema de Monitoreo de Mezclas Industriales determina datos de interes de la planta a traves de los sensores digitales y analogicos, los cuales envian su inforación al DEMOQE o al arduino esclavo, para posteriormente hacer un muestreo dinamico de dichas variables en la plataforma de LabView, la cual luego envia la información a una base de datos, con la posibilidad de adaptarla a una app web.

***
## Montaje Final 
![montaje](https://user-images.githubusercontent.com/22506126/38591718-158df0e4-3d06-11e8-80e4-6e23ad48548b.jpg)


***
## Lista de Componentes 

![componentes](https://user-images.githubusercontent.com/22506126/38591517-192a0234-3d05-11e8-94e4-bebfe2b6a857.jpg)

