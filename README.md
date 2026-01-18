# R-Type Game Wiki

Welcome to the **R-Type Game Wiki**! This is the comprehensive documentation hub for the R-Type game project. Whether you're a developer, contributor, or player, you'll find detailed information about the game's architecture, systems, gameplay, and development process.

## Quick Navigation

### 🏗️ Architecture & Design
- [Game Architecture](game-architecture.md) - High-level overview of the game structure
- [Engine Module - Detailed](architecture/engine-detailed.md) - Core engine systems and components
- [ECS System](architecture/ecs-system.md) - Entity-Component-System deep dive
- [Game Module](architecture/game-module.md) - Gameplay logic and mechanics
- [Client Module](architecture/client-module.md) - Client-side networking and rendering
- [Server Module](architecture/server-module.md) - Server-side state management

### 🛠️ Development & Building
- [Build and Run](build-and-run.md) - Complete build instructions for all platforms
- [Development Tools](development-tools.md) - Dev console, profiler, and debugging tools
- [Lua Scripting](lua-scripting.md) - Lua integration and API reference
- [Hot Reload System](development/hot-reload.md) - Live script reloading guide

### 🎮 Gameplay
- [Gameplay Mechanics](gameplay-mechanics.md) - Core game mechanics and rules
- [Enemy AI](gameplay/enemy-ai.md) - Enemy behavior patterns and boss mechanics
- [Power-ups & Items](gameplay/power-ups.md) - Collectible items and their effects
- [Stage Design](gameplay/stage-design.md) - Level design and progression

### 🔗 Networking
- [Networking Overview](networking/overview.md) - Client-server communication
- [Protocol Specification](networking/protocol.md) - Packet structure and types
- [Synchronization](networking/synchronization.md) - Game state sync strategies

### 📚 Reference & Guides
- [File Structure](reference/file-structure.md) - Project directory organization
- [Contributing](contributing.md) - How to contribute to the project
- [Troubleshooting](troubleshooting.md) - Solutions to common issues
- [Future Enhancements](future-enhancements.md) - Planned features and improvements

---

## Overview

The R-Type game is a modern reimagining of the classic arcade shooter. It features:

✨ **Key Features:**
- **Multiplayer Support**: Real-time client-server networking
- **Entity-Component System (ECS)**: Flexible, data-driven architecture
- **Lua Scripting**: Dynamic gameplay configuration and customization
- **Advanced Rendering**: SFML-based graphics with sprite animation
- **Audio System**: Sound effects and music management
- **Integrated Dev Tools**: In-game console and performance profiler
---

## Architecture at a Glance

The game is organized into four main modules:

```
┌─────────────────────────────────────────────────┐
│              R-Type Game                        │
├─────────────────────────────────────────────────┤
│                                                 │
│  ┌──────────────┐         ┌──────────────┐     │
│  │   Engine     │◄───────►│   Game       │     │
│  │              │         │              │     │
│  │ • ECS        │         │ • Logic      │     │
│  │ • Rendering  │         │ • AI         │     │
│  │ • Audio      │         │ • Mechanics  │     │
│  │ • Scripting  │         │              │     │
│  └──────────────┘         └──────────────┘     │
│        ▲                          ▲             │
│        │                          │             │
│  ┌──────────────────────┬─────────────────┐    │
│  │     Networking       │                 │    │
│  ├──────────┬───────────┤                 │    │
│  │  Client  │  Server   │                 │    │
│  │          │           │                 │    │
│  └──────────┴───────────┘                 │    │
│                                           │    │
└─────────────────────────────────────────────────┘
```

For a detailed breakdown, see [Game Architecture](game-architecture.md).

---

## Documentation by Role

### For Game Developers
- Start with [Gameplay Mechanics](gameplay-mechanics.md)
- Learn about [Lua Scripting](lua-scripting.md)
- Check out [Enemy AI](gameplay/enemy-ai.md) and [Power-ups](gameplay/power-ups.md)

### For Engine Developers
- Read [Engine Module - Detailed](architecture/engine-detailed.md)
- Deep dive into [ECS System](architecture/ecs-system.md)
- Explore [Development Tools](development-tools.md)

### For Network Programmers
- Start with [Networking Overview](networking/overview.md)
- Study [Protocol Specification](networking/protocol.md)
- Understand [Synchronization](networking/synchronization.md)

### For Contributors
- Review [Contributing](contributing.md) guidelines
- Check [File Structure](reference/file-structure.md)
- Consult [Build and Run](build-and-run.md) for setup

---

## Key Concepts

### Entity-Component-System (ECS)
A data-driven architecture where:
- **Entities** are unique objects in the game world
- **Components** store data (position, velocity, health, etc.)
- **Systems** contain logic that operates on entities with specific components

This separation makes the code modular, reusable, and performant.

### Lua Integration
The game uses Lua 5.4 with Sol2 for:
- Dynamic gameplay configuration
- Enemy behavior scripting
- Hot-reloading of game logic
- Dev console and profiler integration

### Client-Server Model
Multiplayer is handled with:
- **Server** maintains authoritative game state
- **Clients** send player input and receive state updates
- **UDP Protocol** for low-latency communication
- **Tick-based synchronization** for deterministic gameplay

---

## Common Tasks

### Add a New Component
1. Create header in `engine/include/components/`
2. Add binding in `engine/src/scripting/ComponentBindings.cpp`
3. Register with ECS in `Coordinator`

### Create a New System
1. Inherit from `ECS::System`
2. Implement `Init()`, `Update(float dt)`, `Shutdown()`
3. Register in game initialization

### Add Lua Script
1. Create `.lua` file in `assets/scripts/`
2. Use `LuaState::LoadScript(path)`
3. Access via `GameAPI` functions

### Add Enemy Type
1. Define enemy in `assets/scripts/enemies_config.lua`
2. Create behavior function in Lua
3. Spawn via `EnemyFactory` or console

---

## Resources

- **[C++ Reference](https://cppreference.com/)**: C++ standard library
- **[SFML Documentation](https://www.sfml-dev.org/documentation/)**: Graphics library
- **[Lua Manual](https://www.lua.org/manual/5.4/)**: Lua language reference
- **[Sol2 Documentation](https://sol2.readthedocs.io/)**: C++/Lua binding library

---

## Getting Help

- **Found a Bug?** Create an issue on GitHub
- **Need Help?** Check [Troubleshooting](troubleshooting.md)
- **Want to Contribute?** See [Contributing](contributing.md)
- **Have Questions?** Read the relevant architecture document

---

**Last Updated**: January 18, 2026  
**Current Version**: 1.0.0  
**Status**: Active Development

Thank you for being part of the R-Type project! 🚀
