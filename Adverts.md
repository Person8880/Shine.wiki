## Overview
The adverts plugin displays short messages in a defined interval.

An advert will look something like this:

![Advert](https://dl.dropbox.com/u/93261/shineadvert.png)

## Config
The default config looks something like this:

```json
{
    "Interval": 60,
    "Adverts": [ 
        { 
          "Message": "Welcome to Natural Selection 2.", 
          "R": 255,
          "G": 255,
          "B": 255,
          "Type": "chat"
        },
        {
          "Message": "This server is running the Shine administration mod.",
          "R": 255,
          "G": 255,
          "B": 255,
          "Type": "chat"
        }
     ]
}
```

The file should be called "Adverts.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

- "Interval" determines how much time (in seconds) between messages.
- "Adverts" is a list of messages. These will be displayed one at a time, in order.

**The format for adverts has been updated, but you can still use the old format if you wish. You only need to change it if you want to change the colours or type of the messages.**

Each advert should be a table as in the default config. There are two values that "Type" can take, "chat" and "csay". If you are using "csay", then you can add an extra key, "Position", with the value "top" or "bottom" to position the text. For example:

```json
{
    "Message": "Welcome to our awesome server!",
    "R": 255,
    "G": 255,
    "B": 255,
    "Type": "csay",
    "Position": "top"
}
```

would be an advert that is displayed at the top of the screen, rather than in the chat. Its colour is white.
