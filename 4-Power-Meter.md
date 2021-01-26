The objective is to measure power, power factor and display in a web page.
# Step 1 Measure current with a clamp
* I have a SCT013, googled around and just used the solution as is from Open Energy Monitor.
* I have one ESP8266, only has a ADC, so the change was just minor
* https://openenergymonitor.org/forum-archive/node/54.html

`#include <ESP8266WiFi.h>`\
`#include "EmonLib.h"                   // Include Emon Library`\
`EnergyMonitor emon1;                   // Create an instance`\

`void setup()`\
`{  `\
  `Serial.begin(9600);`\
  `emon1.current(A0, 111.1);             // Current: input pin, calibration.`\
`}`\

`void loop()`\
`{`\
  `double Irms = emon1.calcIrms(1480);  // Calculate Irms only`\
  `Serial.print(Irms*230.0);	       // Apparent power`\
  `Serial.print(" ");`\
  `Serial.println(Irms);		       // Irms`\
`}`\
