## Overview
The hook library provides a more advanced hooking mechanism for NS2's event hooks and for other parts of the game. Note that plugins can hook by adding the hook name as a method in their table, they do not need to use Shine.Hook directly.

## Available hooks:

    --Server hooks:
    CanPlayerHearPlayer( Gamerules, Listener, Speaker ) --Return true to allow, false to deny.

    CastVoteByPlayer( Gamerules, VoteID, Player ) --Return a value to stop the vote.

    CheckGameStart( Gamerules )

    ClientConnect( Client )

    ClientConfirmConnect( Client ) --Called when the client first presses a button after joining.

    ClientDisconnect( Client )

    CommLoginPlayer( Building, Player )

    CommLogout( Building )

    EndGame( Gamerules, WinningTeam )

    JoinTeam( Gamerules, Player, NewTeam, Force ) --Return a team number to alter the new team, return false to halt.

    MapChange()

    OnBuildingRecycled( Building, ID )

    OnConstructInit( Building )

    OnCycleMap() --Return a value to stop the map cycling, called when the map cycle system tries to change map.

    OnEntityKilled( Gamerules, TargetEntity, Attacker, Inflictor, Point, Direction )

    OnRecycle( Building, ID )

    PlayerNameChange( Player, NewName, OldName )

    PlayerSay( Client, MessageTable ) --Return a string to change the message contents.

    SetGameState( Gamerules, NewState, OldState )

    ShouldCycleMap() --Return false to stop the map cycling, called when the map cycle system wants to know if it can cycle the map.

    Think( DeltaTime )

    UpdatePregame( Gamerules, TimePassed ) --Return a value to override the default function.

    --Client hooks:
    Think( DeltaTime ) --UpdateClient NS2 event.

    OnMapLoad() --Called once the map's loaded.

    PlayerKeyPress( Key, Down, Amount ) --Called when a player presses a key. Return true to halt the input from going any further.

    PlayerType( Char ) --Called for typing into text elements, return true to halt the input from going any further.
    
## Shine.Hook.Add

    Shine.Hook.Add( string HookName, string UniqueID, function HookFunction [, int Priority ] )

Registers a function under the given unique ID to the given hook. This function will be run when this hook is called and passed any arguments that were passed to Call. Priority is an optional value between -20 and 20, the default value is 0. The hook with the lowest priority is run first.

### Example:

    Shine.Hook.Add( "ClientConnect", "PrintConnection", function( Client )
        Print( "Client with NS2ID %s connected.", Client:GetUserId() )
    end )

## Shine.Hook.Remove

    Shine.Hook.Remove( string HookName, string UniqueID )

Removes the hook with the given unique ID that is registered to the given hook.

### Example:

    Shine.Hook.Remove( "ClientConnect", "PrintConnection" )

## Shine.Hook.Call

    Shine.Hook.Call( string HookName, ... )

Calls the given hook name, running any registered functions and passing them all arguments contained in the vararg (...). Can be used to hook into more NS2 functions if needed.

### Example:

    Shine.Hook.Call( "CustomHook", Shared.GetTime() )
