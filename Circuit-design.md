# Circuit schematic #

A simple circuit schematic is provided below, with the four input sensosrs connecting to the multiplexer. The multiplexer forwards the signal to the ADC through the amplifier that is then connected to the raspberry. For powering the multiplexer and the amplifier, we used the 5V supply, all other components and reference voltages are made with 3.3 Volts. 

Sensors: 

* Thermistor 1: 10 kOhm reference resistor, 3.3 V supply
* Thermistor 2: 10 kOhm reference resistor, 3.3 V supply
* FSR 1: 2 kOhm reference resistor, 3.3 V supply
* FSR 2: 2 kOhm reference resistor, 3.3 V supply

Other components:

* ADC: 3.3V supply, 3.3V reference, through SPI pins: 21,23,24
* Op-Amp: 5V supply, negative feedback, 3.9 kOhm, 8 kOhm, giving 1.5 gain
* Multiplexer: 5V supply, 4 channels used, GPIO: 
* Output switch: 3.3V supply, switchign between supply and ground

![](https://github.com/tmpabc/certainbreath/blob/master/resources/images/elecschematic.png)

# Multiplexer wiring #
![](https://github.com/tmpabc/certainbreath/blob/master/resources/images/multiplexer_2.png)