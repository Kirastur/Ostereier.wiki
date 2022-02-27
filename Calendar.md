# Overview
You can start the game manually with `/ostereier game start`. Or you can command the plugin to start the game automaticall at a given time  (e.g. easter saturday)
   
To use this autostart-featue, you must set:
1. The date and time when the easter egg hunt starts
2. The date and time when the easter egg hunt ends
3. The worlds in which the game should start at the given time
   
Please use simple-ISO timeformat here: "YYYY-MM-DD HH:MM"
* The hours must be given in 24h-format.
* The timezone (e.g. MEST) is always local to your server.
   
# Parameters in the section "calendar"
### enableCalendar
    enableCalendar: true|false
_Default: true_

Enables or disable the calendar feature.

### eventStart
    eventStart: DateTime
_Default: 2022-04-16 22:00_

Start of the easteregg event

### eventEnd
    eventEnd: DateTime
_Default: 2022-04-24 17:00_

End of the easteregg event.

### worlds
    worlds: <List of Worlds>
_Default: [world]_

Worlds where the game can be switched on and off based on the calendar.
