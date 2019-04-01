# Data clean up timer

Data clean up timer contains the logic for removing the readings that are no longer needed. It makes sure that the application continues consuming approximately the same amount of operating memory regardless of how long it has been running.

Whether a reading is cleaned up depends of whether it has reached a cleanable state. The cleanable state is the state where all data handling and data analysis timers that are running have used the reading. 

## Configuration options

* Data clean up interval which determines how long the timer sleep in between when the cleanup code is run.