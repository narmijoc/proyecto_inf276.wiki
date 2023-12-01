Se encontrará la información relevante con respecto al módulo y la aplicación móvil desarrollada.

# Módulo

Las principales librerías utilizadas fueron

- BluetoothSerial
- Adafruit_Sensor
- BH1750
- OneWire
- DallasTemperature

Las funciones para el procesamiento de dato fueron las siguientes: 

Retorna el promedio de las lecturas análogas de un pinX.
```
//Takes an average of readings on a given pin
//Returns the average
int averageAnalogRead(int pinToRead)
{
  byte numberOfReadings = 8;
  unsigned int runningValue = 0; 
 
  for(int x = 0 ; x < numberOfReadings ; x++)
    runningValue += analogRead(pinToRead);
  runningValue /= numberOfReadings;
 
  return(runningValue);
}
```

Utilizada para mapear la señal análoga del sensor UV al índice UV [1-12] 
```
// re-maps a floating point number from one range to another. 
float mapfloat(float x, float in_min, float in_max, float out_min, float out_max)
{
  return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min;
}
```

Utilizada para leer la señal análoga del sensor de humedad de suelos.
```
//  This function returns the analog soil moisture measurement
int readSensor_soil_humidity() {
  digitalWrite(sensorPower, HIGH);  // Turn the sensor ON
  delay(10);              // Allow power to settle
  int val = analogRead(sensorPin);  // Read the analog value form sensor
  digitalWrite(sensorPower, LOW);   // Turn the sensor OFF
  return val;             // Return analog moisture value
}
```

# APP
La aplicación está desarrollada en Android Studio utilizando Kotlin. minSdk 23, targetSdk 32, compileSdk 33.


Para la aplicación la principal librería que utilizamos es blueJhrLibrary (https://github.com/jose-jhr/blueJhrLibrary).
La cual es utilizada para la conexión bluetooth, con esta librería podemos ver fácilmente a los dispositivos vinculados sin tener que realizar el código de la conexión bluetooth desde 0.


 