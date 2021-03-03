### Description

app.py is the main Python script that is used for the following tasks:
* Run the Flask web server and route all pages to Twig layouts
* Manage guest and host users for video playback sessions
* Handle websockets users and requests

### Libraries and Code referenced by app.py

* Flask, render_template, and request imported from the Flask library - used for basic web server functions
* SocketIO, send, and emit imported from the Flask_SocketIO library - used for WebSockets communication
* log() function imported from [logger.py](https://github.com/IllinoisTechServicesSRTILab/youtube-sync/wiki/logger.py) - used for logging data to the console output and a .log file.

### Methods in app.py

