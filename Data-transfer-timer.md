# Data transfer timer

The data transfer timer periodically checks for new readings and sends them to the server through a web socket connection. More information about web communications can be found in the [Web communications](https://github.com/tmpabc/certainbreath/wiki/Web-communications) page.

## Transferred content

The timer constructs a JSON list of readings (the reading data structure can be represented as a JSON object via its .toJson() method). The JSON list is sent out as a string.

## Available configuration options

* Data transfer interval. Indicates how often new data is checked for and send out.