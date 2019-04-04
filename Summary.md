Our project was focused on the design and assembly of a baby monitor system based around the Raspberry Pi 3. We wanted to be able to monitor the breathing pattern of a baby and act on time in case we detected something atypical about his/her respiratory cycle. We also wanted to make our design robust and reliable, hence we used force sensitive resistors (FSR). With these we were able to measure respiratory rates, inhalation and exhalation depths to a high precision without designing a complex circuit. In order to make our application more versatile, we also installed two negative temperature coefficient (NTC) thermistors. With both of these sensors based on the same working principle of decreasing resistance with higher loads, we were able to create a four channel measurement device.

Figure 1. depicts a simple block diagram of our hardware. Using two separate FSRs and two separate thermistors, we connected all input channels into an analogue multiplexer for minimising complexity in the digitalisation process. Analogue channels were then passed through an amplifier and fed into an analogue-to-digital converter. All these components laid down on a in-house made PCB. The PCB was then connected on the Raspberry with a 40-pin connector (for maximum durability). 

![Top-level diagram](https://github.com/tmpabc/certainbreath/blob/master/resources/images/toplevel.png)

Figure 1 – Top level hardware layout
 
For digitalisation we used the Serial Peripheral Interface (SPI) on the Raspberry Pi. With the reference voltage set to 3.3 Volts, we were able to 1:1 map all our analogue data onto the 13 bit ADC, giving us over 8000 digital bins to fill and a maximum resolution of 0.4 mV. This accuracy was more than sufficient for our application and so some cost elimination might be realised with using a lower resolution ADC. 

Received bytes were converted and scaled, followed by an analysis done on the incoming data. Certain threshold conditions were created for the various alert cases: breathing stopped, hyperventilation detected, loss of cabin pressure and sleep mode (no alarm is triggered). An alarm signal was sent out once any of these thresholds were exceeded, turning on two vibration motors and an indicator LED. An alert message was also sent through our web application. 
The webaplication providing two graphs of temperature and pressure was created for the convenience of the parent, which can be accesed from either a phone or a PC. 

The final product was sanwidched between 3 Plastazone lightweith foam sheets. This provided conveninece and easy installation into a crib or a bed. 

![Main](https://github.com/tmpabc/certainbreath/blob/master/resources/images/resources/images/Main.jpg)