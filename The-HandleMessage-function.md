### Description

The HandleMessage function is called when the server receives a WebSockets message. This wiki page outlines the different message types that will be received and the actions that can be taken.

### Join Requests

Join requests are sent when a user is requesting to join a session

#### Guest Join Requests

When a guest requests to join, the server will first check if there is a host in the session. If there is not, the request will be denied. If there is a host, the server will next validate the username using the [ValidateUsername](https://github.com/IllinoisTechServicesSRTILab/youtube-sync/wiki/app.py#methods-in-apppy) function. If this returns True, the user will be let in to the session. If False, the request will be denied with the reason specified by the ValidateUsername function. If a user is let into the session, the server will perform the following tasks:

* Alert the user that their request was approved
* Send the user the chat history
* Send the user the current YouTube video URL
* Alert all current users that someone has joined
* Set the role and username for this user in the users variable

#### Host Join Requests

When a host requests to join, the server will first check if there is already an existing host. If not, the server will next validate the host's username using the [ValidateUsername](https://github.com/IllinoisTechServicesSRTILab/youtube-sync/wiki/app.py#methods-in-apppy) function. If this returns True, the server will let the host into the session and perform the following tasks:

* Alert the host user that their request was approved
* Save their SID to the host_sid variable
* Set the role and username for this user in the users variable

### Host Video Data

Host video data is sent when the host user performs an action that changes the state of their video player (like pausing, resuming, or skipping). The server will send the new data to all guest users.

### Guest Video Data

Guest video data is sent when a guest user performs an action that changes the state of their video player (like pausing, resuming, or skipping). The server will send the new data to all users.

### User Kick Requests

When the server receives a user kick request, it will verify that the sender of the message was the host and if so, alert the specified user that they have been kicked from the session

### User Promotion Requests

When the server receives a user promotion request, it will verify that the sender of the message was the host and if so, promote the specified user to host and demote the message sender to a guest role

### Video URL Changes

When the server receives a URL change request, it will alert all users in the current session that there is a new video URL

### Chat Messages

When the server receives a chat message, it will send the contents to all other users in the session

### Chat Message Removal

When the server receives a chat message removal request, it will verify that the sender of the message was the host and if so, remove the specified chat message for all users.