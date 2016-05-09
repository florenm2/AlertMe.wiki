#Materials


##Bill of Materials

* Arduino Uno
* TMP36 Temperature Sensor
* Motorola c168i along with charger
* SIM Card (Traditional size, which is slightly larger than the SIM cards phones use today)
* Breadboard
* Wires
* Headset Plug (3/32")



**Arduino Uno** - This is the microcontroller that is programmed to interpret information from the temperature sensor and signal the phone to send a text if the temperature is too low. Its digital I/O pins are used for serial communication with the cellular phone while an analog pin is used to read voltage values from the temperature sensor. 

**TMP36 Temperature Sensor** - A simple temperature sensor that returns analog voltage readings according to the temperature. This voltage is later converted to fahrenheit values in the code. 

**Motorola c168i along with charger** - The phone that is controlled by the Arduino to send texts. It is connected to the Arduino through the 2.5mm headphone jack on the top of the phone. Through serial communications, it receives commands from the Arduino. The charger is important to keep the phone plugged in at all times, letting it last a very long time in the lake house.

**Sim Card** - Used to implement a phone number and cellular service.

**Breadboard and Wires** - Houses the temperature sensor and allows wires to connect multiple parts. 

**Headset Plug (3/32")** - A connector with three contacts; the tip, ring, and sleeve. The tip is the serial tx connection (transmits information), the ring is the serial rx connection (receives data), and sleeve is gnd.  
![https://robrobinette.com/images/Audio/TRS_Pinout.jpg](https://robrobinette.com/images/Audio/TRS_Pinout.jpg)
Source: https://robrobinette.com/images/Audio/TRS_Pinout.jpg








