## Overview
The vote surrender plugin allows for customising the concede vote with extra options. 

This plugin makes use of the built in concede vote, it does not create a separate vote. Therefore, anyone using the NS2 X menu to concede will have their vote go through this plugin instead.

## Config
The default config file should look something like this:

```json
{
    "VoteDelay": 10,
    "MinPlayers": 6,
    "PercentNeeded": 0.75,
    "VoteTimeout": 120,
    "AllowVoteWithMultipleBases": true,
    "SkipSequence": false,
    "VoteSettings": {
      "AFKTimeInSeconds": 60,
      "ConsiderAFKPlayersInVotes": true
    }
}
```

The file should be called “VoteSurrender.json” and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

|Option|Description|
|------|-----------|
|VoteDelay|Determines how long after a round start (in minutes) players must wait before being able to start a surrender vote.|
|MinPlayers|Determines how many players must be on a team in order for a player to start a surrender vote.|
|PercentNeeded|Determines the percentage of players on a team needing to vote to surrender for it to pass.|
|VoteTimeout|After this many seconds with no votes, the vote count is reset to 0 if it never passed.|
|AllowVoteWithMultipleBases|If false, then a surrender vote can only be cast if the team has only 1 tech point.|
|SkipSequence|Sets whether to skip the concede sequence when a vote passes.|
|VoteSettings|Allows for controlling whether AFK players are considered in votes. Set `ConsiderAFKPlayersInVotes` to `false` to prevent AFK players from counting towards the total votes. `AFKTimeInSeconds` controls how long a player should be AFK before they are no longer counted.|

## Commands
|Command|Chat Command|Arguments|Description|
|-------|------------|---------|-----------|
|sh_votesurrender|!surrender or !votesurrender or !surrendervote|N/A|Votes to surrender the game.|
