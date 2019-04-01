# Server functionality

The server is implemented in Python using [aiohttp](https://aiohttp.readthedocs.io/en/stable/). The library was chosen for ease of use with both web requests (i.e. POST, GET) and websocket connections.

The server functions in a simple way by serving the following:

* Get request from the client side serving the web page to the client.
* Incoming websocket connection and data from the host (Raspberry Pi).
* Incoming websocket connections and outgoing data for real-time monitoring for each client. 

The list of connected clients is kept and they are all updated with the new data server receives from the host. No other information specific for each client is kept at this time.