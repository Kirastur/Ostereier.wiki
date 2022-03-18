**_This event is new in Version 1.3_**

# Overview
This plugin has three different reporting systems.
1. In-Game realtime reporting
2. Historical reporting using an [[EconomyProvider]]
3. Statistical reporting

Please see [[Statistic Package]] for more information.

# Statistical
Every time a player picks up an egg, a _CollectDetaiEntry_ Record is created and stored in memory. Wenn an interval has finished or a game has stopped, these detail data are summarized to inverval-based aggregated data. The plugin has a build-in default aggregation, but you can build you own aggregation build on the dimensions you want. To do this, you can listen to this event and setup your own summarization algorithm.

**Important:** Your plugin must load **before** Ostereier, so on server shutdown you can receive the final reporing data when the game stopps.



# OstereierStatisticEvent Class
This Event is send **asynchronous** during normal server opertation and synchronous on server shutdown.

## getIntervalStart
    public LocalDateTime getIntervalStart()
Returns the startpoint of the aggregation interval. This is not the occurence of the first collect. A game can be started in the middle of an interval, but even in this case, you get the startpoint of the global interval (see _getSegmentSize_). It is guaranteed that you don't get detail data from before interval start.

## getCollectDetails
    public Collection<CollectDetailEntry> getCollectDetails()
Get a collection of all detatil data which must be processed. You can rely that the same detail data is not sent in two different events, and no detail data is forgotten. The event is sent for two reasons:
* A game has ended
* The interval has finished and a new interval is starting

So there can be circumstances that for the same world and interval two events are sent (with different data), e.g. if in the same interval a game starts, stopps and then starts again.

## getWorlds
    public Set<World> getWorlds()
Get a list of worlds the _getCollectDetails_ list has data from.

## getSegmentSize
    public int getSegmentSize(World world)
Get the duration the data are collected for the given world. If the game was already running before the interval-start and is still running when the interval ends, the value is exact the size of the interval (in seconds). But if the game was started or stopped in the middle of the interval, the segmentSize is only this part of the interval where the game was active. So this value can be used for "average"-calculations.

## getAggregateds
    public Collection<AggregatedEntry> getAggregateds()
The plugin has a build-in default aggregation. This event is send after the default aggregation has finished. So you can use this event to collect the aggregation results and store it in a place where the plugin has no dicrect connector for. (Note: This event is sent even if the _statisticOutputProvider_ is NONE).

## CollectDetailEntry Record
This record contains all detail information about one specific egg collect.

    public record CollectDetailEntry(LocalDateTime timestamp,
                                     World world,
                                     Coordinate coordinate,
                                     ConfigEgg egg,
                                     int rewardAmount,
                                     String rewardCurrency,
                                     OfflinePlayer player)
