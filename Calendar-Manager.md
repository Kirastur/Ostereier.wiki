# Overview
The Calandar is part of the _Mode Manager_. It reads the calendar setting from the calendar sectopn of the config file. As soon as the curremt DateTime reaches the _eventStart_ time (defined in the _calendar_ config section), it starts the game in all worlds given in the _worlds_ configuration parameter. When the current dateTime reaces the _eventEnd_ the game end in these worlds. 

# API-functions
### isCalendarActive
    public boolean isCalendarActive()
Returns _true_ if the current time is between _eventStart_ and _eventEnd_ (and the _enableCalendar_ config-param is _true_), otherwise false. 

### adjustGameToCalendar(World world)
    public boolean adjustGameToCalendar(World world) throws OstereierException
Normally the calender activates the world only once (when the current DateTime reaches the _eventStart_ time or the server starts). And it deactivates the game only once when the current DateTime is _eventEnd_. But with this function you can perform an additional check, which means it starts or stops the game in the given world according to the current DateTime.

### adjustGameToCalendarInAllWorlds()
    public void adjustGameToCalendarInAllWorlds() throws OstereierException
Performs an additional calendar check for all worlds, which means start or stop the game there according to the current DateTime.