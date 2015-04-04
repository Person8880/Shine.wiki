## Overview
The logging plugin hooks into many events and logs them into Shine's daily log file.

## Configuration
The default config file should look something like this:

```json
{
    "LogRoundStartEnd": true,
    "LogChat": true,
    "LogConstruction": true,
    "LogRecycling": true,
    "LogEjectVotes": true,
    "LogCommanderLogin": true,
    "LogTeamJoins": true,
    "LogNameChanges": true,
    "LogKills": true,
    "LogConnections": true
}
```

The file should be called "Logging.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

Option | Description
------ | -----------
LogRoundStartEnd | Sets if round starts and ends are logged.
LogChat | Sets if chat messages are logged.
LogConstruction | Sets if structures being built is logged.
LogRecycling | Sets if recycling of buildings is logged.
LogEjectVotes | Sets if eject votes are logged.
LogCommanderLogin | Sets if commanders logging in and out of command structures is logged.
LogTeamJoins | Sets if players joining teams is logged.
LogNameChanges | Sets if name changes are logged.
LogKills | Sets if kills are logged.
LogConnections | Sets if players connecting and disconnecting is logged.

## Log files
The log files are stored in **config://shine/logs** by default and will be made one per day. The name will correspond to the date they represent and will respect your date format given in the Shine base config.

Logs also have a timestamp and provide detailed information about each player.

