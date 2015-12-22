## Overview
Comparators are an often hit and somewhat repetitive problem for sorting. Shine includes a simple set of comparator objects that can get rid of the most frequent comparator logic.

The available comparator types are:
- `Field` - Compares by a field on the table's values, with an optional default value.
- `Method` - Compares by calling a method on the table's values, and optionally passing an argument and transforming the result.
- `Composition` - Composes any number of comparators so that the sorting is performed from least to most important comparison result.

To get a comparator:
```lua
local Comparator = Shine.Comparator( Type, ... )
```