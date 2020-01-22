An easy, simple and cheap display is a 4 digit 7 segment.
If we concatenate the humidity and the temperature together, we can display it in a simple 4 digit 7 segment.
https://github.com/ruimmpires/IoTMaker-school/blob/master/4_digit_7_segment.png
The coding is not that difficult but is long and awkward. I propose to get a digital one
So, instead of this one https://www.banggood.com/4Pcs-7-Segment-0_56-Inch-4-Digit-12-Pins-Red-LED-Display-p-947076.html which may requires all digital ports, you can buy another one for almost the same https://www.banggood.com/RobotDyn-LED-Display-Tube-4-Digit-7-segments-Module-For-Arduino-DIY-p-1128919.html

## Some ideas for the code:
### Arduino Uno with 4 digits
https://randomnerdtutorials.com/arduino-temperature-displayed-on-4-digit-7-segment/
https://create.arduino.cc/projecthub/SAnwandter1/programming-4-digit-7-segment-led-display-2d33f8
https://www.hackster.io/meljr/sparkfun-com-11408-4-digit-7-segment-display-hookup-guide-4b4d9e
https://roboindia.com/tutorials/seven-segment-nodemcu/

### esp8266 with one digit
https://www.engineersgarage.com/esp8266/7-segment-with-nodemcu-esp8266-wifi-control/

### esp8266 4 digit with chip, 4 wire TM1637
http://osoyoo.com/2017/05/21/nodemcu-lesson-14-4-digit-7-segment-led-display-mqtt/
http://www.esp8266learning.com/tm1637-7-segment-display-example.php
https://yoursunny.com/t/2018/HTU21D-TM1637/

## How I did it
https://github.com/ruimmpires/IoTMaker-school/blob/master/Hum_Temp_Display_v1.ino
The number of connections is also error-prone, but the biggest hurdle is that the pin D8 (15) requires pull-down on boot, hence I had to remove the cable for every boot, and then reconnect.
I later found out that the workaround is to simply place a pull-down resistor: I inserted a resistor in parallel between this pin and the gnd.
![](https://github.com/ruimmpires/IoTMaker-school/blob/master/IMG_20200122_000813.jpg)
![](https://github.com/ruimmpires/IoTMaker-school/blob/master/IMG_20200121_235539.jpg)