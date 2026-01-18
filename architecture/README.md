# Architecture Documentation

This folder contains detailed architectural documentation for the R-Type game. These documents provide in-depth information about how the game is structured and implemented.

## Quick Navigation

### Core Engine Architecture
- **[Engine Module - Detailed](engine-detailed.md)** - Complete overview of the engine's subsystems (rendering, audio, input, scripting, networking)
- **[ECS System - Deep Dive](ecs-system.md)** - Comprehensive guide to the Entity-Component-System pattern, including components, entities, systems, and the coordinator

### Multiplayer Architecture
- **[Client Module](client-module.md)** - Client-side implementation details including connection management, input handling, state synchronization, and rendering
- **[Server Module](server-module.md)** - Server-side implementation including client management, authoritative state, state broadcasting, and rule enforcement

### Game-Specific
- **[Game Module](game-module.md)** - Gameplay mechanics implementation including player controls, enemy AI, power-ups, and stage progression

## Architecture Overview

```
┌────────────────────────────────────────┐
│    Game Module (game-specific)         │
│    - Gameplay mechanics                │
│    - Player AI & Enemy AI              │
└────────────────┬───────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────┐
│    Engine Module (game-agnostic)       │
│    - ECS system                        │
│    - Rendering, Audio, Input           │
│    - Lua scripting                     │
└────────────────┬───────────────────────┘
                 │
         ┌───────┴───────┐
         │               │
    ┌────▼─────┐   ┌────▼──────┐
    │  Client  │   │  Server    │
    │ Module   │   │  Module    │
    └──────────┘   └────────────┘
```

## Document Purpose

Each document focuses on a specific aspect:

| Document | Purpose | Audience |
|----------|---------|----------|
| Engine-Detailed | Complete engine architecture & subsystems | Developers working on engine systems |
| ECS System | In-depth ECS pattern explanation & examples | Developers implementing components/systems |
| Client Module | Network client implementation | Developers working on multiplayer features |
| Server Module | Network server implementation | Developers working on multiplayer features |
| Game Module | Game-specific mechanics | Game designers & gameplay programmers |

## Key Patterns

### Entity-Component-System (ECS)
- Pure data-oriented design
- Separates data (components) from logic (systems)
- Enables composition over inheritance

### Client-Server Model
- Server is authoritative source of truth
- Clients send input and receive state updates
- Ensures fair multiplayer gameplay

## Getting Started

1. **New to the project?** Start with [Game Architecture](../game-architecture.md) for high-level overview
2. **Working on engine?** Read [Engine-Detailed](engine-detailed.md) and [ECS System](ecs-system.md)
3. **Working on networking?** Read [Client Module](client-module.md) and [Server Module](server-module.md)
4. **Working on gameplay?** Read [Game Module](game-module.md) and reference [Gameplay Mechanics](../gameplay-mechanics.md)

## Related Documentation

- [Game Architecture](../game-architecture.md) - High-level architecture overview
- [Engine Overview](../engine.md) - Quick reference for engine responsibilities
- [Game Overview](../game.md) - Quick reference for game module responsibilities
- [Networking Overview](../networking/overview.md) - Networking concepts
- [Network Protocol](../networking/protocol.md) - Wire protocol specifications
- [Lua Scripting](../lua-scripting.md) - Scripting integration guide
