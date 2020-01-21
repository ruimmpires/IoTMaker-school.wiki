This project is an enhancement of the previous. The temperature and humidity data will be uploaded to a MQTT broker.

# MQTT intro
Message Queuing Telemetry Transport.
mqtt.org
![](https://github.com/ruimmpires/IoTMaker-school/blob/master/mqtt1.png)

# MQTT broker
Some options here https://github.com/mqtt/mqtt.github.io/wiki/servers.
## Mosquitto Broker
I used a local Raspberry PI 2B with a small linux distribution, connected to my LAN via WiFi and running a Mosquitto Broker. 
### How to Install Mosquitto Broker on Raspberry Pi
https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/
### Mosquitto commands
* Install broker apt-get install mosquitto
* Install client apt-get install mosquitto-clients
* Mosquitto service: service mosquitto status
* publish: mosquitto_pub -t casa/temp2 -m "22"
* subscribe to a specific topic: mosquitto_sub -t home/pir1
* subscribe to all topics: mosquitto_sub -v -t '#' 
## public brokers
Some lists here https://github.com/mqtt/mqtt.github.io/wiki/public_brokers

# Code
Some ideas
* https://community.particle.io/t/publishing-a-value-to-mosquitto/27725/9
* https://github.com/martin-ger/esp_mqtt
* https://iotdesignpro.com/projects/how-to-connect-esp32-mqtt-broker

My implementation
* https://github.com/ruimmpires/IoTMaker-school/blob/master/Hum_Temp_mqtt.ino

# How to check the data?
* via the serial monitor, as before
* via the mqttbroker, login to it, and subscribe: mosquitto_sub -v -t home/humtemp/1/
* install a MQTT client such as the free MQTT dash and configure accordingly
![](https://github.com/ruimmpires/IoTMaker-school/blob/master/data_mqtt_serial.png)
![](https://github.com/ruimmpires/IoTMaker-school/blob/master/Screenshot_20200121-230139.png)