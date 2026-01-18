# Engine Module - Detailed Architecture

The Engine module is the foundational system of the R-Type game, providing core services that all other modules depend on. It is organized into several key subsystems.

## Table of Contents

1. [Overview](#overview)
2. [Core Subsystems](#core-subsystems)
3. [ECS Architecture](#ecs-architecture)
4. [Rendering Pipeline](#rendering-pipeline)
5. [Audio System](#audio-system)
6. [Input System](#input-system)
7. [Scripting Integration](#scripting-integration)
8. [Networking Foundation](#networking-foundation)
9. [Performance Considerations](#performance-considerations)

## Overview

The Engine is responsible for:
- **Entity-Component-System (ECS)**: Managing game objects and their behaviors
- **Rendering**: Drawing game elements to the screen
- **Audio**: Playing sound effects and music
- **Input**: Capturing keyboard and mouse events
- **Scripting**: Executing Lua scripts for dynamic behavior
- **Networking**: Providing abstractions for client-server communication
- **Timing**: Managing frame timing and delta time calculations

## Core Subsystems

### ECS (Entity-Component-System)

Located in `engine/include/ecs/`:

#### Components
- **Definition**: Data containers that represent properties of entities
- **Examples**: `Position`, `Velocity`, `Sprite`, `Health`, `Collider`
- **Design**: Components are pure data with no logic

#### Entities
- **Definition**: Unique identifiers that aggregate components
- **Creation**: `Entity entity = coordinator.CreateEntity()`
- **Destruction**: `coordinator.DestroyEntity(entity)`

#### Systems
- **Definition**: Logic that operates on entities with specific component combinations
- **Examples**: `MovementSystem`, `RenderSystem`, `CollisionSystem`
- **Design**: Systems iterate over entities matching their signature

#### Coordinator
- **Definition**: Central hub for ECS operations
- **Responsibilities**:
  - Creating and destroying entities
  - Adding/removing components
  - Registering systems
  - Managing entity signatures

```cpp
// Example ECS Usage
ECS::Coordinator coordinator;

// Register components
coordinator.RegisterComponent<Position>();
coordinator.RegisterComponent<Velocity>();

// Create entity
ECS::Entity entity = coordinator.CreateEntity();
coordinator.AddComponent(entity, Position{100, 200});
coordinator.AddComponent(entity, Velocity{5, 0});

// Create system
auto movementSystem = coordinator.RegisterSystem<MovementSystem>();
ECS::Signature signature;
signature.set(coordinator.GetComponentType<Position>(), true);
signature.set(coordinator.GetComponentType<Velocity>(), true);
coordinator.SetSystemSignature<MovementSystem>(signature);
```

### Rendering Pipeline

Located in `engine/include/rendering/`:

#### Architecture
```
┌──────────────────────────────────────┐
│    Rendering Abstraction Layer       │
├──────────────────────────────────────┤
│  Window Interface (SFMLWindow)       │
│  Renderer Interface (SFMLRenderer)   │
│  Texture Management (SFMLTexture)    │
│  Sprite Rendering (SFMLSprite)       │
└────────────────────┬─────────────────┘
                     │
                     ▼
        ┌────────────────────┐
        │   SFML Library     │
        │  (Graphics Lib)    │
        └────────────────────┘
```

#### Key Classes

**Window**
- Manages the game window
- Handles window events
- Provides render target

**Renderer**
- Issues draw calls
- Manages render states
- Handles clearing and present

**Texture**
- Loads image files from disk
- Manages GPU memory
- Provides texture handles

**Sprite**
- Renders textured quads
- Applies transformations (position, rotation, scale)
- Manages animation frames

#### Rendering Flow
```
1. Clear screen
2. For each entity with Sprite component:
   - Get Position and Animation data
   - Calculate sprite transform
   - Issue draw call
3. Present frame to display
```

### Audio System

Located in `engine/include/engine/Audio.hpp`:

#### Components

**SoundBuffer**
- Stores audio data in memory
- Loaded once, used multiple times
- Thread-safe access

**Sound**
- Plays audio from a SoundBuffer
- Controls playback (play, pause, stop)
- Adjusts volume and pitch

**AudioManager**
- Central audio resource manager
- Caches loaded sound buffers
- Manages global volume

#### Usage Example
```cpp
rtype::engine::AudioManager audioManager;
audioManager.loadSound("shoot", "assets/sounds/shoot.wav");
audioManager.playSound("shoot", 100.0f);
audioManager.setGlobalVolume(80.0f);
```

### Input System

Located in `engine/include/engine/Input.hpp`:

#### Input Events

Supported event types:
- `KeyPressed` / `KeyReleased`
- `MouseMoved`
- `MouseButtonPressed` / `MouseButtonReleased`
- `MouseWheelScrolled`
- `Closed` / `Resized`

#### Key Codes

Comprehensive keyboard support:
- Letter keys (A-Z)
- Number keys (0-9)
- Function keys (F1-F15)
- Arrow keys and navigation
- Special keys (Escape, Enter, Space, etc.)

#### Usage Pattern
```cpp
rtype::engine::InputEvent event;
while (window.pollEvent(event)) {
    if (event.type == rtype::engine::EventType::KeyPressed) {
        if (event.key.code == rtype::engine::Key::Space) {
            // Handle space key press
        }
    }
}
```

## ECS Architecture

### Component Management

**ComponentManager**
- Maintains type registry for components
- Stores component data in arrays
- Provides O(1) access to components

**ComponentArray**
```
Template specialized per component type:
  - Stores dense array of component data
  - Maps entities to array indices
  - Supports efficient iteration
```

### Entity Management

**EntityManager**
- Manages entity creation and destruction
- Assigns unique entity IDs
- Tracks entity signatures (which components they have)

**Signature**
- Bitset representing component composition
- Used for system-entity matching
- Efficient intersection queries

### System Management

**SystemManager**
- Registry of all active systems
- Tracks system signatures
- Notifies systems of entity changes

**System Lifecycle**
```
1. Init()     - One-time initialization
2. Update()   - Called every frame
3. Shutdown() - Cleanup
```

### Dynamic System Loading

**SystemLoader**
- Loads systems from shared libraries (.so/.dll/.dylib)
- Supports hot-reloading without engine restart
- Symbol resolution and validation

## Rendering Pipeline

### Frame Rendering Process

```
Frame Start
    ↓
Clear Screen
    ↓
For Each System in Order:
    ├─ Update Logic
    └─ Issue Render Commands
    ↓
For Each Entity with Sprite:
    ├─ Get Transform
    ├─ Get Texture
    └─ Issue Draw Call
    ↓
Present Frame
    ↓
Swap Buffers
    ↓
Frame End
```

### Batch Rendering

- Sprites are rendered in order of iteration
- Could be optimized with draw call batching
- Currently single-threaded rendering

## Audio System

### Sound Playback

1. **Loading**: Audio file → SoundBuffer (once)
2. **Playback**: Sound instance plays from buffer
3. **Control**: Volume, pitch, loop settings

### Audio Manager

```cpp
// Example: Sound effect system
class SoundEffectSystem : public ECS::System {
    void Update(float dt) override {
        for (auto entity : mEntities) {
            auto& soundEffect = coordinator.GetComponent<SoundEffect>(entity);
            audioManager.playSound(soundEffect.name, soundEffect.volume);
        }
    }
};
```

## Scripting Integration

Located in `engine/include/engine/scripting/`:

### LuaState Singleton

- Central Lua environment
- Hot-reload support
- Error callback handling
- Script caching

### Key Features

**Script Loading**
```cpp
Scripting::LuaState::Instance().LoadScript("assets/scripts/init.lua");
```

**Function Calling**
```cpp
auto result = Scripting::LuaState::Instance().CallFunction<int>("GetDifficulty");
```

**Hot Reload**
```cpp
Scripting::LuaState::Instance().EnableHotReload(true);
Scripting::LuaState::Instance().CheckForChanges();
```

### Prefab System

**PrefabManager**
- Loads entity templates from Lua
- Creates instances from templates
- Supports component overrides

```lua
-- Enemy prefab in assets/scripts/enemy.lua
return {
    components = {
        Position = { x = 100, y = 100 },
        Velocity = { x = -5, y = 0 },
        Sprite = { texture = "enemy.png" },
        Health = { hp = 20 }
    }
}
```

## Networking Foundation

Located in `engine/include/network/`:

### Abstractions

**NetworkClient**
- Connects to game server
- Sends player input
- Receives state updates

**NetworkServer**
- Accepts client connections
- Broadcasts game state
- Enforces game rules

### Protocol

- **Transport**: UDP for low-latency
- **Packet Structure**: Header + payload
- **Types**: Enumerated packet types for different messages

## Performance Considerations

### ECS Optimization

1. **Cache Locality**: Components stored in contiguous arrays
2. **System Iteration**: Only processes entities with matching signatures
3. **Component Access**: O(1) lookup time

### Rendering Optimization

1. **Viewport Culling**: Only render visible entities
2. **Sprite Batching**: Potential for draw call reduction
3. **Texture Atlas**: Combine multiple textures into one

### Memory Management

1. **Entity Pool**: Pre-allocate entities to avoid allocations
2. **Component Array**: Dense packing for CPU cache efficiency
3. **System Reuse**: Avoid creating systems per entity

### Audio Optimization

1. **Buffer Caching**: Load once, reuse multiple times
2. **Sound Pool**: Limit simultaneous sound instances
3. **Volume Culling**: Avoid playing distant sounds

---

## Key Takeaways

The Engine provides a robust foundation for game development through:
- **ECS Architecture**: Flexible, data-driven design
- **Abstracted Rendering**: Easy to swap graphics backend
- **Scripting Support**: Rapid iteration with Lua
- **Modular Systems**: Each system handles specific concerns
- **High Performance**: Optimized for real-time gameplay

For more details, see [ECS System](ecs-system.md) and related documents.
