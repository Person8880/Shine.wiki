## Overview
The adverts plugin displays short messages in a defined interval.

An advert will look something like this:

![Advert](https://www.dropbox.com/s/edz96wrjln5frsa/shineadvert.png?dl=1)

## Config
The default config looks something like this:

```json
{
    "Adverts": [ 
        { 
          "Message": "Welcome to Natural Selection 2.",
          "Template": "ChatNotification"
        },
        {
          "Message": "This server is running the Shine administration mod.",
          "Template": "ChatNotification"
        }
    ],
    "Interval": 60,
    "RandomiseOrder": false,
    "Templates": {
        "ChatNotification": {
            "Colour": [ 255, 255, 255 ],
            "Prefix": "[Info]",
            "PrefixColour": [ 0, 200, 255 ],
            "Type": "chat"
        }
    },
    "TriggeredAdverts": []
}
```

The file should be called "Adverts.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

Option | Description
------ | -----------
Adverts | A list of messages. If `RandomiseOrder` is false, they are displayed in the order they are defined. Otherwise, each cycle through the messages will have a randomised order.
Interval | Determines how much time (in seconds) between messages.
RandomiseOrder | Sets whether messages should be displayed in a random order, or in sequence.
Templates | Defines named template adverts, whose values will be used on every advert with a matching `Template` value. Note that adverts may individually override template values.
TriggeredAdverts | Defines a list of adverts that are triggered by certain events. These must include a `Trigger` value, which may be one of: <ul><li>`COUNTDOWN`</li><li>`START_OF_ROUND`</li><li>`END_OF_ROUND`</li><li>`MARINE_VICTORY`</li><li>`ALIEN_VICTORY`</li><li>`DRAW`</li></ul>

## Advert Options
Adverts should be a table with the keys listed below. Templates can be used to define the colours/prefix etc. for many adverts in one place.
A template can provide any of the available options for an advert, but adverts may also override any of these values individually if desired.

For example:
```json
{
    "Message": "Welcome to our awesome server!",
    "Colour": [ 255, 255, 255 ],
    "Type": "csay",
    "Position": "top",
    "GameState": [ "NotStarted", "WarmUp" ]
}
```
This would be an advert that is displayed at the top of the screen, rather than in the chat. Its colour is white, and it can only display when a round has not yet begun.

### Available Options
Option | Description | Example
------ | ----------- | -------
Message | The message to display. | `"Message": "This is an advert"`
Colour | The (RGB) colour to give the message. | `"Colour": [ 255, 255, 255 ]`
Prefix | An optional prefix to display. | `"Prefix": "[Info]"`
PrefixColour | The colour to give the prefix. | `"PrefixColour": [ 0, 200, 255 ]`
Type | `chat` or `csay`. Only `chat` messages can use a prefix. | `"Type": "chat"`
Position | If `Type` is `csay`, then one of `bottom` or `top` to control where on the screen the message displays. | `"Position": "top"`
Maps | A whitelist of maps that the advert can be displayed on. | `"Maps": { "ns2_docking": true }`
ExcludedMaps | A blacklist of maps that the message should not be displayed on. | `"ExcludedMaps": { "ns2_docking": true }`
GameState | The gamestate(s) to allow the message to display under. Only applies to cycle adverts.<br>May be either a single state or a list of states, whose values may be: <ul><li>`NotStarted`</li><li>`WarmUp`</li><li>`PreGame`</li><li>`Countdown`</li><li>`Started`</li><li>`Team1Won`</li><li>`Team2Won`</li><li>`Draw`</li></ul> | `"GameState": [ "WarmUp", "NotStarted" ]`
Trigger | The trigger to display the advert for. Only applies to adverts in the `TriggeredAdverts` list. | `"Trigger": "START_OF_ROUND"`