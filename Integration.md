# Overview
We have integration hooks for different plugins. To enable them you must set the flag to "true" and install the plugin on your server.

Normally you can leave all hooks enabled, but if the plugin has changed its API and the Ostereier intergration throws an exception, you should disable it here and notify us, so we can fix it.    The settings here are only read at serverstart.

    integration:
       vault: true
       theneweconomy: true
       citizens: true
       placeholderapi: true
       heliumballoon: true
       betonquest: true

Please see [[Integrations]] for more information about the hook into the plugins mentioned above.
