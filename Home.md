# R-Type Game Wiki

Welcome to the **R-Type Game Wiki**! This wiki serves as the central hub for all documentation related to the R-Type game project. Here, you'll find detailed information about the game's architecture, development tools, gameplay mechanics, and more.

## Table of Contents

1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Game Architecture](#game-architecture)
4. [Development Tools](#development-tools)
5. [Gameplay Mechanics](#gameplay-mechanics)
6. [Lua Scripting](#lua-scripting)


---

## Overview

The R-Type game is a modern reimagining of the classic arcade shooter. It features:
- Multiplayer support
- Advanced enemy AI
- Customizable gameplay mechanics
- Lua scripting for rapid development
- Integrated developer tools (console and profiler)

This wiki provides all the resources you need to understand, develop, and contribute to the project.

---

## Getting Started

### Prerequisites
- **Operating System**: macOS, Linux, or Windows
- **Dependencies**: CMake, SFML, Lua
- **Compiler**: GCC, Clang, or MSVC

### Cloning the Repository
```bash
git clone https://github.com/your-repo/r-type.git
cd r-type
```

### Building the Project
```bash
mkdir build
cd build
cmake ..
make
```

### Running the Game
```bash
./build/game/r-type_game
```

---

## Game Architecture

The game is structured into the following modules:
- **Engine**: Core systems (ECS, rendering, scripting, etc.)
- **Game**: Gameplay logic and mechanics
- **Client**: Multiplayer client
- **Server**: Multiplayer server

Refer to the [Game Architecture](game-architecture.md) page for detailed information.

---

## Development Tools

The game includes integrated development tools:
- **Dev Console**: Command-line interface for debugging
- **Lua Profiler**: Real-time performance monitoring

Refer to the [Development Tools](development-tools.md) page for usage instructions.

---

## Gameplay Mechanics

Learn about:
- Player controls
- Enemy types and behaviors
- Power-ups and upgrades
- Stages and waves

Refer to the [Gameplay Mechanics](gameplay-mechanics.md) page for details.

---

## Lua Scripting

The game uses Lua for:
- Configuring gameplay mechanics
- Creating UI elements
- Writing custom scripts

Refer to the [Lua Scripting](lua-scripting.md) page for examples and API documentation.

---

Thank you for being part of the R-Type project! 🚀
