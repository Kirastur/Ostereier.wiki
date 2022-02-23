# Overview
The Calandar is part of the _Mode Manager_. It reads the calendar setting from the calendar sectopn of the config file

	// Mode Manager
	public boolean isCalendarActive() {
		return modeManager.isCalendarActive();
	}

	public boolean adjustGameToCalendar(World world) throws OstereierException {
		return modeManager.adjustGameToCalendar(world);
	}

	public void adjustGameToCalendarInAllWorlds() throws OstereierException {
		modeManager.adjustGameToCalendarInAllWorlds();
	}

	