El hardware utilizado para la captura de datos es la siguiente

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
* ldflds - 
* kdmfkdmf -

## BME280
El sensor BME280 lo utilizamos para realizar las mediciones meteorológicas, como lo son humedad, presión atmosférica y temperatura ambiental, además podemos estimar la altitud mediante la presión. 

EL sensor utiliza protocolos de comunicación I2C o SPI para traspasar data al microcontrolador. Nosotros utilizamos el protocolo I2C. Para esto realizamos las siguientes conexiones:

* VIN -> 5V
* GND -> GND
* SDA -> 21
* SCL -> 22

![bme280](https://www.mechatronicstore.cl/wp-content/uploads/2020/08/Nuevo-BME280-Sensor-Digital-de-temperatura-Feuchtigkeit-Luftdruck-de-Sensor-m-dulo-I2C-SPI-1-8.jpg_q50.jpg)