### Description

app.py is the main Python script that is used for the following tasks:
* Run the Flask web server and route all pages to Twig layouts
* Manage guest and host users for video playback sessions
* Handle websockets users and requests

### Libraries and Code referenced by app.py

* Flask, render_template, and request imported from the Flask library - used for basic web server functions
* SocketIO, send, and emit imported from the Flask_SocketIO library - used for WebSockets communication
* log() function imported from [logger.py](https://github.com/IllinoisTechServicesSRTILab/youtube-sync/wiki/logger.py) - used for logging data to the console output and a .log file.

### Variables used in app.py

* users - stores information about the current users in the video session. See the below section on the users variable for further documentation
* host_sid - the SID of the host user
* chat_history - stores a list of all previously sent chat messages. This is used when a new user joins the session, allowing them to view previous messages.
* url - the URL of the YouTube video that is currently being played
* changing_host - If there is currently a host promotion in progress, this is set to True, which allows users to bypass certain checks before joining.

### The users variable

### Methods in app.py
**Reset()**

The Reset() function takes no arguments and will reset the current session. The following variables will be set to their initial values:
* users
* host_sid
* chat_history
* url

**CurrentHostCheck()**

**CheckIfHost(webRequest, message)**

**ValidateUsername(username, role)**

**HandleMessage(message)**

**WebSocketsConnect()**

**WebSocketsDisconnect()**