# R-Type Game Wiki

Welcome to the **R-Type Game Wiki**! This wiki serves as the central hub for all documentation related to the R-Type game project. Here, you'll find detailed information about the game's architecture, development tools, gameplay mechanics, and more.

## Quick Navigation

**First time here?**
- Start with [Game Architecture](game-architecture.md) for a high-level overview
- Then read [Building and Running](build-and-run.md) to set up the project

**Looking for specific information?**
- **Engine Architecture**: [Engine](engine.md) → [Detailed Architecture](architecture/engine-detailed.md) → [ECS Deep Dive](architecture/ecs-system.md)
- **Networking**: [Networking Overview](networking/overview.md) → [Client Module](architecture/client-module.md) → [Server Module](architecture/server-module.md)
- **Game Mechanics**: [Game](game.md) → [Game Module](architecture/game-module.md) → [Gameplay Mechanics](gameplay-mechanics.md)
- **Scripting**: [Lua Scripting](lua-scripting.md)
- **Development**: [Development Tools](development-tools.md) → [Contributing](contributing.md)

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
| **Engine** | Core systems: ECS, rendering, audio, input, scripting, networking foundation | [Overview](engine.md) / [Detailed](architecture/engine-detailed.md) |
| **Game** | Gameplay mechanics: player controls, enemy AI, power-ups, stage progression | [Overview](game.md) / [Detailed](architecture/game-module.md) |
| **Client** | Multiplayer client: connection, input handling, state sync, rendering | [Architecture](architecture/client-module.md) |
| **Server** | Multiplayer server: state management, broadcasting, rule enforcement | [Architecture](architecture/server-module.md) |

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
- [Game Architecture Overview](game-architecture.md)
- [Architecture Documentation Index](architecture/README.md)
- [ECS System - Deep Dive](architecture/ecs-system.md)

### Gameplay
- [Gameplay Mechanics](gameplay-mechanics.md)
- [Power-ups System](gameplay/power-ups.md)

### Networking
- [Networking Overview](networking/overview.md)
- [Network Protocol Specification](networking/protocol.md)
- [Client Module Architecture](architecture/client-module.md)
- [Server Module Architecture](architecture/server-module.md)

### Development
- [Building and Running](build-and-run.md)
- [Development Tools](development-tools.md)
- [Lua Scripting Guide](lua-scripting.md)
- [Project File Structure](reference/file-structure.md)

### Community
- [Contributing Guidelines](contributing.md)
- [Troubleshooting](troubleshooting.md)

---

Thank you for being part of the R-Type project! 🚀
