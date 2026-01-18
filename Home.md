# R-Type Game Wiki

Welcome to the **R-Type Game Wiki**! This wiki serves as the central hub for all documentation related to the R-Type game project. Here, you'll find detailed information about the game's architecture, development tools, gameplay mechanics, and more.

## Quick Navigation

**First time here?**
- Start with [Game Architecture](https://github.com/57ave/R-type/wiki/game-architecture.md) for a high-level overview
- Then read [Building and Running](https://github.com/57ave/R-type/wiki/build-and-run.md) to set up the project

**Looking for specific information?**
- **Engine Architecture**: [Engine](https://github.com/57ave/R-type/wiki/engine.md) → [Detailed Architecture](https://github.com/57ave/R-type/wiki/architecture/engine-detailed.md) → [ECS Deep Dive](https://github.com/57ave/R-type/wiki/architecture/ecs-system.md)
- **Networking**: [Networking Overview](https://github.com/57ave/R-type/wiki/networking/overview.md) → [Client Module](https://github.com/57ave/R-type/wiki/architecture/client-module.md) → [Server Module](https://github.com/57ave/R-type/wiki/architecture/server-module.md)
- **Game Mechanics**: [Game](https://github.com/57ave/R-type/wiki/game.md) → [Game Module](https://github.com/57ave/R-type/wiki/architecture/game-module.md) → [Gameplay Mechanics](https://github.com/57ave/R-type/wiki/gameplay-mechanics.md)
- **Scripting**: [Lua Scripting](https://github.com/57ave/R-type/wiki/lua-scripting.md)
- **Development**: [Development Tools](https://github.com/57ave/R-type/wiki/development-tools.md) → [Contributing](chttps://github.com/57ave/R-type/wiki/ontributing.md)

## Table of Contents

1. [Overview](#overview)
2. [Quick Start](#quick-start)
3. [Architecture](#architecture)
4. [Documentation Structure](#documentation-structure)
5. [Development Resources](#development-resources)

---

## Overview

The R-Type game is a modern reimagining of the classic arcade shooter. It features:
- Multiplayer support with client-server architecture
- Advanced enemy AI with multiple behavior patterns
- Entity-Component-System (ECS) architecture for modular design
- Lua scripting for rapid development and customization
- Integrated developer tools (console and profiler)
- Cross-platform support (macOS, Linux, Windows)

---

## Quick Start

### Prerequisites
- **Operating System**: macOS, Linux, or Windows
- **Build Tool**: CMake 3.10+
- **Compiler**: GCC, Clang, or MSVC
- **Dependencies**: SFML, Lua

### Setup
```bash
git clone https://github.com/your-repo/r-type.git
cd r-type
mkdir build && cd build
cmake ..
make
```

### Run
```bash
./r-type_game              # Single-player
./r-type_server            # Server
./r-type_game --client     # Client (multiplayer)
```

For detailed setup instructions, see [Building and Running](build-and-run.md).

---

## Architecture

### High-Level Overview
```
┌──────────────────────────────────────┐
│    Game Module (game.md)             │
│    Gameplay mechanics & AI            │
└──────────────────────────────────────┘
                 ▲
                 │
┌──────────────────────────────────────┐
│    Engine Module (engine.md)          │
│    ECS, Rendering, Audio, Input      │
└──────────────────────────────────────┘
                 ▲
         ┌───────┴───────┐
         │               │
    ┌────▼─────┐    ┌────▼──────┐
    │  Client  │    │  Server    │
    │ (game.md)│    │ (server.md)│
    └──────────┘    └────────────┘
```

### Core Modules

| Module | Purpose | Documentation |
|--------|---------|---|
| **Engine** | Core systems: ECS, rendering, audio, input, scripting, networking foundation | [Overview](https://github.com/57ave/R-type/wiki/engine.md) / [Detailed](https://github.com/57ave/R-type/wiki/architecture/engine-detailed.md) |
| **Game** | Gameplay mechanics: player controls, enemy AI, power-ups, stage progression | [Overview](https://github.com/57ave/R-type/wiki/game.md) / [Detailed](https://github.com/57ave/R-type/wiki/architecture/game-module.md) |
| **Client** | Multiplayer client: connection, input handling, state sync, rendering | [Architecture](https://github.com/57ave/R-type/wiki/architecture/client-module.md) |
| **Server** | Multiplayer server: state management, broadcasting, rule enforcement | [Architecture](https://github.com/57ave/R-type/wiki/architecture/server-module.md) |

### Key Architectural Patterns

- **ECS**: Entity-Component-System for data-oriented design
- **Client-Server**: Server-authoritative multiplayer model
- **Lua Scripting**: Dynamic gameplay configuration without recompilation

---

## Documentation Structure

The wiki is organized to avoid duplication and provide progressive disclosure:

- **Root-level files** (`engine.md`, `game.md`, etc.): Quick references and overviews
- **`architecture/` folder**: Comprehensive technical documentation
- **`networking/` folder**: Networking-specific documentation
- **Other folders**: Gameplay mechanics, reference materials, guides

See [Wiki Architecture](WIKI_ARCHITECTURE.md) for detailed explanation of documentation organization.

---

## Development Resources

### Architecture & Design
- [Game Architecture Overview](https://github.com/57ave/R-type/wiki/game-architecture.md)
- [Architecture Documentation Index](https://github.com/57ave/R-type/wiki/architecture/README.md)
- [ECS System - Deep Dive](https://github.com/57ave/R-type/wiki/architecture/ecs-system.md)

### Gameplay
- [Gameplay Mechanics](https://github.com/57ave/R-type/wiki/gameplay-mechanics.md)
- [Power-ups System](https://github.com/57ave/R-type/wiki/gameplay/power-ups.md)

### Networking
- [Networking Overview](https://github.com/57ave/R-type/wiki/networking/overview.md)
- [Network Protocol Specification](https://github.com/57ave/R-type/wiki/networking/protocol.md)
- [Client Module Architecture](https://github.com/57ave/R-type/wiki/architecture/client-module.md)
- [Server Module Architecture](https://github.com/57ave/R-type/wiki/architecture/server-module.md)

### Development
- [Building and Running](https://github.com/57ave/R-type/wiki/build-and-run.md)
- [Development Tools](https://github.com/57ave/R-type/wiki/development-tools.md)
- [Lua Scripting Guide](https://github.com/57ave/R-type/wiki/lua-scripting.md)
- [Project File Structure](https://github.com/57ave/R-type/wiki/reference/file-structure.md)

### Community
- [Contributing Guidelines](https://github.com/57ave/R-type/wiki/contributing.md)
- [Troubleshooting](https://github.com/57ave/R-type/wiki/troubleshooting.md)

---

Thank you for being part of the R-Type project! 🚀
