# Overview
This section deals with the [[Statistic Package]]. The statistic records every single egg pickup and summarizes them to interval based data. You can use the aggregated data to generate various reports, e.g. how many players are collecting how many eggs over the time.

**Note:** The plugin does only deliver the aggregated data, you must use a 3rd party reporting engine for analyzing ond output.

# Parameters in the section "statistic"
## enableStatistic
    enableStatistic: true|false
_Default: false_

Enable or disable the whole feature. The statistic is disabled by default.
## intervalSize
    intervalSize: Integer (minutes)
_Default: 5_

Size of an interval in minutes. An hour (60 min) must be able to be  broken down into intervals without a remainder. So valid values are: 1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30, 60
   
## statisticOutputProvider
    statisticOutputProvider: <See list below>
_Default: FILE_

Select the method for storing the aggregated data.
Possible providers are:
* NONE (Data are only sent via OstereierStatisticEvent)
* CONSOLE (Data are written to server console)
* FILE (Date are written to CSV files into the plugin directory)
* DATABASE (not yet implemented)

Please see [[Statistic Package]] for a description of the CSV output format.
   
## formatDateTime
    formatDateTime: String
_Default: "yyyy-MM-dd HH:mm:ss"_

Format of the printed DateTime values (only FILE) See Java "DateTimeFormatter" for more info about the syntax here.
