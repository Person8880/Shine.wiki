## Overview
The string library included with Shine extends the `string` table with extra useful functions.

## string.Explode

    string.Explode( string String, string Separator )

Separates the given string, using the given separator. For example:

```lua
local Words = string.Explode( "This is a sentence.", " " )

PrintTable( Words )

--[[
Output:
> 1 = This
> 2 = is
> 3 = a
> 4 = sentence.
]]
```

## string.TimeToString

    string.TimeToString( number Time )

Returns a nicely formatted string of the given time. For example:

```lua
Print( string.TimeToString( 130 ) )

--[[
Output:
> 2 minutes and 10 seconds
]]
```
