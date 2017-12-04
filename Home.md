HOW TO COMPILE AND LOAD SKETCH ON YOUR SSI 

tested on Windows10 with Arduino IDE 1.6.13 on 04/12/2017 by cdj
this guide require about 15min

In File-->Preferences-->Additional Boards Manager URLs insert http://arduino.esp8266.com/stable/package_esp8266com_index.json

In Tools-->Board-->Board Manager search for esp8266 and install the latest core, actually 2.3.0
Clone or Download SSI-WiFi Smart Irrigation

Clone or Download Souliss Framework
Unzip it to your Arduino libraries folder (generally ...Documents\Arduino\libraries)

Open SST sketch, set your board parameter to:

Board -->Generic ESP8266 Module
Flash Size : 4MB (1mb spiffs)
CPU Frequency --> 160 Mhz
Upload Speed --> as you prefer or your board require(default 115200)
Port --> COM port where your SSI is connected


Reboot your SST with program jumper inserted (GPIO 0 to ground at boot)

Now compile your sketch,upload & enjoy your SSI! :-)