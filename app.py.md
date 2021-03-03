### Table of Contents
* [Description](#description)
* [Libraries and Code referenced by app.py](#libraries-and-code-referenced-by-apppy)
* [Variables used in app.py](#variables-used-in-apppy)
* [The users variable](#the-users-variable)
* [Methods in app.py](#methods-in-apppy)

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

The CurrentHostCheck routes the '/current-host-check' page and returns True or False based on if there is currently a user hosting the session

**CheckIfHost(webRequest, message)**

The CheckIfHost function takes a webRequest and a message object and verifies that the SID of the sender of the webRequest matches the SID of the known host. If there is a mismatch, the function will report this infraction to the server log.

**ValidateUsername(username, role)**

The ValidateUsername function takes a username and a desired role and returns True if the username requirements have been met or False if they have not been met.

Username requirements are:
* Username must be >= 20 characters in length
* The username cannot contain the following characters: <>()
* The username cannot be blank
* The username cannot have already been taken by another user

**HandleMessage(message)**

The HandleMessage function is called when the server receives a WebSockets message. See the [HandleMessage wiki page](https://github.com/IllinoisTechServicesSRTILab/youtube-sync/wiki/The-HandleMessage-function) for further documentation

**WebSocketsConnect()**

The WebSocketsConnect function is called when a WebSockets client connects to the server. This function will log the event, store the user's SID in the users list, and return a message to the client telling them that the connection was successful.

**WebSocketsDisconnect()**

The WebSocketsDisconnect function is called when a WebSockets client disconnects from the server. The function will log the event. If the leaving user was a guest, it will alert other users in the session that the user has left. If they were a host, the session will be shut down and all users will be kicked.