## Overview
One of my design goals with Shine was to make it easy to extend. To this end, I'll document how to make a plugin with Shine.

## Shared and client side plugins
New to revision 85, Shine now supports the loading of plugin files on the client as well as the server. For current server side plugins, no change is necessary. However, plugins that need a client side part need to be created differently.

Server side only:

- extensions/pluginname.lua

Shared/client side:

- extensions/pluginname/client.lua - This is only loaded on the client.

- extensions/pluginname/shared.lua - This is loaded on both the server and the client.

- extensions/pluginname/server.lua - This is only loaded on the server.

You do not need all three of those files, but at least one of shared.lua and client.lua must be present to load on the client.

### A basic example plugin is available here:
It shows the structure of a shared plugin and basic usage of a datatable.
- [client.lua](https://dl.dropboxusercontent.com/u/93261/sharedplugin/client.lua)
- [shared.lua](https://dl.dropboxusercontent.com/u/93261/sharedplugin/shared.lua)
- [server.lua](https://dl.dropboxusercontent.com/u/93261/sharedplugin/server.lua)

Details on the datatables system can be found here:
https://github.com/Person8880/Shine/wiki/Datatables

## Plugin loading
How a plugin is loaded depends on which state(s) it is using.

### Server side only plugin loading process goes like this:
1. Load plugin's Lua file.
2. Check to make sure the plugin registered itself with Shine:RegisterExtension().
3. If it's defined HasConfig = true, run Plugin:LoadConfig().
4. Run Plugin:Initialise(), if this returns true, the plugin is assumed to have loaded successfully.

### Shared plugins, (i.e plugins with a shared.lua file) will load differently:
1. Load the shared.lua file in the plugin's folder.
2. Check to make sure the plugin registered itself.
3. On the server, load server.lua if it exists, with the global value 'Plugin' set to the table registered in the shared.lua file. On the client, load client.lua if it exists, with the global value 'Plugin' set to the table registered in the shared.lua file.

The load process then stops here, and waits for the server to confirm that the plugin is set to enabled in the server's config. If it is, then the last two steps of the load process are:

4. If either side has defined Plugin.HasConfig = true, then run Plugin:LoadConfig().
5. Run Plugin:Initialise(), if this returns true, the plugin is assumed to have loaded successfully.

### Client only plugins (i.e plugins with only a client.lua file) will again load differently.
1. Load the client.lua file in the plugin's folder.
2. Wait to be told to enable. Either the server or a client side command can be used to enable the plugin.
3. Enabling works as before, running Plugin:LoadConfig() if Plugin.HasConfig = true and returning Plugin:Initialise().

## Important variables
At the top of the plugin's file, you need to make the plugin's table. For shared plugins, you should create the plugin table in the shared.lua file. It will then get passed to the other two files.

Following this, you can define the plugin's version server side for when people use sh_listplugins. This is optional, it will default to "1.0".

Next you need to decide if the plugin is going to have a config file or not. If it will, you need to define Plugin.HasConfig = true. Configs work on both the server and the client side, so you can have config files for each. If you want separate files for each side, then define the config names in the server.lua and client.lua files instead of in shared.lua. More detail on config file setup is below.

```lua
local Plugin = {}
Plugin.Version = "1.0"
```

## Required functions
Once you have the variables above set, you need to define a few mandatory functions. 

### Plugin:Initialise() 
In this you should set up the plugin and clear out any values you may have. Once you have set up, set your plugin to enabled and return true. If you have a condition to meet in order for the plugin to be enabled, then you can return false, ErrorString if the condition isn't met. Shine will then print this error in the load process.

Initialise is called after loading the plugin's config, so you can freely access the config from it. Both server and client side plugins need to have this function, and it behaves in the same way on both sides.

```lua
function Plugin:Initialise()
    --Example of how to assert a condition when loading a plugin.
    if not Shine.Config.EnableLogging then return false, "logging must be enabled." end 

    self.Count = 0
    self.Enabled = true

    return true
end
```

### Plugin:LoadConfig()
This function, as well as Plugin:SaveConfig() and Plugin:GenerateDefaultConfig() are now included in every plugin by default. You merely need to set a few values in the plugin table and the rest is handled for you.

```lua
Plugin.HasConfig = true --Does this plugin have a config file?
Plugin.ConfigName = "Example.json" --What's the name of the file?
Plugin.DefaultConfig = { --What's the default config setup?
    DoYouLikeCake = true
}
Plugin.CheckConfig = true --Should we check for missing/unused entries when loading?
```

You can also load configs from the web or some other method, you will need to create your own Plugin:LoadConfig() function which will override the default. This function is called before Initialise and should not depend on anything other than the file it is loading from.

### Plugin:Cleanup()
This function is called when the plugin is unloaded. This should be where you remove any registered console commands and cleanup any running tasks from your plugin. There's no need to worry about hooks unless you used Shine.Hook.Add(), Shine won't run hooks from disabled plugins. Again, this is required on both the client and server parts of a plugin if it has them.

```lua
function Plugin:Cleanup()
    for _, Command in pairs( self.Commands ) do
        Shine:RemoveCommand( Command.ConCmd, Command.ChatCmd )
    end

    self.Enabled = false
end
```

### Shine:RegisterExtension()
Finally, at the very bottom of the file after defining everything, you need to register the extension. If you are making a shared plugin with a shared.lua file, you must register the plugin in the shared.lua file. It will then pass the table you've registered here to the client.lua and server.lua files as the global 'Plugin' value.

```lua
Shine:RegisterExtension( "example", Plugin )
```

With these functions defined, the rest is up to you.

## Hooking with plugins
Although you can use Shine.Hook.Add() to hook, there's a much nicer way to hook with plugins. Simply take the Shine hook name you want to hook into, and make a method with the same name on the plugin's table.

```lua
function Plugin:Think( DeltaTime )
    self.Count = self.Count + 1
end
```

This will automatically be hooked to Shine's 'Think' hook, which is NS2's 'UpdateServer' hook on the server, and the 'UpdateClient' hook on the client. When the plugin is defined as enabled, this hook is ran. When the plugin is defined as disabled, it is not. There's no need to remove or add hooks in Initialise or Cleanup, it's all handled for you.

Plugin hooks take priority over hooks registered with Shine.Hook.Add(), apart from certain key hooks.

## Adding console/chat commands
Console and chat commands are a breeze to add. The way I like to do it is create them in a Plugin:CreateCommands() function, but feel free to make them where you want.

```lua
function Plugin:CreateCommands()
    local function PrintCount( Client )
        Shine:AdminPrint( Client, tostring( self.Count ) )
    end
    local Command = self:BindCommand( "sh_printcount", "printcount", PrintCount )
    Command:Help( "Prints the current count." ) 
end
```

Commands created using `Plugin:BindCommand()` will be removed for you on plugin shutdown, unless you've defined `Plugin:Cleanup()`. To have them auto removed with your `Plugin:Cleanup()`, you can do something like this:

```lua
function Plugin:Cleanup()
    self.BaseClass.Cleanup( self )

    --Your extra stuff here.
end
```

I cover the console/chat command system in [greater detail here.](https://github.com/Person8880/Shine/wiki/Console-command-system)
