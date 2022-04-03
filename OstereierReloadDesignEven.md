# Overview
The Design is part of the configuration an consists of the following components:

* [[Heads]] (Custom Head definition)
* [[Eggs]] (Egg definition)
* [[Templates]] (Grouping eggs togeter)

Additional the [[Spawnpoints]] reside on top of the design.

Normally the design is taken from the local file system, but you can implement you own handler to take the design from other sources, e.g. a database. For this, you had to listen to this event and set your own design there.

**Note:** This event is sent during the reload-process after the ostereier config.yml was reloaded. So the subsystem configs are up to date when this event is thrown.

**´Note:** This event is called synchronous. We are planing an async call in the future.