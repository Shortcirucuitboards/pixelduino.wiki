Welcome to the pixelduino wiki!

I needed a small, bare minimum version of an Arduino board for a small, lightweight PPM to PWM converter and for a Micro 5,8Ghz Bandscanner. After some research i decided to draw my own one.
The name has no deeper sense. Because the name Mini and Nano are in use i needed something small and so i called it *Pixelduino

The Board has it´s own 3,3V V-Reg and is Pincompatible to the Arduino pro Mini. It has no Reset button and no ISP Pins because i don´t need it.

There is a LED on Pin D13 and one on D2/D3 (you can choose with the jumper on the back) or if you need another pin just solder a wire from this pin to the middle pad of the jumer.


BOM:
C1       0,1uF           C0603        CAPACITOR                       
C2       2,2uF           C0603        CAPACITOR                          
C3       470pF           C0603        CAPACITOR 
IC1      MEGA328p        TQFP32-08    MICROCONTROLLER    ATMEGA328P-16AU                     
IC2      TS520533        SOT25        150mA Low Noise LDO Voltage Regulator 
LED1     LEDCHIP-        LED0603      LED (Choose a Color ;-) )
LED2     LEDCHIP-        LED0603      LED (Choose a Color ;-) )
Q1       CSTCR6M00G53Z   CSTCR6M      Resonator
R1       10k             R0603        RESISTOR
R2                       R0603        RESISTOR   For the LED
R3                       R0603        RESISTOR   For the LED  


