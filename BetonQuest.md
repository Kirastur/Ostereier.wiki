**This feature is new in Release 1.4**

# Overview
BetonQuest ist a questing system for role play servers.

The ostereier integration gives you the ability to define a quest like "Collect 50 eggs". For this, we added a new _objective_ to the BetonQuest questing system.

# Prerequisits
1. Install the BetonQuest plugin. See https://www.spigotmc.org/resources/betonquest-all-your-adventure-supplies-versatile-quests-in-depth-conversations.2117
1. Verify that the _integration.betonquest_ configuration option is set to _true_ in the ostereier's config.yml

# Limitations
BetonQuest is currently making a fundamental change to their API. Therefore we cannot guarantee that the ingration is working with all older or upcoming versions of BetonQuest. We have developed and tested our intergration with BetonQuest 1.12.8.

Please write us on discord if you have any issues with other BetonQuest versions (see [[Final Remarks]]).

# Features
_Objective_ defines the "goal" the player must reach to trigger an _event_. Well-known objectives are "block" (break some blocks) or "interact" (interact with an entity) or "location" (reach a location). We added a new objective "ostereier". 
## Ostereier objective
To complete this objective the player must collect the specified amount of eggs. The first argument is the amount. It must be a positive integer value. All eggs the player collects are counted. You can also use the _notify_ keyword to display messages to the player each time he updates amount of eggs, optionally with the notification interval after colon.

This objective has three properties: _amount_, _left_ and _total_. _amount_ is the amount of eggs already collected, _left_ is the amount of eggs still needed to complete the objective and _total_ is the amount of eggs initially needed.
