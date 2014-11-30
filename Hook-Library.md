## Overview
The hook library provides a more advanced hooking mechanism for NS2's event hooks and for other parts of the game. Note that plugins can hook by adding the hook name as a method in their table, they do not need to use Shine.Hook directly.

## Available hooks:
You can add more events using the `SetupClassHook` and `SetupGlobalHook` functions.

### Server hooks
```lua
CanPlayerHearPlayer( Gamerules, Listener, Speaker ) --Return true to allow, false to deny.

CastVoteByPlayer( Gamerules, VoteID, Player ) --Return a value to stop the vote.

CheckGameStart( Gamerules ) --Use this and UpdatePregame to alter game starting rules.

ClientConnect( Client ) --Called the moment a client spawns into the game.

ClientConfirmConnect( Client ) --Called when the client first presses a button after joining.

ClientDisconnect( Client )

CommLoginPlayer( Building, Player )

CommLogout( Building )

EndGame( Gamerules, WinningTeam )

JoinTeam( Gamerules, Player, NewTeam, Force ) --Return a team number to alter the new team, return false to halt.

MapChange() --Called the moment before the map is changed.

MapLoadEntity( MapName, GroupName, Values )

MapPostLoad() --Called after the server has finished loading the map.

MapPreLoad() --Called just before the server is going to load the map.

NS2EventHook( Name, Func ) --Called when an event is being hooked with the built in system. Return true and a replacement function to override.

OnBuildingRecycled( Building, ID )

OnCommanderNotify( Commander, LocationID, TechID )

OnCommanderTechTreeAction( Commander, TechNode, Position, Normal, IsCommanderPicked, Orientation, Entity, Trace )

OnConstructInit( Building )

OnCycleMap() --Return a value to stop the map cycling, called when the map cycle system tries to change map.

OnEntityKilled( Gamerules, TargetEntity, Attacker, Inflictor, Point, Direction )

OnRecycle( Building, ID )

PlayerNameChange( Player, NewName, OldName )

PlayerSay( Client, MessageTable ) --Return a string to change the message contents.

PostJoinTeam( Gamerules, Player, OldTeam, NewTeam, Force, ShineForce ) --Called after a successful team join.

SetGameState( Gamerules, NewState, OldState )

ShouldCycleMap() --Return false to stop the map cycling, called when the map cycle system wants to know if it can cycle the map.

Think( DeltaTime ) --Called every server tick.

OnFirstThink() --Called on the first think after loading.

UpdatePregame( Gamerules, TimePassed ) --Return a value to override the default function.
```
### Client hooks:

```lua
ClientDisconnected( Reason ) --Called when the local client disconnects from the server.

OnMapLoad() --Called once the map's loaded.

OnResolutionChanged( OldX, OldY, NewX, NewY ) --Called on screen resolution change.

PlayerKeyPress( Key, Down, Amount ) --Called when a player presses a key. Return true to halt the input from going any further.

PlayerType( Char ) --Called for typing into text elements, return true to halt the input from going any further.

StartChat( TeamOnly ) --Called when the player is starting to text chat.

Think( DeltaTime ) --Called every frame rendered.
```

## Shine.Hook.Add

    Shine.Hook.Add( string HookName, string UniqueID, function HookFunction [, int Priority ] )

Registers a function under the given unique ID to the given hook. This function will be run when this hook is called and passed any arguments that were passed to Call. Priority is an optional value between -20 and 20, the default value is 0. The hook with the lowest priority value is run first.

### Example:

```lua
Shine.Hook.Add( "ClientConnect", "PrintConnection", function( Client )
    Print( "Client with NS2ID %s connected.", Client:GetUserId() )
end )
```

## Shine.Hook.Remove

    Shine.Hook.Remove( string HookName, string UniqueID )

Removes the hook with the given unique ID that is registered to the given hook.

### Example:

```lua
Shine.Hook.Remove( "ClientConnect", "PrintConnection" )
```

## Shine.Hook.Call

    Shine.Hook.Call( string HookName, ... )

Calls the given hook name, running any registered functions and passing them all arguments contained in the vararg (...). Can be used to hook into more NS2 functions if needed.

### Example:

```lua
Shine.Hook.Call( "CustomHook", Shared.GetTime() )
```

## Shine.Hook.SetupClassHook

    Shine.Hook.SetupClassHook( string Class, string Method, string HookName, string or function Mode )

Hooks into the given class method, calling the Shine hook with the name `HookName`. The last argument decides the exact behaviour of the hook. There are a few preset hooking methods, or you can specify the function to replace the class method with directly.

### Preset hooking modes:

- Replace: Replaces the function with a Shine hook call.
- PassivePre: Calls the given Shine hook, then runs the original function and returns its value(s).
- PassivePost: Runs and stores the return values of the original function, then calls the Shine hook, then returns the original return values.
- ActivePre: Calls the given Shine hook and returns its values if it returned any. Otherwise it returns the original function's values. 
- ActivePost: Runs and stores the return values of the original function, then calls the Shine hook. If the Shine hook returned values, they are returned. Otherwise, the original values are returned.
- Halt: Calls the given Shine hook. If it returns a non-nil value, the method is stopped and returns nothing. Otherwise the original method is returned.

### Examples:

Hooking using a preset mode:

```lua
Shine.Hook.SetupClassHook( "Player", "AddKill", "OnPlayerAddKill", "PassivePost" )
```

Hooking using a custom function:

```lua
Shine.Hook.SetupClassHook( "Player", "AddKill", "OnPlayerAddKill", function( OldFunc, self )
    OldFunc( self )
    
    Shine.Hook.Call( "OnPlayerAddKill", self )
end )
```

Note that here `OldFunc` represents the original function and should be used to call it in your custom function.

## Shine.Hook.SetupGlobalHook

    Shine.Hook.SetupGlobalHook( string FunctionName, string HookName, string or function Mode )

Hooks into a global function in a similar way to the class hooker. The function name argument can be either something like `"func"` or `"table.function"`.

The `Mode` argument has the same presets as for classes.

### Examples:

Hooking using a preset mode:

```lua
Shine.Hook.SetupGlobalHook( "print", "OnLuaPrint", "ActivePre" )
```

Hooking using a custom function:

```lua
Shine.Hook.SetupGlobalHook( "print", "OnLuaPrint", function( OldFunc, ... )
    local Ret = Shine.Hook.Call( "OnLuaPrint", ... )

    if Ret ~= nil then return end

    return OldFunc( ... )
end )
```

## Shine.Hook.ReplaceLocalFunction

    Shine.Hook.ReplaceLocalFunction( function ContainerFunction, string FunctionName, function ReplacementFunction[, table DifferingValues, boolean Recurisive ] )

Takes the local function named `FunctionName` that `ContainerFunction` has, and replaces it with `ReplacementFunction`.

In doing so, `ReplacementFunction` receives all upvalues that the original function has. If you pass in `DifferingValues`, then the upvalues with names in this table will be replaced in your replacement function with the values given.

This function returns the replaced local function.

### Example

```lua
local GetCriticalHivePosition
local AssignPlayerToEgg
local OldUpdateAlienSpectators

local function UpdateAlienSpectators( self )
    --Do your cool replacement stuff here.
end

OldUpdateAlienSpectators = Shine.Hook.ReplaceLocalFunction( AlienTeam.Update, "UpdateAlienSpectators", UpdateAlienSpecators )
```
