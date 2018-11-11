Welcome to the RefrigeratorDoor wiki!

# Project Plan

## Arduino platform

1. Prototype built on Arduino Uno R3

Overly complicated, too many LEDs, box was too small. It seems to be a bit of a pain to get much sound out of an Arduino, but it is probably a lot easier to turn something else on and off that makes noise.

2. Rework with minimal parts:

* [Setting up an Arduino](https://www.arduino.cc/en/Main/Standalone)

* [Build Your Own Arduino for Five Dollars](https://www.youtube.com/watch?v=sNIMCdVOHOM)

## PhotoInterruptor

A hint: the LED part has the triangle diode thing on it. The photo transistor side may have H and Y. The Y side is positive, the H side is ground. 

![Circuit Diagram for Photo Interrupt module](https://github.com/hamsterlabs/RefrigeratorDoor/blob/master/PhotoInterrruptorCircuit.PNG)

As far as I know, there is not previously a library for using a photo-interruptor with an Arduino, so I am writing one. It is in the repository, not tested yet.

* [Sunfounder PhotoInterruptor](https://www.sunfounder.com/learn/sensor_kit_v1_for_Arduino/lesson-14-photo-interrupter-sensor-kit-v1-for-arduino.html)

* [What does a PhotoInterruptor Look Like?](https://www.amazon.com/Uxcell-Pieces-Interrupter-Optical-Slotted/dp/B008DG96F8/ref=sr_1_fkmr0_3?ie=UTF8&qid=1541905434&sr=8-3-fkmr0&keywords=photointerrupter+arduino)  And I prefer doing it this way.


