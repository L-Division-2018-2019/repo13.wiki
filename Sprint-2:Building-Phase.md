# Building phase
# Subsystem Name-Cutting system
## Fabrication plan:-
## Things required
*  Aluminium Channel(8mm)
*  Aluminium hollow pipe
*  Nuts and bolts
*  L clamp-(2)
*  Blade
*  Slider part
*  Timing Pulley-(2)
*  Timing Belt

## Process
Drill 2 holes of 8 mm diameter on both aluminium channels and pass both aluminium hollow pipes through both the hols.and fix them by using nuts and bolts.Drill a hole on blade of 3 mm diameter and fix it to the slider part using nuts and bolts
Attach slider part to both of aluminium rods.Check whether the slider part slides linearly through both the rods.Drill a holes on both of aluminium channels in order to attach pulley.



## Sub-System interaction :-
Data interaction:-Data is sent to DC motor through arduino.

Material interaction:-paper processed through rollers is sent for cutting purpose.
 
Energy interaction:-energy is supplied through the adaptar (12V).




## Subsystem integration :-
Attach entire setup to the base part using L clamp and nuts and bolts.Attach foam board to base part and the same foam board attach to DC motor(60 rpm) with the help of motor clamp .Then pass the shaft of DC motor through the hole that is drilled on aluminium channel.Attach pulley on to the shaft of DC motor using nuts and bolts .on another side of aluminium channel attach another pulley .Pass the timing belt through pulleys.attach belt to the surface of slider using suitable glue.



## Program:

* int motorpin=9
* int motorpin=10
* void setup()
* {
*   serial.begin(9600)
*   pinMode(9,OUTPUT)
*   pinMode(10,OUTPUT)
* }


* void loop()
* {
*    digitalwrite(9,LOW)
*    digitalwrite(10,HIGH)
*    delay(6000)
*    digitalwrite(9,LOW)
*    digitalwrite(10,LOW)
*    delay(1000)
*    digitalwrite(9,HIGH)
*    digitalwrite(10,LOW)
*    delay(6000)
*    digitalwrite(9,LOW)
*    digitalwrite(10,LOW)
*    delay(1000)
*   }
## Cutting system image
![](https://user-images.githubusercontent.com/46916791/56883820-6a696f00-6a85-11e9-9dfe-0d85453a652c.PNG)
 
  