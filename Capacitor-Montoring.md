# Cloud Watch
Links and explanation of how this is set up.

# Log files
All logs can be find under the following directory: /home/ubuntu/data/logs/capacitor.
A new log file gets created every time the server is started/restarted. The log name starts with 'app-' followed by date and time (YYYY-MM-DD-MM-SS) followed by '.log'.

To open a log file, use the 'tail' command in Linux to open the latest portion of the log.

For example: 
`tail -f app-2022-03-15-13-42.log` (-f to follow the latest updates to the log file).

