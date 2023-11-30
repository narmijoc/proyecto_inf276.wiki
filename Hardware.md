El hardware utilizado para la captura de datos es el siguiente

# ESP-32 LILYGO T18_3.0 

Utilizamos el microcontrolador ESP32 LILYGO T18_3.0 brindado por el profesor, el cual posee Wifi y Bluetooth integrado, además cuenta con batería integrada de 3000 mAh, que aproximadamente brinda poder por alrededor de 20 horas bajo una carga de trabajo normal.

A continuación, dejamos una imagen con las especificaciones de los pines del microcontrolador, lo cual es lo más relevante para el desarrollo de nuestro proyecto.

![Pines_board](https://user-images.githubusercontent.com/97914/127209894-7e530303-9dbd-47bc-8a60-6fbf8a0d33b7.jpg)

# SENSORES

Los sensores utilizados para la captura de datos son los siguientes:
* BME280 - Sensor de presión, humedad y temperatura.
* DS18B20 - Sensor/Sonda de temperatura.
* ML8511 - Sensor de luz y radiación ultravioleta.
* BH1750 - Sensor de intensidad luminosa.
* HD-38  - Sensor de Humedad de Suelo Resistente a la Corrosión 3.3-12V 
* TDS Sensor Meter - Sensor de Medición de sólidos disueltos 0 – 1000 ppm 

## BME280
El sensor BME280 lo utilizamos para realizar las mediciones meteorológicas, como lo son humedad, presión atmosférica y temperatura ambiental, además podemos estimar la altitud mediante la presión. 

EL sensor utiliza protocolos de comunicación I2C o SPI para traspasar data al microcontrolador. Nosotros utilizamos el protocolo I2C. Para esto realizamos las siguientes conexiones:

* VIN -> 5V
* GND -> GND
* SDA -> 21
* SCL -> 22

Para más información visitar el siguiente [link](https://randomnerdtutorials.com/bme280-sensor-arduino-pressure-temperature-humidity/).


![bme280](https://www.mechatronicstore.cl/wp-content/uploads/2020/08/Nuevo-BME280-Sensor-Digital-de-temperatura-Feuchtigkeit-Luftdruck-de-Sensor-m-dulo-I2C-SPI-1-8.jpg_q50.jpg)

## DS18B20

El sensor DS18B20 es un sensor de temperatura, el cual usamos su versión aprueba de líquidos. Existen dos formas de conectar el sensor, nosotros utilizamos la llamada _modo parasito_ donde las conexiones se ven así:

* Rojo -> 5V
* Negro -> GND
* Amarillo -> 4

Para más información visitar el siguiente [link](https://naylampmechatronics.com/blog/46_tutorial-sensor-digital-de-temperatura-ds18b20.html).

![sonda](https://media.naylampmechatronics.com/upload/stblog/1/46/14/4614large.jpg)

## ML8511

El sensor ML8511 es un sensor que detecta luz con una longitud de onde en el rango de los 280-390nm. Esta longitud se encuentra ente los rayos UV-B (burning rays) y gran parte de los UV-A (tanning rays). El sensor entrega un output como una señal análoga, la cual está relacionada con los rayos UV que está recibiendo el sensor.

El sensor posee 5 puertos, pero en nuestro caso, ocuparemos solo 4, conectados al microcontrolador de la siguiente manera:

* VIN ->
* 3V3 ->
* GND -> GND
* OUT ->

Para más información visitar el siguiente [link](https://how2electronics.com/uv-sensor-ml8511-arduino-uv-ray-intensity-meter/).

![ml8511](https://how2electronics.com/wp-content/uploads/2019/08/ML8511-UV-Sensor-Breakout-Board-Analog.jpg)

## BH1750

El sensor BH1750 es un sensor que mide la intensidad lumínica con la que está expuesto. Utiliza el protocolo de comunicación I2C, por lo que lo conectamos de la siguiente forma:

* VCC -> 3.3V
* GND -> GND
* SDA -> 21
* SCL -> 22

Para más información visitar el siguiente [link](https://randomnerdtutorials.com/arduino-bh1750-ambient-light-sensor/).

![bh1750](https://naylampmechatronics.com/170-large_default/modulo-sensor-de-luz-digital-bh1750.jpg)
