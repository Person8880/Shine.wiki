## Overview
The bans plugin provides an alternative to the default banning system. Bans are stored in the JSON file associated with the plugin. By default, this file is located in config://shine/plugins/Bans.json.

If you have a bans file from the **default NS2** bans system or from **DAK**, **Shine will automatically convert it** on first run, just place it as **Bans.json** in the plugin config directory.

Web bans files can either be the default **NS2 BannedPlayers.json** format or the **Shine bans plugin config** format (note that bans must be in the "Banned" sub-table for the Shine format, so just copy the bans config file to your website if you use the Shine format).

Note that web bans are read only. Shine has no way of sending bans to your website, mainly because I do not know exactly how people would want it done. If you have a method that's easy for server owners to implement on the website side then I can get Shine to work with it.

## Config
To add a ban for a player that's not in your server, you can either use the ingame command **sh_banid**, or add it to the file manually. A typical ban config file will look like this:

```
{
    "DefaultBanTime": 60,
    "GetBansFromWeb": false,
    "BansURL": "",
    "Banned": {
      "123456": {
        "UnbanTime": 1357055089,
        "Name": "Someone",
        "BannedBy": "Person8880",
        "Duration": 3600,
        "Reason": "Griefing."
      },
      "8765432": {
        "UnbanTime": 0,
        "Name": "Someone else",
        "BannedBy": "Person8880",
        "Duration": 0,
        "Reason": "Trolling."
      },
    }
}
```

If you place bans in the "Banned" table in the same way as "123456" is, you can add bans without touching the game console. Note that the important parts are "UnbanTime" and "Duration". The rest of it is just extra information for you to see what the ban was for and who did it.

If you are loading bans from the web, you can use the default NS2 format to add bans or the format above.

Option | Description
------ | -----------
DefaultBanTime | Time in minutes to ban by default if you do not give a time.
GetBansFromWeb | If set to true, the ban list will be loaded from the URL given in BansURL.
BansURL | URL to get ban data from is GetBansFromWeb is set to true.

## Commands

Command | Chat Command | Arguments | Description
------- | ------------ | --------- | -----------
sh_ban | !ban | \<player\> \<duration\> \<reason\> | Bans the given player for the given duration and reason. Both duration and reason are optional.
sh_unban | !unban | \<steamid\> | Unbans the given Steam ID.
sh_banid | !banid | \<steamid\> \<duration\> \<reason\> | Bans the given Steam ID for the given duration and reason. Player does not have to be in the server (though if they are they will be kicked out).
sh_listbans | N/A | N/A | Lists all stored bans to your console.


