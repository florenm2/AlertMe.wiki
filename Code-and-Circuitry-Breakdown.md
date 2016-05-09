#Code

The code for this project, which can be found on the master branch in the file _AlertMe.ino_, is fairly simple to understand and customize. 




It begins by establishing serial communication in digital ports 3 and 2. Port 3 is rx, or the receiver, and port 2 is tx, or the transmitter of data. Analog pin 0 is established as the pin to read the temperature sensor values. Pin 13 is set as an output for the LED on the Arduino to light up as a way to check that the code is working. The baud rate is set to 4,800 because that is the maximum baud rate the serial communication to the Motorola c168i can handle.

`SoftwareSerial mySerial(3, 2); // RX, TX pins`

`const int tempPin = 0;`

`void setup() {`

`pinMode(13, OUTPUT); // pin 13 is digital out (LED)`

`mySerial.begin(4800); // Serial connection, baud rate 4800`

`}`
 



The code then enters a loop that continuously reads and converts the voltage to degrees fahrenheit. If the temperature is above 50 degrees it re-enters the loop.

If the temperature is below 50 degrees then the LED is turned on and the phone is "woken up" using an AT command. The phone is then set to SMS mode and a text is created with a hardcoded cell phone number and message. Next, the message is ended and sent and the message is deleted. 

When this is completed, there is a delay of a minute to save the user from getting a text every few seconds when the loop is continuously repeated. 

`void loop(){`

`float voltage, deg;`

`voltage = analogRead(tempPin) * 0.004882814;`

`deg = ((voltage - 0.5) * 180.0) + 32.0; //converts voltage to degrees in fahrenheit`
 
`if (deg < 50 ){ // if the temperature drops below 50 degrees fahrenheit`

`digitalWrite(13, HIGH); // Turn LED on`

`mySerial.println("AT"); // Send AT command to wake up cell phone`

`//delays let the phone complete each step before moving on`

`delay(1000);`

`mySerial.println("AT+CMGF=1"); // SMS mode`

`delay(1000); `

`mySerial.println("AT+CMGW=\"+16302906004\""); // for now, writes to my cell phone number`

`delay(1000);`

`// write the warning contents of the text to be sent`

`mySerial.print("WARNING: The temperatute in the lake house is below 50 degrees. There may be an issue.");`

`delay(1500);`

`mySerial.write(byte(26)); // end of message`

`delay(1500);`

`mySerial.println("AT+CMSS=1"); // Sends message at index of 1`


`delay(1500);`

`digitalWrite(13, HIGH); // Turn LED on.`

`delay(10000);`

`mySerial.println("AT+CMGD=1"); // Deletes message at index of 1`

`digitalWrite(13, LOW); // LED off`

`delay(60000); //wait a whole minute`

`}`

`}`




Code I referenced is included in the _Sources_ folder of the master branch.

***

#Circuitry

The circuitry is very basic. I have a temperature sensor connected to the Arduino to be read via an analog pin. The headset pin that plugs into the phone is connected to digital pins 2 and 3. 

My diagram:
![http://i65.tinypic.com/2chkzyg.png](http://i65.tinypic.com/2chkzyg.png)