## Overview
The vote random plugin offers a vote to force shuffle the teams either for a set duration or for the next round.

**There are five team balancing modes available.**

1. Pure random.

2. Past scores based. When a round ends, all player's scores are saved. When the random vote is called later, the past round's scores are used to balance the teams. Anyone with no past score on record or with a past score of 0 is randomised.

3. NS2Stats Elo ranking based. This obviously requires NS2Stats to be installed. It will use the Elo ranking saved for each player from NS2Stats to place players with a stored Elo ranking evenly between the teams, then use the fallback method to sort the remaining players that do not have a ranking stored.

4. Past KDR based. Same as the score based, except it stores and uses each player's kill to death ratio to balance the teams. Anyone with a past KDR of 0 is randomised. Assists count for half a kill.

5. Using the game's built in skill ranking. This ranking is tracked in some servers and is a fairly reliable data source for balancing. However, the game sometimes has issues getting the ranking data and may leave everyone with a 0 skill rank. This is a problem with the game, not Shine. **This mode is not available in NS2: Combat.**

For score and KDR based, data is stored in a JSON file for the past 3 rounds by default. This means that balancing works even after map changes, as it still has the last rounds of data.

If you wish to make a player immune to being forced onto a team, give them access to **sh_randomimmune**.

## Config
The default config file should look like this:

```json
{
    "RandomOnNextRound": true,
    "Duration": 15,
    "MinPlayers": 10,
    "PercentNeeded": 0.75,
    "InstantForce": true,
    "BlockTeams": true,
    "BalanceMode": 1,
    "FallbackMode": 4,
    "UseStandardDeviation": true,
    "StandardDeviationTolerance": 40,
    "VoteTimeout": 60,
    "AlwaysEnabled": false,
    "MaxStoredRounds": 3,
    "IgnoreCommanders": false,
    "IgnoreSpectators": false,
    "BlockAfterTime": 0,
    "ReconnectLogTime": 0
}
```

The file should be called “VoteRandom.json” and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

|Option|Description|
|------|-----------|
|RandomOnNextRound|If true, then a vote for random teams will mean that players will be forced onto random teams next round.|
|Duration|If RandomOnNextRound is false, then a vote for random teams will force new players onto random teams for this many minutes. If BlockTeams is true, then it will also block team changes for this many minutes after a vote.|
|MinPlayers|Minimum number of players needed on the server for random vote to be enabled.|
|PercentNeeded|Percentage of players needing to vote for random teams for it to pass.|
|InstantForce|For time based random forcing, this will instantly shuffle the teams when a vote for random teams passes.|
|BlockTeams|Sets whether to block team changing when random teams are enabled (either for an entire round, or for the duration set).|
|BalanceMode|Sets the method the plugin should use to balance the teams. See the explanation above for each mode.|
|FallbackMode|If you are using Elo based sorting, then this method will be used if the Elo sorting fails (unable to connect to NS2Stats). If you are using skill rank sorting, this method will be used to sort those with a 0 skill rank.|
|UseStandardDeviation|If true, then sorting will attempt to minimise the difference in standard deviation of the score ranking value in use between the two teams as well as the average. This _should_ result in fairer teams.|
|StandardDeviationTolerance|This value controls how much of an increase in the difference between the standard deviation of the teams is allowed when the difference in averages can be lowered but the difference between standard deviations cannot.|
|VoteTimeout|After this many seconds with no votes, the vote count is reset to 0 if it never passed.|
|AlwaysEnabled|Forces teams to be shuffled at the start of each round and disables the vote.|
|MaxStoredRounds|For score or KDR based sorting, this is how many rounds worth of data to keep stored for use in balancing.|
|IgnoreCommanders|Sets whether to ignore commanders when sorting.|
|IgnoreSpectators|Sets whether to ignore spectators when sorting.|
|BlockAfterTime|If set to a value greater than 0, it will block votes for shuffling teams after this many minutes into a round.|
|ReconnectLogTime|If set to a value greater than 0, it will log players who reconnect within this number of seconds after a shuffle vote passes.|

## Commands
|Command|Chat Command|Arguments|Description|
|-------|------------|---------|-----------|
|sh_voterandom|!random or !voterandom or !randomvote or !shuffle or !voteshuffle or !shufflevote|N/A|Votes to force random teams.|
|sh_enablerandom|!enablerandom or !enableshuffle|\<true/false\>|Forces random teams (or disables them) without a vote.|
|sh_teamstats|N/A|N/A|Displays anonymous team skills, average skill and standard deviation in the console. Only works if Hive skill is the shuffling mode.|
