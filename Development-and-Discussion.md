#Development and Discussion

The majority of my time working on this project was spent testing different ways to get the Arduino to communicate with a phone.

Requirements of the system:
* Does not use Internet
* Cost effective
* Uses little power
* Needs no control outside of an Arduino
* Reliable, low maintenance
* Will last an extended period of time

##Development Process

**Kyocera Rally**


![https://r3.whistleout.com/public/images/phones/Kyocera-Rally/Kyocera-Rally-1-l.jpg](https://r3.whistleout.com/public/images/phones/Kyocera-Rally/Kyocera-Rally-1-l.jpg)


First, I bought a prepaid Kyocera Rally s1370 from Walmart. After taking this apart, I determined the best way to control this phone was through the headphone plug. The phone has TTL capabilities through the headphone jack which allows users who are hearing-impaired or speech-impaired to communicate through typing. Since this functionality accepts inputs that control the phone, I knew I could use the serial communication in this headphone jack to talk to the microcontroller. The phone has a 3.5mm headphone jack which is a very common headphone jack so I had an old pair of headphones that would fit. I cut the headphones and soldered long wires to the wires inside. Then, I found a diagram to explain the sections of the headphone jack (shown in _Materials_), used a multimeter to identify which wire was connected to each section, and connected wires accordingly. 
The Kyocera Rally s1370 uses a Single core Qualcomm QSC6270 230MHz Processor with a Brew MP Operating System. Therefore, with some research on the [brew developer site](https://developer.brewmp.com/resources/how-to/connecting-brew-mp-application-pc-through-usbiport) I learned that AT commands would allow me to program the phone. 
I wrote some preliminary code to write to the phone, however the SIM card I purchased did not fit in this phone. So I tried a second phone.


**Motorola c168i**


![http://www.mphoneguide.com/images/phones/big/Motorola-C168i-1.jpg](http://www.mphoneguide.com/images/phones/big/Motorola-C168i-1.jpg)


I bought a Motorola c168i off of eBay and my SIM card fits. It is not activated yet, my uncle will add a line to his plan if he chooses to use this system. Therefore, the commands are not functional because the phone does not have service. 

This phone also has TTL capabilities, meaning it can be controlled through the headphone jack. I found documentation on writing to this phone on this site: [Remote Car Starter - Controlling the Motorola c168i with Arduino](http://sheffiel.blogspot.com/2011/02/remote-car-starter-controlling-motorola.html). Seeing this example allowed me to adjust the logic and commands to fit the needs of my program. To learn more about what I could do with the AT commands, I continuously referred to [the AT Commands Set](https://www.arduino.cc/en/uploads/Main/Quectel_M10_AT_commands.pdf). This phone has a 2.5mm audio jack so I needed to buy a 3/32" headset plug and solder wires to the leads in order to connect the phone to my breadboard.


I am satisfied with this solution, however I figured I would try one more alternative since I cannot test the Motorola c168i without a phone plan.


**Blu Jenny T177**


![http://www.staples-3p.com/s7/is/image/Staples/s0921177_sc7?$splssku$](http://www.staples-3p.com/s7/is/image/Staples/s0921177_sc7?$splssku$)


My roommate recently went on an Engineers Without Borders trip to Ecuador. While there, the group purchased prepaid phones and my roommate still has hers. I wanted to try to use this for testing purposes phone because it still has some unused prepaid minutes. This phone is a Blu Jenny T177. The only input to this is a mini USB. After finding a spare mini USB cord, taking it apart, and soldering some long wires to it, I found that it is very difficult to use this directly with an Arduino. In order to avoid breaking my Arduino I would need an adapter for the mini USB connections. Instead of using the tx, rx, and gnd connections found in the headset plugs, it has wires for vcc, gnd, Data +, Data -, and ID. Without an adapter, it would be risky and complicated to use and I did not feel it was worth buying an extra part simply for testing purposes, therefore I did not program this phone at all.




##Future Alterations

When I continue development on this project, I have a few ideas to try. First of all, sserial2mobile is an Arduino library that may simplify or change possibilities of my code: [sserial2mobile](https://code.google.com/archive/p/sserial2mobile/). 

Secondly, I would consider using a newer phone and using a Bluetooth connection between the Arduino and the phone. This may make it easier to add multiple temperature sensors throughout the house, as they would not need to be directly connected to the phone. However, this may be slightly more pricey.

Something I want to keep in mind in any future projects is that I was fortunate to work with an At&t and a TMobile phone because they use GSM, Global System for Mobile Communications. It is the type of radio system used in the phone and many other major carriers use CDMA, or Code Division Multiple Access. It is much easier to develop for GSM and to switch between phones, which is useful in a setup like this. 