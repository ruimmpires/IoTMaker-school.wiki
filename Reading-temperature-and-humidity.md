# The DHT11 sensor
The selected sensor is a DHT11 which is already a digital sensor.
https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf
This DHT11 sensor packaged in the maker kit is readable with only one digital pin, but you need to install a library and select the right model.

## Reading data from the sensor
Ideas from:
* https://randomnerdtutorials.com/esp8266-dht11dht22-temperature-and-humidity-web-server-with-arduino-ide/
* http://www.kandrsmith.org/RJS/Misc/Hygrometers/calib_many.html
* https://randomnerdtutorials.com/complete-guide-for-dht11dht22-humidity-and-temperature-sensor-with-arduino/

To read from the DHT sensor, we’ll use the DHT library from Adafruit. To use this library you also need to install the Adafruit Unified Sensor library. 

## Code
Proposed code at **Hum_Temp_local.ino**
https://github.com/ruimmpires/IoTMaker-school/blob/master/Hum_Temp_local.ino
The data will be made available in the Serial Monitor 
![](https://github.com/ruimmpires/IoTMaker-school/blob/master/SerialMonitor.png)

## Next step is to upload to a MQTT Broker