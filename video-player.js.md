### Description

The video-player.js file runs on the main page of the application where the videos are played.

### Onload function

The window.onload function performs the following tasks on page load:

- Retrieve the username and desired role from URL parameters
- Create a websockets connection between the client and the server
- If the user is going to be a host, send a message to the server requesting this role

### ReportDisconnection function

The ReportDisconnection function will be called when the user tries to close the page. Before exiting, the client will send a message to the server so that it knows to disconnect this user. The server is able to figure this out on its own, but this message will arrive sooner.