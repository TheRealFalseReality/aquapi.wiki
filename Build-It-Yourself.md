# Assemble the AquaPi from Parts
Save some money and buy the parts yourself and assemble it yourself! The best DIY experience! This is a quick guide and may not be fully detailed,, because you're doing it yourself, you may already know what you're doing, and as such, support is limited. Do this at your own risk of equipment failure.

***This site contains product affiliate links. We may receive a commission if you make a purchase after clicking on one of these links.***

## 3D Models
[**STL Models**](https://github.com/TheRealFalseReality/aquapi/tree/main/assests/STLModels) of Cases and Mounts for 3D Printing.

## Parts
### Basic Materials
[**PLA Filament**](https://amzn.to/3ydp1lF)  
To print various cases and mounts, see above for models. Can use whatever you want.  
[**M3 Screws**](https://amzn.to/4diAUpm)  
Screws to attach custom circuit board(s) to case.  
[**PG7 Cable Glands**](https://amzn.to/3SyvKxl)  
To connect to printed case and seal assembled sensor cables to case.  
[**Solder Seal Wire Connectors**](https://amzn.to/3Ab1iD9)  
To connect cables to sensors.  
[**JST Wire Connectors**](https://amzn.to/3WyCdcK)  
Connects 4-pin cables to EZO circuits    
[**Heat Shrink Tubing w/Adhesive**](https://amzn.to/3A5pzur)  
To seal and waterproof sensor cables when connected.  

### Cables
*You will only need one Power Brick and Cable but I buy these in 'bulk'.*  
[**USB Power Brick**](https://amzn.to/3ypPlJg)  
[**USB Power Cable**](https://amzn.to/4frXrBO)  

[**Micro USB Panel Mount**](https://amzn.to/3WxF5GO)  
To connect to the ESP32 DevKit and printed case.  
[**3-Pin Cable**](https://amzn.to/4d3WBK0)  
For Dallas temperature sensor or any 3 pin sensors.  
[**4-Pin Cable**](https://amzn.to/3YnmUGu)  
For EZO circuits, I2C or 4 pin sensors.  

### Microcontroller and Circuit Board
[**ESP32 DevKit Board**](https://amzn.to/4chJzra)  
Connects to AquaPi circuit board, but can be used with any custom HAT boards or connecors. This is what controls everything and where the AquaPi software is installed on. (I'm sure you already knew that!)  
*You can use any ESP32 board and any method to connect your sensors to your pins, but the following is what I use for the AquaPi I sell.*  
[**AquaPi Circuit Board**](https://www.capitalcityaquatics.com/store/p/aquapi-circuit-board)  
My custom circuit board with Power and Indicator LEDs, a resistor for Dallas Probes, and terminal blocks for I2C and many GPIO pins. See [Circuit Diagram](https://github.com/TheRealFalseReality/aquapi/wiki/Circuit)  
[**Raspberry Pi 5**](https://amzn.to/4fwea6U)  
A Raspberry Pi to run [Home Assistant](https://www.home-assistant.io/blog/2017/07/25/introducing-hassio/) on. This is the brains of the Home Automation. Learn how to use this to maximize your aquarium automation experience. (If you're here, you may already know this as well and already have a Home Assitanct instance!) (A RPi 4 will work as well)   

### Sensors
[**Dallas (DS18B20) Temperature Sensor**](https://amzn.to/4d7BK8t)  
To connect to one of the 3-Pin Cables, can be daisy chained.  

**Water Level**  
[**Optical Infrared Sensor**](https://amzn.to/46tp89i) x2  
LOW is pin: 33, HIGH is pin: 32  
[**4-Pin Cable Splitter**](https://amzn.to/3ylnZnE)  
To connect 2 IR sensors to a single cable. Connect power(red -> red) and gnd(green -> black) for both sensors. Then, connect the cable signal wire (yellow, pin: 33) to the signal wire of one of the IR sensor's signal wire (yellow -> yellow), you will not use the remaining wire on the the cable (blue) for this sensor. Now, do the same for the other IR sensor, but connect cable signal wire (blue, pin: 32) to the signal wire of one of the IR sensor's signal wire (blue -> yellow), you will not use the remaining wire on the the cable (yellow) for this sensor.   
[WaterLevelBracket](https://github.com/TheRealFalseReality/aquapi/tree/main/assests/STLModels/WaterLevelBracket)  
My custom mount for these sensors. Note that this is a magnetic mount and has a void in the middle for the magnet to be inserted during the print.  

**Water Leak**  
Currently in-progress

[**Atlas-Scientific EZO Circuits**](https://atlas-scientific.com/)  
I provide support for most (hopefully all) EZO circuits. These are connected to the 4-Pin cables, via I2C protocol. Connect yellow cable wire to the corresponding TX/sda pin on the EZO board. Connect blue cable wire to the corresponding RX/scl pin on the EZO board. You can use whatever is easiest for you to do this, but for my custom EZO cases, I use JST connectors to connect the cables to the isolator boards.      

### Optional
[**Heat Shrink Tubing, Color**](https://amzn.to/4doL9Ip)  
To color code sensors for easy identification.  
[**2-Pin Cable**](https://amzn.to/3WxaSrD)  
For any 2 pin (binary) sensors.  
[**3-Pin Cable Splitter**](https://amzn.to/3LVi0c5)  
To daisy chain Dallas sensors.  
[**4-Pin Cable Splitter**](https://amzn.to/3ylnZnE)  
To daisy chain EZO sensors.  
[**Calibration Solutions, pH & ORP**](https://amzn.to/3WuVaxa)  
To calibrate pH and ORP.  
[**Calibration Solutions, pH, ORP and Conductivity**](https://amzn.to/3LVTR5a)  
To calibrate pH, ORP and Conductivity.  
[**Kasa Power Strip**](https://amzn.to/4fseF1V)  
To control various pumps or equipment with Home Assistant.  

## More Information

### [Install AquaPi](https://github.com/TheRealFalseReality/aquapi/wiki/Install)  
### [Setup AquaPi](https://github.com/TheRealFalseReality/aquapi/wiki/Setup-AquaPi)

### [Amazon List](https://a.co/j2iSG09)
This is my personal [**Amazon List**](https://a.co/j2iSG09) of AquaPi parts I use or parts I plan to use. It changes at lot and may not be fully complete. Use as a reference.