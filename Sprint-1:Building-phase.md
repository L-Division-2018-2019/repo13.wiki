# Building Phase:-
##  Subsystem Name:Rolling system
### Fabrication Plan:

Things required
* 1)Nylon rod of 22 cm length
* 2)Aluminium rod(7 mm)-2 pieces each of length 6 cm
* 3)Foam board (21×27 cm) -3 mm thickness
* 4)Gears-2(5 mm)
* 5)Nuts and bolts
* 6)Aluminium Channel-(Length-29 cm).


 ## Process
First drill the holes of 7 mm diameter at both ends of rollers,then attach aluminium rod at both the ends of rollers .

## System Interaction
* Data-interaction:-data is given to DC motor through arduino.so as to control rotation of rollers.

* Material interaction:-paper is fed to the rollers.

* Energy interaction:-energy is supplied to the rollers through the adaptar.


## Subsystem-Integration
A foam sheet of 3 mm thickness is attached to aluminium channel to both ends .Then exactly at half of the distance measured from end of the foam sheet,fix rollers.At the end of the roller,fix 30 rpm DC motor to base part using motor clamp and nuts and bolts.Then fix gears to the shaft of DC motor using nuts and bolts.Then fix another gear at one end of the rod which is connected to rollers.


## Program:
* int motorpin=11
* int motorpin=12
* void setup()
* {
*    serial.begin(9600)
*    pinMode(11,OUTPUT)
*    pinMode(12,OUTPUT)

* }

* void loop()
* {
*    digitalwrite(11,LOW)
*    digitalwrite(12,HIGH)
*    delay(4000)
*    digitalwrite(11,LOW)
*    digitalwrite(12,LOW)
*    delay(8000)
* }

## Rolling system image   
![](https://user-images.githubusercontent.com/46916791/56883555-ad771280-6a84-11e9-97f7-89516fd2aa0e.PNG)
   
