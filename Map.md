## Overview
The map object is a way to store key-value pairs which need to be iterated through often.

Unlike a standard table, this construct iterates using a simple incrementing number that goes through its set of keys. This avoids pairs, which would stop LuaJIT from JIT compiling the code.

Also unlike a standard table, iterating is always in the order that key-value pairs were added.

To get a new map, use:

```lua
local Map = Shine.Map()
```

## Methods

### Map:Add()
Adds a key-value mapping.

```lua
FoodOpinionMap:Add( "Cake", "Delicious" )
```

### Map:Remove()
Removes a key-value mapping.

```lua
local RemovedKey, RemovedValue = FoodOpinionMap:Remove( "Cake" )
```

### Map:Get()
Retrieves a value for the given key, if one exists in the map.

```lua
local Opinion = FoodOpinionMap:Get( "Cake" )
```

### Map:GetCount()
Returns the number of key-value mappings stored.

```lua
local NumFoodOpinions = FoodOpinionMap:GetCount()
```

### Map:IsEmpty()
A shortcut for `Map:GetCount() == 0`.

```lua
local LacksTaste = FoodOpinionMap:IsEmpty()
```

### Map:Iterate()
Use it in a generic for statement to iterate the map easily.

```lua
for Food, Opinion in FoodOpinionMap:Iterate() do
    print( Food, Opinion )
end
```
