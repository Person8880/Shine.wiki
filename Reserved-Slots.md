## Overview
The reserved slots plugin allows you to reserve a set amount of player slots for certain players.

In order to get players to be allowed in a reserved slot, you should give them access to *sh_reservedslot*.

If a player without reserved slot access attempts to connect to a reserved slot, they are immediately denied connection, with a "Server is full" message. They do not load the map.

## Config
The default config will look something like this:

```
{
    "Slots": 2,
    "TakeSlotInstantly": true
}
```

The file should be called "ReservedSlots.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

|Option|Description|
|------|-----------|
|Slots|Determines how many slots to hold as reserved.|
|TakeSlotInstantly|Determines whether a player with reserved slot access instantly uses up a reserved slot when they join, even if the server is not full.|
