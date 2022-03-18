# Overview
The plugin collects statistical data how many eggs are collected, how much players are involved and what they have earned. For this the plugin collects the detail data about each collected agg and summarize them to intervals.

The statictic package is disabled by default. You can enable it in the plugin configuration.

# Default aggregation
## Cube definition
The default aggregation alorithm uses the following selection criterias ("Dimensions"):
* Interval Start
* World-Name
* Egg-Name
* Reward Currency

For each combination of these criterias it summarize the following values:
* Segment size (see below)
* Eggs collected
* Rewards given
* Active players

## Interval size and Segment size
The default size of an interval is 5 minutes (you can change this in the config). The first interval always starts at minute 0, for example 9:00 AM. This interval runs 5 minutes until 9:05 pm when the next interval starts and so on. So for the 9:00 AM interval all aggs are counted which are collected between 9:00 AM and 9:05 AM.

If the game starts before 9:00 AM and ends after 9:05 AM, the eggs can be collected during the whole interval. But if the game starts at 09:03 AM, the players can only collect the egs for 2 minutes, not 5. If you now try to calculate an average, you cannot use the interval size as basis. For this you can use the segment size. The Segment size counts the seconds the game is active in this interval. If the game starts before intervalstart and ends after the interval has ended, the segment size is equal the interval size (5 min = 300 seconds). But if like in our example the game has started at 9:03 PM, the segment size is 120 (2 min).

## Aggregated values
The "eggs collected" is the number of eggs which are collected by the players. If you use a design with for example two different egg types ("DemoEgg1" and "DemoEgg2"), you get two different interval data rows (one line for each egg type). 

"Rewards given" are the points rewarded to all players for collecting the eggs.

"Active Player" are the number of different players who have colleced at least one egg during the interval.

# Output
The normal output for the aggregated data is to write them into a file. The files are located in the subdirectoy _statistic_ inside the plugin's config directory. The system creates a new file for each day. The output format is CSV which means eachs line is one aggregation, and all values are separated by ";". So it's simple to import the data into you spreadsheed software, e.g. Excel. For the order of the data see "Cure definition" above.

The plugin does not delete old files, so it is you job to purge this directory on a regular base.

# Special handling
An new line is written to the output file in the folling circumstances
* An interval has finished and a new interval starts
* A game has ended (then the data ware wirtten instatnly and the system is not waiting for the end of the interval to calculate them)

So it can be happen that you have two entries wth the same combination of dimensions (e.g. a game starts, stops, and start again in the same interval). If you want to import the data from the file into the database, you cannot use an unique index on the dimensions.

# Customizing of the aggregation
If you want to setup your own aggregation, you must listen to the [[OstereierStatisticEvent]]. This event contains the detail data for each colleced egg in the aggregation interval.
