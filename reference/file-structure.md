# File Structure Guide

This document explains the organization of the R-Type project directory structure.

## Overview

```
r-type/
├── engine/              # Core game engine
├── game/                # Game-specific code
├── client/              # Client application
├── server/              # Server application
├── tests/               # Test suite
├── assets/              # Game assets (images, sounds, scripts)
├── docs/                # Documentation
├── wiki/                # This wiki
├── CMakeLists.txt       # Build configuration
├── Protocol.md          # Network protocol documentation
└── README.md            # Project overview
```

## Engine Module (`engine/`)

The core game engine providing ECS, rendering, audio, input, and scripting.

```
engine/
├── CMakeLists.txt
├── include/             # Header files
│   ├── components/      # ECS components
│   │   ├── Position.hpp
│   │   ├── Velocity.hpp
│   │   ├── Sprite.hpp
│   │   ├── Health.hpp
│   │   ├── Collider.hpp
│   │   ├── Weapon.hpp
│   │   ├── Animation.hpp
│   │   └── ...
│   ├── ecs/             # Entity-Component-System
│   │   ├── ECS.hpp
│   │   ├── Coordinator.hpp
│   │   ├── EntityManager.hpp
│   │   ├── ComponentManager.hpp
│   │   ├── ComponentArray.hpp
│   │   ├── SystemManager.hpp
│   │   ├── System.hpp
│   │   └── Types.hpp
│   ├── engine/          # Engine abstractions
│   │   ├── Audio.hpp    # Audio system
│   │   ├── Clock.hpp    # Timing utilities
│   │   ├── Input.hpp    # Input events
│   │   ├── Keyboard.hpp # Keyboard state
│   │   ├── core/        # Engine core
│   │   │   └── SystemLoader.hpp  # Dynamic system loading
│   │   └── scripting/   # Lua integration
│   │       ├── LuaState.hpp
│   │       ├── PrefabManager.hpp
│   │       ├── ScriptSystem.hpp
│   │       └── ComponentBindings.hpp
│   ├── network/         # Networking
│   │   ├── NetworkClient.hpp
│   │   ├── NetworkServer.hpp
│   │   ├── Protocol.hpp
│   │   ├── RTypeProtocol.hpp
│   │   ├── Packet.hpp
│   │   ├── UdpClient.hpp
│   │   └── UdpServer.hpp
│   ├── rendering/       # Rendering system
│   │   ├── Renderer.hpp
│   │   ├── Window.hpp
│   │   ├── sfml/        # SFML implementation
│   │   │   ├── SFMLRenderer.hpp
│   │   │   ├── SFMLWindow.hpp
│   │   │   ├── SFMLSprite.hpp
│   │   │   └── SFMLTexture.hpp
│   │   └── ...          # Other renderers (OpenGL, etc.)
│   ├── scripting/       # Scripting (alternative path)
│   │   ├── LuaState.hpp
│   │   ├── PrefabManager.hpp
│   │   ├── ScriptSystem.hpp
│   │   └── ComponentBindings.hpp
│   └── systems/         # Game systems
│       ├── MovementSystem.hpp
│       ├── RenderSystem.hpp
│       ├── CollisionSystem.hpp
│       ├── AnimationSystem.hpp
│       ├── HealthSystem.hpp
│       ├── NetworkSystem.hpp
│       └── ...
├── src/                 # Implementation files
│   ├── ecs/
│   │   ├── Coordinator.cpp
│   │   ├── EntityManager.cpp
│   │   ├── ComponentManager.cpp
│   │   └── SystemManager.cpp
│   ├── engine/
│   │   ├── Audio.cpp
│   │   ├── Clock.cpp
│   │   └── Input.cpp
│   ├── network/
│   │   ├── NetworkClient.cpp
│   │   ├── NetworkServer.cpp
│   │   ├── UdpClient.cpp
│   │   └── UdpServer.cpp
│   ├── rendering/
│   │   ├── sfml/
│   │   │   ├── SFMLRenderer.cpp
│   │   │   ├── SFMLWindow.cpp
│   │   │   └── ...
│   │   └── ...
│   ├── scripting/
│   │   ├── LuaState.cpp
│   │   ├── PrefabManager.cpp
│   │   └── ComponentBindings.cpp
│   └── systems/
│       └── (System implementations)
└── external/            # Third-party libraries
    ├── SFML/
    ├── Lua/
    └── Sol2/
```

