The multimap object is similar to the map object, with one key difference:

- A map allows a single value per key, and adding a new value will replace the old one.
- A multimap allows multiple **distinct** values per key. When you get a key, you get back an array structure containing all of the values that have been mapped to the key.

This abstracts away the fairly common need for having lists of values against a key in a table.

To get a new multimap, use:
```lua
local Multimap = Shine.Multimap()
```

You can construct a multimap from an existing multimap, or a table of tables:
```lua
-- Construct from a table.
local MultimapFromTable = Shine.Multimap{
    Cake = {
        "Delicious", "I would like more."
    }
}
-- Construct from another multimap as a (shallow) copy of it.
local MultimapFromMultimap = Shine.Multimap( MultimapFromTable )
```

## Methods
A lot of methods are shared with the `Map` object, with a few small differences in behaviour.

### Multimap:Add()
Adds a new key-value pair, providing the given key does not already have the given value stored against it.

```lua
-- Both calls add a new key-value pair, unlike a map.
Multimap:Add( "Cake", "Delicious" )
Multimap:Add( "Cake", "I would like more." )
```

### Multimap:AsTable()
Returns the multimap as a more standard table structure of keys to table of values.

```lua
PrintTable( Multimap:AsTable() )
--[[
{
    Cake = {
        [ 1 ] = "Delicious",
        [ 2 ] = "I would like more."
    }
}
]]
```

### Multimap:Get()
Returns a table containing all values mapped against the given key. Avoid modifying this table.

```lua
local Values = Multimap:Get( "Cake" )
--> { "Delicious", "I would like more." }
```

### Multimap:GetCount()
Returns the number of key-value pairs in the multimap, not the number of keys.

```lua
local Count = Multimap:GetCount()
--> 2
```

### Multimap:Iterate() and Multimap:IterateBackwards()
When iterating, the values will be the same as calling `Multimap:Get()`, so a table of all values mapped to the key.

```lua
for Key, Values in Multimap:Iterate() do
    -- Key = Cake
    LuaPrint( Key )
    -- Values = { "Delicious", "I would like more." }
    PrintTable( Values )
end
```

### Multimap:RemoveKeyValue()
Removes a key-value pair from the multimap, returning true if the pair existed and was removed, or false otherwise.

```lua
local Removed = Multimap:RemoveKeyValue( "Cake", "I would like more." )
--> true
```
