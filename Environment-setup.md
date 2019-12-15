# Arduino
Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online. You can tell your board what to do by sending a set of instructions to the microcontroller on the board. To do so you use the Arduino programming language (based on Wiring), and the Arduino Software (IDE), based on Processing.

## Install Arduino
The Arduino Software (IDE) allows you to write programs and upload them to your board. In the Arduino Software page you will find two options:
1. If you have a reliable Internet connection, you should use the online IDE (Arduino Web Editor). It will allow you to save your sketches in the cloud, having them available from any device and backed up. You will always have the most up-to-date version of the IDE without the need to install updates or community generated libraries.
2. If you would rather work offline, you should use the latest version of the desktop IDE.
https://www.arduino.cc/en/Guide/HomePage

# ESP8266
The ESP8266 series, or family, of Wi-Fi chips is produced by Espressif Systems, a fabless semiconductor company operating out of Shanghai, China. The ESP8266 series presently includes the ESP8266EX and ESP8285 chips.

ESP8266EX (simply referred to as ESP8266) is a system-on-chip (SoC) which integrates a 32-bit Tensilica microcontroller, standard digital peripheral interfaces, antenna switches, RF balun, power amplifier, low noise receive amplifier, filters and power management modules into a small package. It provides capabilities for 2.4 GHz Wi-Fi (802.11 b/g/n, supporting WPA/WPA2), general-purpose input/output (16 GPIO), Inter-Integrated Circuit (I²C), analog-to-digital conversion (10-bit ADC), Serial Peripheral Interface (SPI), I²S interfaces with DMA (sharing pins with GPIO), UART (on dedicated pins, plus a transmit-only UART can be enabled on GPIO2), and pulse-width modulation (PWM). The processor core, called “L106” by Espressif, is based on Tensilica’s Diamond Standard 106Micro 32-bit processor controller core and runs at 80 MHz (or overclocked to 160 MHz). It has a 64 KiB boot ROM, 32 KiB instruction RAM, and 80 KiB user data RAM. (Also, 32  KiB instruction cache RAM and 16 KiB ETS system data RAM.) External flash memory can be accessed through SPI. The silicon chip itself is housed within a 5 mm × 5 mm Quad Flat No-Leads package with 33 connection pads — 8 pads along each side and one large thermal/ground pad in the center.  Read about For Overview, Datasheet, Technical Reference.

## Program with Arduino
1. Open Arduino IDE you IDE and click on "File -> Preferences".
2. In  "Aditional Boards Manager URLs" add this line and click on "OK":
3. "http://arduino.esp8266.com/stable/package_esp8266com_index.json"
4. Go to "Tools -> Board -> Boards Manager", type "ESP8266" and install it.
5. Go again to "Tools -> Board" and select "Generic ESP8266 Module".

## Pinout
### GPIO pins of ESP8266 and How to use efficiently
https://iotbyhvm.ooo/gpio-pins-esp8266/
### NodeMCU ESP8266: Details and Pinout
https://www.instructables.com/id/NodeMCU-ESP8266-Details-and-Pinout/

## other sources
### Programming the ESP8266 With the Arduino IDE in 3 Simple Steps
https://dzone.com/articles/programming-the-esp8266-with-the-arduino-ide-in-3
