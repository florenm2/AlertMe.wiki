![http://demandware.edgesuite.net/aasq_prd/on/demandware.static/-/Sites-shop-pna-master-catalog/default/dw09b4dff5/images/product/2014/phones-and-home-office/kx-tge275s/Talking-Text-Sender-Alert_400.jpg](http://demandware.edgesuite.net/aasq_prd/on/demandware.static/-/Sites-shop-pna-master-catalog/default/dw09b4dff5/images/product/2014/phones-and-home-office/kx-tge275s/Talking-Text-Sender-Alert_400.jpg)

#AlertMe


_A simple and affordable watchdog for your house._

Mary Floren, May 8, 2016







#Overview

AlertMe is a system to monitor a home and warn the homeowner if their home is too cold, meaning a pipe may have broke or something needs repairing. A TMP36 temperature sensor is connected to an Arduino and the Arduino interprets readings from this sensor. If the temperature drops below a certain threshold, commands are sent to the Motorola c168i to text the homeowner's phone that there is an issue. 



#Inspiration of AlertMe


My uncle recently emailed me about an issue he has been having. He has a lake house in northern Minnesota and only resides there in the summer. For 9 months of the year the house is vacant and during this period the temperature outside drops to exceptionally low conditions. He is not present to check on the house so he has a device that continuously takes the temperature of the basement. If this detects that the basement is too cold, it most likely means that a pipe is broken and action needs to be taken. The device is connected to a landline that immediately calls his cell phone. Keeping this landline year-round for this sole purpose has become too expensive to continue.


I've set out to create a low-cost alternative to this system. Using an Arduino and a temperature sensor, I made a system that will react when the temperature drops below a threshold. The difficult task was be creating a way for this system to communicate with the outside world, as there is no Internet in the house. I found a way to send a text through a phone when the temperature gets too cold.