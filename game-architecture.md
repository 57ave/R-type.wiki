# Game Architecture

The R-Type game is structured into several key modules, each responsible for a specific aspect of the game. This document provides an overview of the architecture and how the modules interact.

## Module Overview

```
┌──────────────────────────────────────────────────────┐
│                    Game Application                  │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌────────────────────────────────────────────────┐ │
│  │           Game Module (game.md)                │ │
│  │  - Gameplay mechanics                          │ │
│  │  - Player controls & Enemy AI                  │ │
│  │  - Power-ups & Stage progression               │ │
│  └────────────────────────────────────────────────┘ │
│                        ▲                             │
│                        │                             │
│  ┌────────────────────┴─────────────────────────┐   │
│  │       Engine Module (engine.md)              │   │
│  │  - ECS (Entity-Component-System)             │   │
│  │  - Rendering, Audio, Scripting               │   │
│  │  - Input, Networking Foundation              │   │
│  └────────────────────────────────────────────────┘ │
│                        ▲                             │
│           ┌────────────┴────────────┐               │
│           │                         │               │
│  ┌────────┴─────────┐     ┌────────┴──────────┐   │
│  │  Client Module   │     │  Server Module    │   │
│  │  - Connections   │     │  - Game State     │   │
│  │  - State Sync    │     │  - Broadcasting   │   │
│  │  - Rendering     │     │  - Validation     │   │
│  └──────────────────┘     └───────────────────┘   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

## Modules

### Engine Module
**Location**: [Engine](engine.md) / [Detailed Architecture](architecture/engine-detailed.md)

The core of the game, responsible for:
- **Entity-Component-System (ECS)**: Manages entities and their components
  - See [ECS System - Deep Dive](architecture/ecs-system.md) for comprehensive details
- **Rendering**: Handles graphics and visual effects
- **Scripting**: Integrates Lua for gameplay logic and configuration
- **Audio**: Manages sound effects and music
- **Networking**: Provides multiplayer support foundation
- **Input**: Captures keyboard and mouse events

### Game Module
**Location**: [Game](game.md) / [Game Module Architecture](architecture/game-module.md)

Implements gameplay mechanics specific to R-Type:
- **Player Controls**: Movement and weapon firing
- **Enemy AI**: Behavior patterns and spawning
- **Power-ups and Upgrades**: Special items and buffs
- **Stage Progression**: Difficulty scaling and level advancement

### Client Module
**Location**: [Client Architecture](architecture/client-module.md)

Handles the multiplayer client:
- **Connection Management**: Connecting to the server
- **Input Handling**: Sending player input to server
- **State Synchronization**: Receiving and applying game state updates
- **Rendering**: Drawing the game state for the player
- **Prediction**: Client-side prediction and interpolation

### Server Module
**Location**: [Server Architecture](architecture/server-module.md)

Manages the multiplayer server:
- **Client Management**: Handling client connections and sessions
- **Authoritative State**: Maintaining the single source of truth
- **State Broadcasting**: Sending updates to all clients
- **Input Processing**: Validating and applying player inputs
- **Rule Enforcement**: Preventing cheating and ensuring fairness

## Data Flow

### Single Player Flow
```
Player Input
    ↓
[InputSystem]
    ↓
[Game Logic - Player/Enemy/Physics Systems]
    ↓
[RenderSystem]
    ↓
Frame Rendered
```

### Multiplayer Flow
```
Client Side:
  Player Input → [InputSystem] → [Send to Server]

Server Side:
  [Receive Input] → [Validate] → [Apply to ECS] 
    → [Run Game Systems] → [Serialize State]

Client Side:
  [Receive State] → [Apply to ECS] → [RenderSystem] → Frame Rendered
```

## Key Architectural Patterns

### ECS Pattern
Decouples game logic from data, making the game modular and extensible. See [ECS System - Deep Dive](architecture/ecs-system.md).

### Client-Server Model
The server maintains authoritative state; clients send input and receive updates. See [Client Architecture](architecture/client-module.md) and [Server Architecture](architecture/server-module.md).

### Lua Scripting
Allows rapid iteration and customization of gameplay mechanics without recompilation.

## Documentation Index

**Core Engine**:
- [Engine Overview](engine.md)
- [Engine Detailed Architecture](architecture/engine-detailed.md)
- [ECS System - Deep Dive](architecture/ecs-system.md)

**Game Mechanics**:
- [Game Overview](game.md)
- [Game Module Architecture](architecture/game-module.md)
- [Gameplay Mechanics](gameplay-mechanics.md)

**Networking**:
- [Client Module Architecture](architecture/client-module.md)
- [Server Module Architecture](architecture/server-module.md)
- [Networking Overview](networking/overview.md)
- [Network Protocol](networking/protocol.md)

**Other**:
- [Lua Scripting](lua-scripting.md)
- [Development Tools](development-tools.md)
