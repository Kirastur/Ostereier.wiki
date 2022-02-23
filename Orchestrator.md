# Overview
The Orchestrator is the "Manager of Managers". He is responsible to start the different Managers (subsystems) in the correct order an initialize them by registering the out-of-the-box listener, event handler, scheduled tasks etc.

The OstereierAPI is just a simple wrapper around the Orchestrator to have a centralized point for presenting selectecd funtions from all managers to the upper application.

If you customize one of the Managers, you had to override the appropriate "create..." function and instanciate your own version of the Orchestrator.

Only one orchestrator can register itself an API. You you must set _passiveMode_ to _true_ in the config startup before you start your custom orchestrator. Or you decide to make your orchestrator private by overwriting the `setAPI()` function.