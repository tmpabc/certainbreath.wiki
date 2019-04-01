# Host functionality

The host code runs on the Raspberry Pi and contains the logic key to the Certain Breath project.

The sections below outline the 

## Data structures

Custom data structures are used to communicate application specific.

* [Reading data structure](https://github.com/tmpabc/certainbreath/wiki/Reading-data-structure)
* [Reading status data structure](https://github.com/tmpabc/certainbreath/wiki/Reading-status-data-structure)

## Timers

The majority of host functionality is implemented in a parallel manner using the [CppTimer interface](https://github.com/berndporr/cppTimer). 

### Data handling timers

* [Data transfer timer](https://github.com/tmpabc/certainbreath/wiki/Data-transfer-timer)
* [Data clean up timer](https://github.com/tmpabc/certainbreath/wiki/Data-clean-up-timer)
* [Data recording timer](https://github.com/tmpabc/certainbreath/wiki/Data-recording-timer)

### Sensor timers

* [Temperature sensor timer](https://github.com/tmpabc/certainbreath/wiki/Temperature-sensor-timer)
* [Pressure sensor timer](https://github.com/tmpabc/certainbreath/wiki/Pressure-sensor-timer)
* [Fake sensor timer](https://github.com/tmpabc/certainbreath/wiki/Fake-sensor-timer)

### Data analysis timers

* [Pressure analysis timer] (https://github.com/tmpabc/certainbreath/wiki/Pressure-analysis-timer)
* [Temperature analysis timer] (https://github.com/tmpabc/certainbreath/wiki/Temperature-analysis-timer)



