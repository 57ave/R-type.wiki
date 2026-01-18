# Troubleshooting

This document provides solutions to common issues encountered while building, running, or developing the R-Type game.

## Build Issues

### Missing Dependencies
Ensure all required libraries are installed:
- **CMake**: Install via your package manager (e.g., `brew install cmake` on macOS).
- **SFML**: Download from [sfml-dev.org](https://www.sfml-dev.org/).
- **Lua**: Install via your package manager or download from [lua.org](https://www.lua.org/).

### Build Errors
- **Error**: `Cannot find SFML`.
  - Solution: Ensure SFML is installed and the `SFML_DIR` environment variable is set.
- **Error**: `Cannot find Lua`.
  - Solution: Ensure Lua is installed and the `LUA_DIR` environment variable is set.

## Runtime Issues

### Missing Assets
Ensure all required assets are in the correct directories:
- `assets/scripts/`
- `assets/textures/`
- `assets/sounds/`

### Crashes
- **Error**: `Component not registered before use`.
  - Solution: Ensure all components are registered in the ECS before use.
- **Error**: `File not found`.
  - Solution: Verify the file paths in the Lua scripts.

## Development Tools

### Dev Console Not Working
- Ensure the `~` key is mapped correctly.
- Check the console output for initialization errors.

### Profiler Not Displaying
- Ensure `GameAPI.UpdateProfilerMetrics()` is called from C++.
- Verify that the profiler was initialized with `LuaProfiler.Init()`.

## Need More Help?
If you need further assistance, create an issue on GitHub or contact the development team.
