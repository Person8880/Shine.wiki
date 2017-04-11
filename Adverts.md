## Overview
The adverts plugin displays short messages in a defined interval.

An advert will look something like this:

![Advert](https://www.dropbox.com/s/edz96wrjln5frsa/shineadvert.png?dl=1)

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
     ],
     "RandomiseOrder": false
}
```

The file should be called "Adverts.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

Option | Description
------ | -----------
Adverts | A list of messages. If `RandomiseOrder` is false, they are displayed in the order they are defined. Otherwise, each cycle through the messages will have a randomised order.
Interval | Determines how much time (in seconds) between messages.
RandomiseOrder | Sets whether messages should be displayed in a random order, or in sequence.

## Advert Options
Each advert should be a table as in the default config. There are two values that `Type` can take, `chat` and `csay`. If you are using `csay`, then you can add an extra key, `Position`, with the value `top` or `bottom` to position the text. For example:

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
