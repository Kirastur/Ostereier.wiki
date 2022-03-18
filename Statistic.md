# Overview
The plugin collects statistical data how many eggs are collected, how much players are involved and what they have earned. For this the plugin collects the detail data about each collected agg and summarize them to intervals.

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

## Segment size





