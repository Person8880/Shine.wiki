Shine is a modular administration mod for Natural Selection 2 and NS2: Combat.

The Steam Workshop mod ID for Shine is: **706d242** for Natural Selection 2, and **13f20431** for NS2: Combat.

Please report all bugs either on the Workshop page or [preferably here.](https://github.com/Person8880/Shine/issues)

## Overview
Commands in Shine are prefixed by **sh_**. This sets them apart from other mods and the builtin commands of NS2.

Shine's user system works on an immunity system. Players are given an immunity number, guests have immunity 0 and can be targeted by anyone with a named rank. Ranks can target only those with immunity lower (or equal if you set it) to their own.

You may configure as many ranks as you like, and can either give them a list of commands they can use, or a list of commands they can't use.

For information on configuring Shine and its plugins, see the links below.

## Latest changes
The latest changes to the mod will be listed here or on the workshop's change notes page.
* [Changelog](https://github.com/Person8880/Shine/wiki/Changelog)

## Setting up
To load the mod, add `-mods "706d242"` for Natural Selection 2, or `-mods "13f20431"` for NS2: Combat to your server's launch options. If you have other mods already there, then simply add the ID on the end, e.g. `-mods "aa8da06 706d242"`.

Also ensure in your MapCycle.json file, there is a "mods" entry, and that the ID is also there, i.e

For Natural Selection 2:
```json
"mods": [ "706d242" ]
```
For NS2: Combat:
```json
"mods": [ "13f20431" ]
```

Shine has two base configuration files, BaseConfig.json and UserConfig.json. They are explained in the pages below. Plugins have their own configuration files stored separately.
* [The base config](https://github.com/Person8880/Shine/wiki/The-Base-Config)
* [Configuring users](https://github.com/Person8880/Shine/wiki/Configuring-Users)
* [Plugin configs](https://github.com/Person8880/Shine/wiki/Plugin-configs)
* [Gamemode configs](https://github.com/Person8880/Shine/wiki/Gamemode-configs)
* [Command syntax](https://github.com/Person8880/Shine/wiki/Command-syntax)

## Plugin information
These are all the plugins that are shipped with Shine.
* [Adverts](https://github.com/Person8880/Shine/wiki/Adverts)
* [AFK Kick](https://github.com/Person8880/Shine/wiki/AFK-Kick)
* [Badges](https://github.com/Person8880/Shine/wiki/Badges)
* [Bans](https://github.com/Person8880/Shine/wiki/Bans)
* [Base Commands](https://github.com/Person8880/Shine/wiki/Base-Commands)
* [Commander Bans (NS2 only)](https://github.com/Person8880/Shine/wiki/Commander-Bans)
* [Fun Commands](https://github.com/Person8880/Shine/wiki/Fun-Commands)
* [Improved Chat (beta)](https://github.com/Person8880/Shine/wiki/Improved-Chat)
* [Logging](https://github.com/Person8880/Shine/wiki/Logging)
* [Map Vote](https://github.com/Person8880/Shine/wiki/Map-Vote)
* [Message of the Day](https://github.com/Person8880/Shine/wiki/Message-of-the-Day)
* [Name Filter](https://github.com/Person8880/Shine/wiki/Name-Filter)
* [Ping Tracker](https://github.com/Person8880/Shine/wiki/Ping-Tracker)
* [Pregame (NS2 only)](https://github.com/Person8880/Shine/wiki/Pregame)
* [Ready Room](https://github.com/Person8880/Shine/wiki/Ready-Room)
* [Reserved Slots](https://github.com/Person8880/Shine/wiki/Reserved-Slots)
* [Round Limiter](https://github.com/Person8880/Shine/wiki/Round-Limiter)
* [Server Switch](https://github.com/Person8880/Shine/wiki/Server-switch)
* [Tournament Mode (NS2 only)](https://github.com/Person8880/Shine/wiki/Tournament-Mode)
* [Unstuck](https://github.com/Person8880/Shine/wiki/Unstuck)
* [User Management](https://github.com/Person8880/Shine/wiki/User-Management)
* [Vote All Talk](https://github.com/Person8880/Shine/wiki/Vote-All-Talk)
* [Vote Draw](https://github.com/Person8880/Shine/wiki/Vote-Draw)
* [Vote Shuffle](https://github.com/Person8880/Shine/wiki/Vote-Random)
* [Vote Surrender](https://github.com/Person8880/Shine/wiki/Vote-Surrender)
* [Welcome Messages](https://github.com/Person8880/Shine/wiki/Welcome-messages)
* [Workshop Updater](https://github.com/Person8880/Shine/wiki/Workshop-Updater)

## Submitting changes
If you wish to contribute to the mod, feel free to send in pull requests. Please try to follow the style guide.
* [Style guide](https://github.com/Person8880/Shine/wiki/Pull-Requests)

To add a new language translation, see this page for information:
* [Adding translations](https://github.com/Person8880/Shine/wiki/Adding-Translations)

## For developers
If you want to create plugins for Shine, see these pages.
* [Creating a plugin](https://github.com/Person8880/Shine/wiki/Developing-a-Shine-plugin)
* [Creating console commands](https://github.com/Person8880/Shine/wiki/Console-command-system)
* [Datatables](https://github.com/Person8880/Shine/wiki/Datatables)
* [Extending the admin menu](https://github.com/Person8880/Shine/wiki/Extending-the-Admin-Menu)
* [Extending the vote menu](https://github.com/Person8880/Shine/wiki/Extending-the-vote-menu)
* [Network messages for plugins](https://github.com/Person8880/Shine/wiki/Plugin-network-messages)
* [Shine's GUI system](https://github.com/Person8880/Shine/wiki/Shine%27s-GUI-System)
* [SGUI layout system](https://github.com/Person8880/Shine/wiki/SGUI-Layout-System)
* [Timers for plugins](https://github.com/Person8880/Shine/wiki/Timers-for-plugins)
* [Translating plugin messages](https://github.com/Person8880/Shine/wiki/Making-a-Plugin-Multi-Language-Friendly)

### Libraries
* [Debug](https://github.com/Person8880/Shine/wiki/Debug-Library)
* [Hook](https://github.com/Person8880/Shine/wiki/Hook-Library)
* [Maths](https://github.com/Person8880/Shine/wiki/Maths-Library)
* [Player](https://github.com/Person8880/Shine/wiki/Player-Library)
* [String](https://github.com/Person8880/Shine/wiki/String-Library)
* [Table](https://github.com/Person8880/Shine/wiki/Table-Library)
* [Timer](https://github.com/Person8880/Shine/wiki/Timer-Library)

### Objects
* [Comparator](https://github.com/Person8880/Shine/wiki/Comparators)
* [Map](https://github.com/Person8880/Shine/wiki/Map)
* [Multimap](https://github.com/Person8880/Shine/wiki/Multimap)
* [Stream](https://github.com/Person8880/Shine/wiki/Stream)