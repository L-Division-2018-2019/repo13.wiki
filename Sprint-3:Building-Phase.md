# Building Phase:
# Subsystem name: Validating system
## Fabrication Plan:-
## Things required:-
 * LCD Display(16*2)
 * Push button
 * IR sensor
 * Connecting wires
 * Breadboard 440 points.
 * 12 V Adapter.



## Subsystem integration:
 Connect the pins of LCD display,IR sensor,Push buttons as per the circuit connections using jumper wires(single strand wires) to the breadboard and arduino board.


## Subsystem Interaction:
 * Data interaction:Data is given to the LCD Display.


 * Material interaction:IR sensor detects the paper when inserted.


 * Energy interaction:Energy is supplied to the LCD display,IR Sensor and Push button through 12 V adapter.



## Program:
*   int Size=0,pieces=0;
*   lcd.begin(16,2);
*    while(digitalRead(8)!=0)
*   {
*     lcd.setCursor(0,0);
*     lcd.print("Hello World!");
*     lcd.setCursor(0,1);
*     lcd.print("Insert the Paper");
*   }
*   if(digitalRead(8)==0)
*   {
*     lcd.setCursor(0,1);
*     lcd.print("Paper detected  ");
*     delay(1000);
*     lcd.setCursor(0,0);
*     lcd.print("Length    cm");
*     lcd.setCursor(0,1);
*     lcd.print("Cut    Pieces ");
*     for(Size=0;Size>=0;Size++)
*     {
*       lcd.setCursor(7,0);
*       lcd.print(Size);
*       if(digitalRead(13)==HIGH)
*         break;
*       delay(1000);
*     }
*     for(pieces=0;pieces>=0;pieces++)
*     {
*       lcd.setCursor(4,1);
*       lcd.print(pieces);
*       if(digitalRead(13)==LOW)
*         break;
      delay(1000);
*     }

*   }
# validating system image
![](https://github.com/L-Division-2018-2019/repo13/blob/master/Screenshot%20(55).png)
