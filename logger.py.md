### Description

logger.py is the Python script which handles all logging for the project. Log output is sent to the Python console output and also saved to a .log file.

### .log filenames

The name of the current .log file is determined using the Python strftime() function with the input "./logs/log_%G%m%d_%H%M%S.log". Example output would be 20210302_142108, corresponding to March 2nd, 2021 at the time 14:21:08. %G is the ISO 8601 year, %m is the month as a number (01-12), %d is the day of month (01-31), %H is the hour in 24-hour (military) time, %M is the minute (00-59), and %S is the second (00-59).