# Overview
The sanity check removes orphaned eggs (e.g. from a server crash). This is the same as the _initialSanityCheckDelay_, except the check here is executed periodically, and not one-time at server start.

# Parameters in the section "sanity"
### enablePeriodicSanityCheck
    enablePeriodicSanityCheck: true|false
_Default: true_

Enable or disable the periodical sanity check. If set to _false_, no periodical sanity check is done. This does not affect the initial sanity check (see [[Startup]]). If set to _true_, the sanity check is executed according to the given _checkInterval_.
   
### checkInterval
    checkInterval: Integer (Seconds)
_Default: 3600 (one hour)_

The time between two sanity checks.
