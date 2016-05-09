#Circuit Design

The circuitry is very basic. I have a TMP36 temperature sensor connected to the Arduino to be read via an analog pin. With the flat face of the temperature sensor facing forward, the left pin connects to the power supply, the middle connects to an analog output, and the right pin connects to ground. In my circuit I used Arduino's 5V pin for the power supply and A0 for the analog pin.

The wire of the headset pin that is connected to the tip is the tx connection and is inserted into the digital pin 2 of the Arduino. The wire of the headset pin that is connected to the ring is the rx connection and is inserted into the digital pin 3 of the Arduino. The remaining wire, the sleeve, is connected to the common ground on the breadboard.

My diagram:
![http://i65.tinypic.com/2chkzyg.png](http://i65.tinypic.com/2chkzyg.png)