### Engine Module Organization

| Component | Location | Purpose |
|-----------|----------|---------|
| **ECS** | `include/ecs/` | Core entity-component-system |
| **Components** | `include/components/` | Data structures for entities |
| **Rendering** | `include/rendering/` | Graphics and sprite management |
| **Audio** | `include/engine/Audio.hpp` | Sound effects and music |
| **Input** | `include/engine/Input.hpp` | Keyboard and mouse input |
| **Networking** | `include/network/` | Client-server communication |
| **Scripting** | `include/engine/scripting/` | Lua integration |
| **Systems** | `include/systems/` | Game logic (movement, collision, etc.) |

## Game Module (`game/`)

Game-specific code implementing R-Type gameplay.

```
game/
├── CMakeLists.txt
├── main.cpp             # Game entry point
├── include/
│   ├── systems/         # Game-specific systems
│   │   ├── PlayerControlSystem.hpp
│   │   ├── EnemyAISystem.hpp
│   │   ├── WeaponSystem.hpp
│   │   ├── PowerUpSystem.hpp
│   │   └── StageProgressionSystem.hpp
│   ├── components/      # Game-specific components
│   │   ├── Player.hpp
│   │   ├── Enemy.hpp
│   │   ├── PowerUp.hpp
│   │   └── ...
│   └── factories/       # Entity factories
│       ├── EnemyFactory.hpp
│       ├── PlayerFactory.hpp
│       └── ProjectileFactory.hpp
├── src/
│   ├── systems/
│   │   ├── PlayerControlSystem.cpp
│   │   ├── EnemyAISystem.cpp
│   │   ├── WeaponSystem.cpp
│   │   ├── PowerUpSystem.cpp
│   │   └── StageProgressionSystem.cpp
│   ├── components/
│   │   └── (Component implementations, mostly data)
│   └── factories/
│       ├── EnemyFactory.cpp
│       ├── PlayerFactory.cpp
│       └── ProjectileFactory.cpp
└── assets/              # Game-specific assets
    └── (Referenced from main assets/)
```

## Client Module (`client/`)

Multiplayer client application.

```
client/
├── CMakeLists.txt
├── main.cpp             # Client entry point
└── assets/              # Client resources
```

The client primarily uses the game module and engine, with minimal additional code needed.

## Server Module (`server/`)

Multiplayer server application.

```
server/
├── CMakeLists.txt
├── main.cpp             # Server entry point
├── include/
│   ├── systems/         # Server-specific systems
│   │   ├── ServerNetworkSystem.hpp
│   │   ├── AnticheatSystem.hpp
│   │   └── ...
│   └── GameServer.hpp
└── src/
    └── (Server implementations)
```

The server runs the same ECS and game systems as the client, but doesn't render graphics.

## Assets Directory (`assets/`)

Game assets including images, sounds, and scripts.

```
assets/
├── scripts/             # Lua configuration and logic
│   ├── init.lua              # Initialization script
│   ├── master_config.lua     # Global configuration
│   ├── gameplay_config.lua   # Gameplay parameters
│   ├── bosses_config.lua     # Boss definitions
│   ├── enemies_config.lua    # Enemy definitions
│   ├── powerups_config.lua   # Power-up definitions
│   └── ...
├── textures/            # Sprite images
│   ├── player.png
│   ├── enemies/
│   │   ├── fighter.png
│   │   ├── shooter.png
│   │   └── ...
│   ├── projectiles/
│   │   ├── player_bullet.png
│   │   └── enemy_bullet.png
│   ├── powerups/
│   │   ├── weapon_upgrade.png
│   │   ├── shield.png
│   │   └── ...
│   └── background/
│       ├── stage1.png
│       └── ...
└── sounds/              # Audio files
    ├── music/
    │   ├── stage1.ogg
    │   └── ...
    ├── effects/
    │   ├── shoot.wav
    │   ├── explosion.wav
    │   ├── powerup_collect.wav
    │   └── ...
    └── ui/
        └── ...
```

