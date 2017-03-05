## Overview
The vote random plugin offers a vote to force shuffle the teams either for a set duration or for the next round.

**There are five team balancing modes available.**

1. Pure random.

2. Hive recorded score per minute played. Anyone with no past score on record or with a past score of 0 is randomised.

3. **NOTE: NS2Stats is no more, so this mode no longer functions.** NS2Stats Elo ranking based. This obviously requires NS2Stats to be installed. It will use the Elo ranking saved for each player from NS2Stats to place players with a stored Elo ranking evenly between the teams, then use the fallback method to sort the remaining players that do not have a ranking stored.

4. Past KDR based. Same as the score based, except it uses each player's Hive recorded kill to death ratio to balance the teams. Anyone with a past KDR of 0 is randomised. Assists count for 10 percent of a kill.

5. Using the game's built in skill ranking. This ranking is tracked in some servers and is a fairly reliable data source for balancing. However, the game sometimes has issues getting the ranking data and may leave everyone with a 0 skill rank. This is a problem with the game, not Shine. **This mode is not available in NS2: Combat.**

If you wish to make a player immune to being forced onto a team, give them access to **sh_randomimmune**. Note that when the `afkkick` plugin is also enabled, all shuffling modes will move players that have been AFK for over a minute into the ready room before shuffling the remaining players.

Note that KDR and SPM are normalised into the 0 - 2000 range, so that the standard deviation and average tolerance config options have similar usage with all balance modes.

## Config
The default config file should look like this:

```json
{
    "RandomOnNextRound": true,
    "Duration": 15,
    "MinPlayers": 10,
    "PercentNeeded": 0.75,
    "NotifyOnVote": true,
    "InstantForce": true,
    "BlockTeams": true,
    "ApplyToBots": false,
    "BalanceMode": 1,
    "FallbackMode": 4,
    "StandardDeviationTolerance": 40,
    "AverageValueTolerance": 0,
    "VoteTimeout": 60,
    "AlwaysEnabled": false,
    "IgnoreCommanders": false,
    "IgnoreSpectators": false,
    "BlockAfterTime": 0,
    "ReconnectLogTime": 0,
    "HighlightTeamSwaps": false,
    "DisplayStandardDeviations": false,
    "UseLocalFileStats": false,
    "StatsRecording": {
        "MinMinutesOnTeam":5,
        "RookieStat":"Score",
        "RookieBoundary":7500
    },
    "VoteSettings": {
      "AFKTimeInSeconds": 60,
      "ConsiderAFKPlayersInVotes": true
    }
}
```

The file should be called “VoteRandom.json” and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

|Option|Description|
|------|-----------|
|RandomOnNextRound|If true, then a vote to shuffle teams will mean that players will be shuffled next round.|
|Duration|If `RandomOnNextRound` is false, then a vote to shuffle teams will force new players joining onto random (or Hive skill based) teams for this many minutes after a successful vote. If `BlockTeams` is true, then it will also block team changes for this many minutes after a vote.|
|MinPlayers|Minimum number of players needed on the server for the vote to be enabled.|
|PercentNeeded|Percentage of players needing to vote for it to pass.|
|NotifyOnVote|Sets whether all players should be notified through the chat when a player votes to shuffle the teams.|
|InstantForce|For time based forcing, this will instantly shuffle the teams when a vote to shuffle teams passes.|
|BlockTeams|Sets whether to block team changing when shuffled teams are enabled (either for an entire round, or for the duration set).|
|ApplyToBots|Sets whether to consider bots when shuffling teams. When disabled, all bots will be removed from the server on a successful shuffle.|
|BalanceMode|Sets the method the plugin should use to balance the teams. See the explanation above for each mode.|
|FallbackMode|If you are using Hive skill rank sorting, this method will be used to sort those with a 0 skill rank.|
|StandardDeviationTolerance|This value controls how much of an increase in the difference between the standard deviation of the teams is allowed when the difference in averages can be lowered but the difference between standard deviations cannot.|
|AverageValueTolerance|This value controls how much of a difference between the two team's average skill value is considered good enough to stop switching players. Set to a value greater than 0 to enable. **This is not a guarantee that teams will be this amount of skill apart.**|
|VoteTimeout|After this many seconds with no votes, the vote count is reset to 0 if it never passed.|
|AlwaysEnabled|Forces teams to be shuffled at the start of each round and disables the vote.|
|IgnoreCommanders|Sets whether to ignore commanders when sorting.|
|IgnoreSpectators|Sets whether to ignore spectators when sorting.|
|BlockAfterTime|If set to a value greater than 0, it will block votes for shuffling teams after this many minutes into a round.|
|ReconnectLogTime|If set to a value greater than 0, it will log players who reconnect within this number of seconds after a shuffle vote passes.|
|HighlightTeamSwaps|If set to true, players that switch teams will have a pulsing background on the scoreboard for 10 seconds after the team change.|
|DisplayStandardDeviations|If set to true and the sorting mode is Hive skill (5), then the standard deviation of Hive skill values for Marines and Aliens will be displayed on the scoreboard.|
|VoteSettings|Allows for controlling whether AFK players are considered in votes. Set `ConsiderAFKPlayersInVotes` to `false` to prevent AFK players from counting towards the total votes. `AFKTimeInSeconds` controls how long a player should be AFK before they are no longer counted.|

## Local File Stats
If you are running a server that is not valid for Hive stats submitting, you can enable a local stats storage which will record kills, deaths, score and playtime of players on your server. This allows the KDR and score per minute modes to function without using the Hive stats system at all.

To populate the values, it will start from the values in the Hive system, if available. Otherwise all values start at 0.

Option | Description
------ | -----------
UseLocalFileStats | Enables or disables the use of local file-based stats.
StatsRecording -> MinMinutesOnTeam | Sets the minimum time a player must be on a team to have a win or loss recorded at the end of the round.
StatsRecording -> RookieStat | Sets which stat should be used to determine a player's rookie status. Available stats are: `Score`, `Kills`, `Deaths`, `Assists`, `PlayTime`, `Wins` and `Losses`.
StatsRecording -> RookieBoundary | Sets the value at which players are no longer considered a rookie. For example, with the default config, a player with greater or equal to 7500 total recorded score will no longer be considered a rookie.

## Commands
|Command|Chat Command|Arguments|Description|
|-------|------------|---------|-----------|
|sh_voterandom|!random or !voterandom or !randomvote or !shuffle or !voteshuffle or !shufflevote|N/A|Votes to shuffle teams.|
|sh_enablerandom|!enablerandom or !enableshuffle|\<true/false\>|Immediately shuffles (or disables team enforcing) without a vote.|
|sh_teamstats|N/A|N/A|Displays anonymous team skills, average skill and standard deviation in the console. Only works if Hive skill is the shuffling mode.|
