# Lua Scripting

The R-Type game uses Lua for scripting gameplay mechanics, UI, and more. This document provides an overview of the Lua scripting system.

## Overview
Lua scripts are used for:
- Configuring gameplay mechanics.
- Creating and managing UI elements.
- Writing custom game logic.

## Getting Started
Lua scripts are located in the `assets/scripts` directory. To load a script, use the `dofile` function:
```lua
dofile("assets/scripts/my_script.lua")
```

## API Reference

### GameAPI
- `GameAPI.GetPlayerConfig()`: Returns the player's configuration.
- `GameAPI.SetDifficulty(level)`: Sets the game difficulty.
- `GameAPI.SpawnEnemy(type, x, y)`: Spawns an enemy at the specified position.
- `GameAPI.ToggleConsole()`: Toggles the dev console.
- `GameAPI.ToggleProfiler()`: Toggles the Lua profiler.

### DevConsole
- `DevConsole.RegisterCommand(name, description, func)`: Registers a new console command.
- `DevConsole.AddLog(message, level)`: Logs a message to the console.

### LuaProfiler
- `LuaProfiler.Toggle()`: Toggles the profiler overlay.
- `LuaProfiler.Profile(name, func)`: Profiles a Lua function.

Refer to the [Development Tools](development-tools.md) page for more details.
