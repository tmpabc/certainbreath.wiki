# Pressure analysis timer

Pressure analysis timer perform the analysis of running data that determines:

* If there is a baby on the mat.
* If the baby is hyperventilating.
* If the breathing of the baby is too slow.

Alerts are generated for the last two cases.

## Configuration options

* Pressure analysis interval determining how often the breathing should be analysed.
* Pressure analysis running time determining how long the interval that is analysed should be.
* No breathing threshold determining the breathing frequency under which the baby is considered to be breathing too slowly.
* Hyperventilation threshold determining the breathing frequency threshold that needs to be met for the baby to be considered hyperventilating.
* Noise threshold. The threshold under which for variations in pressure are considered to be noise rather than breathing.
* Weight threshold determining the pressure threshold that needs to be met for the baby to be considered on the mat.