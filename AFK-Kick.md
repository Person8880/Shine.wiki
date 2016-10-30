## Overview
This plugin will kick out players that remain AFK for more than the set amount of time.

## Configuration
The default config file should look something like this:

```json
{
    "KickTime": 15,
    "MinPlayers": 10,
    "WarnMinPlayers": 5,
    "Warn": true,
    "WarnTime": 5,
    "NotifyOnWarn": false,
    "MoveToReadyRoomOnWarn": false,
    "MoveToSpectateOnWarn": false,
    "MovementDelaySeconds": 0,
    "Delay": 1,
    "OnlyCheckOnStarted": false,
    "IgnoreSpectators": false,
    "KickOnConnect": false,
    "KickTimeIsAFKThreshold": 0.25,
    "MarkPlayersAFK": true,
    "LenientModeForSpectators": false
}
```

The file should be called "AFKKick.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

There are a few options available to tune the plugin to your liking. 

Option | Description
------ | -----------
KickTime | Controls how long (in minutes) a player has to be AFK before being kicked out.
MinPlayers | Controls how many players should be present in the server before starting to kick AFK players.
WarnMinPlayers | Controls how many players should be present in the server before starting to warn, but not kick, players.
Warn | Controls whether players should be warned about being kicked.
WarnTime | Controls how long (in minutes) a player has to be AFK before being warned.
NotifyOnWarn | Sets whether players should have a sound played and their NS2 taskbar icon flash when warned for being AFK.
MoveToReadyRoomOnWarn | Sets whether players should be moved to the ready room when they are warned.
MoveToSpectateOnWarn | Sets whether players should be moved to spectate when they are warned. If this is enabled, MoveToReadyRoomOnWarn cannot be enabled.
MovementDelaySeconds | Sets the number of seconds after a player is warned before any move actions are applied to them.
Delay | Controls how long (in minutes) after a player joins the plugin should wait before starting to check them.
OnlyCheckOnStarted | Controls whether to check only when a game is in progress, or all the time.
IgnoreSpectators | Sets whether to exclude spectators from AFK checks.
KickOnConnect | When true, players who are AFK past the kick time will not be kicked until the server is full and a new player tries to join.
KickTimeIsAFKThreshold | When a player has been AFK for `KickTime * KickTimeIsAFKThreshold`, they will be marked as AFK on the scoreboard.
MarkPlayersAFK | Sets whether to mark players as AFK on the scoreboard or not.
LenientModeForSpectators | If true, then any activity from a spectator will completely reset their AFK time, rather than just reducing it by a multiple of the active time.

## Immunity
If you wish to provide immunity to certain players, then give them access to the **sh_afk** command. This is not a console command, but if a user has permission to it they are immune to being warned and kicked.

Also, you can instead assign **sh_afk_partial**, which will make a player immune to being kicked, but not immune to being warned.
