## Overview
The welcome messages plugin displays custom messages when certain players join the server. It can also display custom messages when certain players leave the server.

Welcome messages will look something like this:

![Advert Message](https://www.dropbox.com/s/nn2tz70yg5ewqyi/shinemessage.png?dl=1)

## Config
The default config should look something like this:

```json
{
    "Users": {
      "90000001": {
        "Leave": "Bob is off to fight more important battles.",
        "Welcome": "Bob has joined the party!"
      },
      "123456": {
        "Leave": "Joe says goodbye!",
        "Welcome": "Have no fear, Joe is here!"
      },
    },
    "MessageDelay": 5,
    "ShowGeneric": false,
    "ShowForBots": false
  }
```

The file should be called "WelcomeMessages.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

|Option|Description|
|------|-----------|
|MessageDelay|Sets how many seconds to wait after a client connects before displaying their welcome message.|
|Users|A table that should be indexed by the NS2IDs of the players you want to add messages for. "Welcome" is displayed when they connect, "Leave" is displayed when they disconnect.|
|ShowGeneric|Determines whether to show "Name has joined the game." and "Name has left the game." messages for players with no set join/leave message.|
|ShowForBots|Determines whether to show messages for bots.|
