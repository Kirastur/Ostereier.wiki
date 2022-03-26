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
To complete this objective the player must collect the specified amount of eggs. The first argument is the amount. It must be a positive integer value. All eggs the player collects are counted. You can also use the _notify_ keyword to display messages to the player each time he updates amount of eggs, optionally with the notification interval after colon. You can use the englisch word `eastereggs` instead.

This objective has three properties: _amount_, _left_ and _total_. _amount_ is the amount of eggs already collected, _left_ is the amount of eggs still needed to complete the objective and _total_ is the amount of eggs initially needed.

## Ostereier Notify Message
If you use the "notfiy" parameter in the _ostereier_ objective, you get an ostereier-specific message. This is customizeable in the ostereier plugin messages.yml file. See the Parameter _BetonQuestEggsToCollect_ there. 

# Example
Let's asume you have a fresh BetonQuest installation. Togeter with the BetonQuest plugin you get a little demo-quest where you must collect wood for the innkeeper. We will change this quest to collect eastereggs instead.

Go to the BetonQuest plugin directroy and open the file _objectives.yml_. Per default this file contains only one line which defines the objective to collect the wood:

    wood: block $block$ -16 events:tag_wood_done,entry_wood_done

No we change it to

    wood: ostereier 5 events:tag_wood_done,entry_wood_done

**Note:** The objective-name is still "wood", but you can change it later in a 2nd step.

If you are using citizens and have still not setup the innkeeper, do so by entering `/npc create innkeeper`. If the innkeeper is not your first NPC, you must change the ID in BetonQuest's _main.yml_. Then login with your player, talk to the NPC and get the wood quest.

If you are not able to start the quest by talking to the innkeeper, you can assign the objective manually to the player by entering `/q objective <Playername> add wood`.

Afther you have assigned the objective, start the ostereier-game and collect the needed eggs. You receive a meessage from BetonQuest when you have fulfilled the objective.

Note: You can reset the objective by entering `/q objective <Playername> del wood`.

As a next step you can adjust the innkeeper's dialog to get a more realistic feeling.






