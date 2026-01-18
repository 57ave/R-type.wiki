# Development Tools

The R-Type game includes integrated development tools to aid debugging and performance monitoring.

## Dev Console

### Overview
The dev console is a command-line interface accessible in-game. It allows developers to execute commands, log messages, and manipulate the game state.

### Features
- Toggle visibility with the `~` key.
- Built-in commands:
  - `help`: Show all commands.
  - `clear`: Clear the console log.
  - `lua <code>`: Execute Lua code.
  - `spawn <enemy>`: Spawn an enemy.
  - `kill`: Kill all enemies.
  - `god`: Toggle god mode.

### Extending the Console
You can add custom commands in Lua:
```lua
DevConsole.RegisterCommand("mycommand", "Description", function(args)
    print("Command executed with args:", table.concat(args, ", "))
end)
```

## Lua Profiler

### Overview
The Lua profiler is a real-time performance monitoring overlay. It displays metrics such as FPS, frame time, and memory usage.

### Features
- Toggle visibility with the `F3` key.
- Reset stats with the `F4` key.
- Displays top 5 slowest Lua functions.

### Metrics
- **FPS**: Frames per second.
- **Frame Time**: Time to render a frame.
- **Memory Usage**: Lua memory usage.
- **Entity Count**: Number of active entities.

Refer to the [Lua Scripting](lua-scripting.md) page for more details on integrating these tools.
