## Overview
The improved chat plugin allows for rich text messages to be displayed in the chat, and is required by the `adverts` and `welcomemessages` plugins if using rich text advert/join/leave messages.

It also allows attaching tags to chat messages from certain users/groups, which look like this (showing the most extreme case with command + rookie tags also):

![chat_tags](https://user-images.githubusercontent.com/2347788/72681514-468b0500-3abc-11ea-98b0-713e15de2056.png)

In addition, it alters how chat is displayed, making new messages appear in a fixed position with old messages moving upwards and enforcing a limit on the number of messages on screen to avoid them going off screen entirely. The behaviour can be configured in the client configuration menu and the chatbox settings, including:
* Configurable font size (automatic based on resolution, or a fixed size).
* Configurable background opacity (where the background is a black gradient that fades out from left to right).
* Configurable max messages to display before fading.
* Configurable positioning behaviour, either moving old messages upwards (the default), or using the old vanilla behaviour where new messages appear after old ones (with all the downsides of that approach).

When using the new display mode and not using a custom chat position (due to moving the chatbox and setting it to position outer messages), the chat position adapts automatically to the various UI elements:
* When playing as an alien, the chat avoids overlapping any status indicators.
* When playing as a commander, the chat avoids overlapping both the minimap and control group icons.
* When spectating, the chat avoids overlapping the minimap.

## Config
The default config file should look something like this:

```json
{
    "DisplayChatTagsInTeamChat": false,
    "LogLevel": "INFO",
    "__Version": "1.0"
}
```

The file should be called “ImprovedChat.json” and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

|Option|Description|
|------|-----------|
|DisplayChatTagsInTeamChat|Determines whether to display chat tags in team chat, or only global chat.|

## Chat Tags
To configure chat tags for users/groups, add a `ChatTag` table to a user/group in the user configuration file. For example:

```js
{
    "Groups": {
        "Admin": {
            "ChatTag": {
                "Colour": [ 255, 255, 255 ],
                "Image": "ui/badges/wrench.dds",
                "Text": "[Admin]"
            }
        }
    }
}
```

|Option|Description|
|------|-----------|
|Colour|Determines the colour of the chat tag's text.|
|Image|An optional image to display behind the text. This must point to a valid texture, and will be resized to the same size as the text (as a square).|
|Text|The text to display in the chat tag.|
