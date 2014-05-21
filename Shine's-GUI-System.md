## Overview
Shine uses its own GUI system that is somewhat separate from the rest of the game. This was done for two reasons:

1. The game's code was often changing, and so I did not want to rely on things that may change at any moment.
2. I did not like the way the game's GUI was written. It has many annoyances and is hard to work with.

Note: a lot of SGUI has not been stress tested. There may be bugs or some strange behaviour. Please report if you have any issues.

## Basic principles
All objects available are stored under `lua/shine/lib/gui/objects` and are loaded at client startup automatically.

Each object file defines a meta-table for the object. Instances of the object are simply tables with their object's meta-table assigned.

For actual rendering, SGUI still uses the game's GUIObjects.

## Creating an SGUI control
To create an instance of an SGUI control, use `Shine.GUI:Create()`.

    Shine.GUI:Create( string Class[, Parent ])

The class should be one of the registered object classes, for instance "Button". The parent is optional, set this if you want the object to move with the given parent object and be positioned relative to it.

## Setting properties
For setting properties, you have two choices. Either run the methods individually one after the other, or you can use `Object:SetupFromTable` and pass in a table of properties.

```lua
local SGUI = Shine.GUI

local Button = SGUI:Create( "Button" )
Button:SetAnchor( "CentreMiddle" )
Button:SetSize( Vector( 128, 32, 0 ) )
Button:SetPos( Vector( -64, -16, 0 ) )
Button:SetText( "Button1" )

local SecondButton = SGUI:Create( "Button" )
SecondButton:SetupFromTable{
    Anchor = "CentreMiddle",
    Size = Vector( 128, 32, 0 ),
    Pos = Vector( -64, -16, 0 ),
    Text = "Button2"
}
```

Both buttons above will be identically sized and placed.

## Removing an SGUI control
If the control has a parent:

```lua
Control:SetParent()
Control:Destroy()
```

The use of set parent is necessary when destroying a parented object so that it does not skip destroying its GUI objects. Removing an object with children removes all their GUI objects for them (part of NS2's GUI object system), so the differentiation between removing one element and removing all of them is needed.

For a control with no parent:

```lua
Control:Destroy()
```

Note that if this control has children, they are all destroyed along with it.

## Limitations
There is a single, very important and very disappointing limitation with GUI in NS2. You cannot place a culled object inside another culled object. For instance, you cannot place a text entry control inside a panel with a scrollbar that is culling objects outside its size.

As far as I know, there's no way around this. You must make sure you never parent an object that is using stencils to another object that is also using stencils.

The controls that use stencils are:

* Panels when Panel:SetScrollable() is set.
* CategoryPanels use stencils.
* TabPanels use stencils for the tab list.
* Lists use stencils.
* TextEntries use stencils.