### Asset Management

Assets are loaded via the `AudioManager` and rendering systems:

```cpp
// Load texture
auto playerTexture = renderer.LoadTexture("assets/textures/player.png");

// Load sound
audioManager.LoadSound("shoot", "assets/sounds/effects/shoot.wav");

// Load Lua script
LuaState::Instance().LoadScript("assets/scripts/enemies_config.lua");
```

## Tests Directory (`tests/`)

Automated tests for engine and game systems.

```
tests/
├── CMakeLists.txt
├── NetworkTests.cpp       # Network system tests
├── ECSTests.cpp          # ECS system tests
├── PhysicsTests.cpp      # Physics/movement tests
└── ...
```

## Documentation (`docs/` and `wiki/`)

Project documentation.

```
docs/                       # Technical documentation
├── README.md
├── FILE_STRUCTURE.md
├── ecs_detailed.puml
├── engine_architecture_complete.puml
└── ...

wiki/                       # User-facing wiki
├── README.md
├── game-architecture.md
├── build-and-run.md
├── lua-scripting.md
├── architecture/
│   ├── engine-detailed.md
│   ├── ecs-system.md
│   ├── game-module.md
│   ├── client-module.md
│   └── server-module.md
├── gameplay/
│   ├── enemy-ai.md
│   ├── power-ups.md
│   └── stage-design.md
├── networking/
│   ├── overview.md
│   ├── protocol.md
│   └── synchronization.md
└── ...
```

## Build Output (`build/`)

Generated build artifacts (not committed to repository).

```
build/
├── CMakeCache.txt
├── CMakeFiles/
├── engine/                  # Engine library
│   └── libengine.a
├── game/                    # Game executable
│   └── r-type_game
├── client/                  # Client executable
│   └── r-type_client
├── server/                  # Server executable
│   └── r-type_server
└── tests/                   # Test executables
    └── r-type_tests
```

## Key Files

### CMakeLists.txt

The top-level CMake build configuration. Defines:
- Project metadata
- Compiler flags and C++ standard (C++20)
- Dependencies (SFML, Lua, Sol2)
- Build targets (engine, game, client, server, tests)
- Compiler flags

### Protocol.md

Network protocol specification:
- Packet format
- Packet types
- Serialization format
- Message flow examples

### README.md

Project overview:
- Quick start
- Build instructions
- Architecture overview
- Contributing guidelines

## Include Path Organization

When including headers, use relative paths from the `include/` directory:

```cpp
// ✅ Correct
#include <ecs/Coordinator.hpp>
#include <engine/Audio.hpp>
#include <network/NetworkClient.hpp>
#include <systems/MovementSystem.hpp>

// ❌ Avoid
#include "../../engine/include/ecs/Coordinator.hpp"
#include "../engine/ecs/Coordinator.hpp"
```

## Adding New Files

When adding new source files:

1. **Create header** in appropriate `include/` subdirectory
2. **Create implementation** in corresponding `src/` subdirectory
3. **Update CMakeLists.txt** to include new source files
4. **Add #include guards** to headers
5. **Follow naming conventions**: PascalCase for classes, snake_case for files

Example:
```
include/systems/NewSystem.hpp    (PascalCase - class name)
src/systems/new_system.cpp       (snake_case - file name)
```

---

## Conclusion

The file structure is organized logically by:
- **Module**: Engine, Game, Client, Server
- **Layer**: Include/src separation
- **System**: ECS, Rendering, Networking, Scripting, etc.

This organization makes it easy to:
- Find relevant code
- Add new features
- Maintain separation of concerns
- Scale the codebase

For more details on specific modules, see the Architecture section of the wiki.
