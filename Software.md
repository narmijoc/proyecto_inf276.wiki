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

Para la comunicación con el modulo utilizamos Classic Bluetooth (No utilizamos BLE).

Para la aplicación la principal librería que utilizamos es blueJhrLibrary (https://github.com/jose-jhr/blueJhrLibrary).
La cual es utilizada para la conexión bluetooth, con esta librería podemos ver fácilmente a los dispositivos vinculados sin tener que realizar el código de la conexión bluetooth desde 0.

Para la vista principal de la aplicación y la navegación entre distintas Activitys se utilizan Fragments.

Al conectar la aplicación con el Modulo, mediante bluetooth se recibe un dato como el siguiente: 

```
"tempSonda:1.0,tempAmbiente:2.0,presion:3.0,humedadAmbiente:4.0,altitud:5,UV:6.0,lightIntensity:7.0,humedadSuelo:8.0,ppm:9.0"
```

Por lo tanto al recibir un dato mediante comunicación bluetooth la aplicación se encarga de identificar los valores correspondientes.

El siguiente código es una parte de la función utilizada para recibir los datos y mostrarlos en la apliación.
Este fragmento de código es utilizado para separar los valores del string que recibimos del Modulo y lo guarda en variables, que luego se utilizaran para mostrarlas en una Activity.

```
 //al recibir un valor por bluetooth
        blue.loadDateRx(object: BluJhr.ReceivedData{
            override fun rxDate(datos: String) {

                //separar datos
                val pattern = """(\w+):([0-9]+\.[0-9]+)""".toRegex()
                val matchResults = pattern.findAll(datos)

                var tempSonda: Double? = null
                var tempAmbiente: Double? = null
                var presion: Double? = null
                var humedadAmbiente: Double? = null
                var altitud: Double? = null
                var uv: Double? = null
                var lightIntensity: Double? = null
                var humedadSuelo: Double? = null
                var ppm: Double? = null

                for (matchResult in matchResults) {
                    val (key, value) = matchResult.destructured
                    when (key) {
                        "tempSonda" -> tempSonda = value.toDouble()
                        "tempAmbiente" -> tempAmbiente = value.toDouble()
                        "presion" -> presion = value.toDouble()
                        "humedadAmbiente" -> humedadAmbiente = value.toDouble()
                        "altitud" -> altitud = value.toDouble()
                        "UV" -> uv = value.toDouble()
                        "lightIntensity" -> lightIntensity = value.toDouble()
                        "humedadSuelo" -> humedadSuelo = value.toDouble()
                        "ppm" -> ppm = value.toDouble()

                    }
                }
```
 