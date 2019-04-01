Although not particularly necessary (SMD mounts can be used for breadboard testing), a DIP version of the designed PCB was built on a breadboard to test functionalities. The multiplexer switching was tested with two channels used to check software reliability and resolution accuracy. 

The temperature sensor and the pressure sensor were all calibrated and the final reference resistors were picked: 2 kOhm for the FSRs and 10 kOhm for the thermistors.

Final GPIO pins were also tested, together with the SPI pins. Byte conversion and the final dimension conversion (from voltage to temperature) were also tested. Our test mass was around 2kgs, this is estimated given a maximum baby weight of 10 kg (see [baby size chart](https://www.kohls.com/media/digital/ecom/size-charts/newborn/html/Vitamins-Baby-size-chart.html) @12 months). We assumed at least 5 pressure points of a baby laying on his/her back: head, shulders, lower back, legs (2), resulting in approx 2 kg of mass concentrated on the pressure pads. Our sensors therefore, needed to have the best accuracy for small deviations around the fixed load (inhalation - load increases, exhalation - load decreases). The component specifications were not satisfactory and the final selection of 2 kOhm was based on testing with various resistors and eventually achievening 1.6 V response with 2 kOhms (50% saturation at zero point 1.6 V = Vref/2, where Vref is 3.3 V). 

Some pictures of the initial testing and prototype testing with the final sensor wires inserted. 

![](https://raw.githubusercontent.com/tmpabc/certainbreath/master/resources/images/breadboard_prototype.jpg)
![](https://raw.githubusercontent.com/tmpabc/certainbreath/master/resources/images/breadboard_prototype2.jpg) 