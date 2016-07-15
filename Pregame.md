## Overview
The pregame plugin provides a way to customise the pregame time. It offers three modes:

1. The old mode where you set a fixed pregame length using the `"PreGameTime"` option. Once that time is up, the game starts. This does not require any commanders to start the game.

2. In this mode, the game will wait until one team has a commander. Once they do, either the other team gets a commander and the game starts, or the `"PreGameTime"` duration passes with only one commander and the game starts. Unlike option 3, this mode starts the `"PreGameTime"` timer **after one team has a commander.**

3. In this mode, once either both teams get a commander, or the `"PreGameTime"` duration has expired and one team has a commander, the game starts. Note that unlike option 2, this mode starts the `"PreGameTime"` timer **immediately from the start of the map/end of the last round.**

4. In this mode, the game is only allowed to start when the number of human players on playing teams equals or exceeds `MinPlayers` and there are two commanders.

**This plugin only works in Natural Selection 2. It will not load in NS2: Combat.**


## Config
The default config looks something like this:

```json
{
    "ShowCountdown": true,
    "PreGameTime": 45,
    "CountdownTime": 15,
    "Mode": 2,
    "MinPlayers": 0,
    "AbortIfNoCom": false,
    "AllowAttackPreGame": true,
    "StartDelay": 0
}
```

The file should be called "PreGame.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

|Option|Description|
|------|-----------|
|Mode|Defines the mode of operation. Value equals the mode numbers above.|
|MinPlayers|For mode 4, this determines how many human players must be present before the game is allowed to start.|
|ShowCountdown|Determines whether to display a countdown on player's screens for when the round will start.|
|PreGameTime|See the above descriptions of the modes.|
|CountdownTime|Time to wait when both teams have a commander before starting the game.|
|AbortIfNoCom|If you are using "RequireComs" 1 or 2, then the countdown to start will be aborted if a commander leaves the chair and this is set to true.|
|AllowAttackPreGame|If set to false, then attacking is denied for the entire pregame.|
|StartDelay|If set to a time (in seconds) greater than 0, it will force the game to wait this long after a map change until a game can start.|
