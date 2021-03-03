### Description

logger.py is the Python script which handles all logging for the project. Log output is sent to the Python console output and also saved to a .log file.

### Libraries and Code referenced by logger.py

* The datetime library is used to get and format and the current date and time for use in logging
* The os library is used to write to files and directories on the server's filesystem

### .log filenames

The name of the current .log file is determined using the Python strftime() function with the input "./logs/log_%G%m%d_%H%M%S.log". Example output would be 20210302_142108, corresponding to March 2nd, 2021 at the time 14:21:08. %G is the ISO 8601 year, %m is the month as a number (01-12), %d is the day of month (01-31), %H is the hour in 24-hour (military) time, %M is the minute (00-59), and %S is the second (00-59).

### The log() function

The log() function takes two arguments: the message to log as a string and an optional webRequest object. If no webRequest is provided, the function will log using the following structure: "[21:02:17] An example log message". If a webRequest is provided, the function will log using the following structure: "[21:02:17, 127.0.0.1, D6WUKmYjmPKYgdtaAAAB]: An example log message", with "127.0.0.1" being replaced with the IP address of the client and "D6WUKmYjmPKYgdtaAAAB" being replaced with the SID of the client, if applicable. If there is no SID available (e.g. if the user hasn't connected to WebSockets yet), the SID field will be left blank and the message formatted accordingly.

Once the message has been formatted by the function, the contents will be written to the Python console output and added to a new line in the current .log file.