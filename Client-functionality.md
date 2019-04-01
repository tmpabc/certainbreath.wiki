# Client functionality

The client-side functionality (user-facing website `certainbreath.herokuapps.com`) shows two graphs displaying the current pressure and temperature detected respectively. Additionally, the alerts associated with hyperventilation and low breathing frequency are displayed as well.

The data is streamed live from the server (which gets the live information from the Raspberry Pi host) via a websocket connection.

The user-facing website is a prototype to showcase the functionality and does not necessarily represent how the final product would look like.