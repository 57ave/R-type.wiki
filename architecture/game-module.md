# Game Module - Architecture

This document describes the Game module, which implements the core gameplay mechanics of the R-Type game.

## Table of Contents

1. [Overview](#overview)
2. [Responsibilities](#responsibilities)
3. [Architecture](#architecture)
4. [Player Controls](#player-controls)
5. [Enemy AI System](#enemy-ai-system)
6. [Power-ups and Upgrades](#power-ups-and-upgrades)
7. [Stage Progression](#stage-progression)
8. [Integration with Engine](#integration-with-engine)

## Overview

The Game module sits on top of the Engine module and is responsible for:
- Handling player input and controls
- Managing enemy behavior and spawning
- Implementing power-up systems
- Controlling stage progression and difficulty

Unlike the Engine (which is domain-agnostic), the Game module is R-Type specific.

## Responsibilities

### 1. Player Controls

**Input Processing**:
- Capture keyboard input for movement (arrow keys, WASD)
- Capture spacebar for firing
- Capture Shift for special abilities

**Player State Management**:
- Track player position, health, weapon state
- Manage invincibility frames
- Handle player death and respawn

**Components Used**:
- `Position` - Player location
- `Velocity` - Player movement
- `Health` - Player health points
- `Weapon` - Weapon state and cooldown
- `Sprite` - Player sprite and animation

### 2. Enemy AI

**Enemy Types**:
- **Basic Fighters**: Simple movement patterns
- **Shooters**: Fire projectiles at player
- **Bombers**: Explode when destroyed
- **Bosses**: Multiple phases with complex patterns

**Behavior Systems**:
- Movement patterns (sine wave, circular, etc.)
- Targeting and attack logic
- State machine for multi-phase behaviors
- Difficulty scaling

**Spawning**:
- Waves of enemies
- Boss encounters
- Configurable spawn rates

### 3. Power-ups and Upgrades

**Types**:
- **Weapon Upgrades**: Increase firepower
- **Speed Boost**: Temporary movement speed increase
- **Shield**: Temporary invincibility
- **Health Recovery**: Restore health

**Implementation**:
- Collectible items dropped by enemies
- Visual and audio feedback on collection
- Temporary vs. permanent buffs

### 4. Stage Progression

**Stage Structure**:
- Multiple stages with increasing difficulty
- Waves of enemies per stage
- Boss battles between stages
- Victory/Defeat conditions

**Progression Logic**:
- Stage completion detection
- Difficulty scaling based on stage number
- Player progress tracking

## Architecture

### High-Level Flow

```
┌─────────────────────────────────────┐
│       Game Module                   │
├─────────────────────────────────────┤
│                                     │
│  ┌────────────────────────────┐    │
│  │ Input System               │    │
│  │ - Capture keyboard input   │    │
│  │ - Update player velocity   │    │
│  └────────────────────────────┘    │
│               │                     │
│               ▼                     │
│  ┌────────────────────────────┐    │
│  │ Movement System            │    │
│  │ - Update positions         │    │
│  │ - Apply physics            │    │
│  └────────────────────────────┘    │
│               │                     │
│               ▼                     │
│  ┌────────────────────────────┐    │
│  │ Collision System           │    │
│  │ - Detect collisions        │    │
│  │ - Handle damage            │    │
│  └────────────────────────────┘    │
│               │                     │
│               ▼                     │
│  ┌────────────────────────────┐    │
│  │ Weapon System              │    │
│  │ - Fire projectiles         │    │
│  │ - Cooldown management      │    │
│  └────────────────────────────┘    │
│               │                     │
│               ▼                     │
│  ┌────────────────────────────┐    │
│  │ Enemy AI System            │    │
│  │ - Update enemy behavior    │    │
│  │ - Handle enemy attacks     │    │
│  └────────────────────────────┘    │
│               │                     │
│               ▼                     │
│  ┌────────────────────────────┐    │
│  │ Render System              │    │
│  │ - Draw all entities        │    │
│  └────────────────────────────┘    │
│                                     │
└─────────────────────────────────────┘
```

### System Dependency Order

```
1. InputSystem        → Updates player velocity from keyboard
2. MovementSystem     → Updates positions based on velocity
3. AnimationSystem    → Updates sprite frames
4. CollisionSystem    → Detects collisions and applies effects
5. WeaponSystem       → Fires projectiles and manages cooldown
6. EnemyAISystem      → Updates enemy behavior
7. HealthSystem       → Applies damage and removes dead entities
8. RenderSystem       → Draws all entities
9. NetworkSystem      → Sends state updates (multiplayer)
```

## Player Controls

### Input Mapping

| Input | Action |
|-------|--------|
| Left Arrow / A | Move Left |
| Right Arrow / D | Move Right |
| Up Arrow / W | Move Up |
| Down Arrow / S | Move Down |
| Space | Fire Weapon |
| Shift | Special Ability |
| ~ | Open Dev Console |

### Player State

```cpp
struct Player {
    Position position;
    Velocity velocity;
    Health health;
    Weapon weapon;
    bool invincible;
    float invincibleTimer;
};
```

### Movement Constraints

- **Speed Limit**: Maximum velocity cap
- **Boundary**: Player cannot leave screen
- **Acceleration**: Smooth rather than instant movement (optional)

## Enemy AI System

### Enemy Types

#### Basic Fighter
```
Behavior:
- Move in a fixed pattern
- No attacks
- Simple collision detection

Spawn Rate: High
Difficulty: 1/5
```

#### Shooter
```
Behavior:
- Move toward player
- Fire projectiles at intervals
- Simple prediction/leading

Spawn Rate: Medium
Difficulty: 3/5
```

#### Bomber
```
Behavior:
- Move slowly toward player
- Explode on collision or after time
- Large damage radius

Spawn Rate: Low
Difficulty: 4/5
```

#### Boss
```
Behavior:
- Multiple attack patterns
- Phase transitions based on health
- Large projectile attacks
- Minion spawning

Spawn Rate: Once per stage
Difficulty: 5/5
```

### AI Components

```cpp
struct MovementPattern {
    enum Type { Linear, Sine, Circular, Random };
    Type type;
    float speed;
    float amplitude;
    float frequency;
};

struct AIBehavior {
    enum State { Idle, Chase, Attack, Retreat, Dead };
    State currentState;
    float stateTimer;
    float attackCooldown;
};
```

### Wave System

```lua
-- Define wave in assets/scripts/waves.lua
Waves = {
    [1] = {
        { type = "fighter", x = 100, y = 50, delay = 0 },
        { type = "fighter", x = 150, y = 50, delay = 0.5 },
        { type = "shooter", x = 200, y = 100, delay = 2 }
    },
    [2] = {
        -- More enemies
    }
}
```

## Power-ups and Upgrades

### Power-up Types

```cpp
enum class PowerUpType {
    WeaponUpgrade,    // Increase damage
    SpeedBoost,       // Increase movement speed
    Shield,           // Temporary invincibility
    HealthRestore,    // Restore HP
    RapidFire         // Increase fire rate
};

struct PowerUp {
    PowerUpType type;
    float duration;      // For temporary buffs
    Position position;
    Velocity velocity;   // Fall toward player
};
```

### Drop Mechanics

```lua
-- Config drop chances
DropChances = {
    WeaponUpgrade = 0.1,
    SpeedBoost = 0.05,
    Shield = 0.08,
    HealthRestore = 0.15
}
```

### Collection System

```cpp
class PowerUpSystem : public ECS::System {
    void Update(float dt) override {
        // Check collision between player and powerups
        // Apply effect on collection
        // Remove powerup entity
    }
};
```

## Stage Progression

### Stage Structure

```
Stage 1
├─ Wave 1: 5 fighters
├─ Wave 2: 3 fighters + 2 shooters
├─ Wave 3: 1 bomber + 4 fighters
└─ Boss Fight: Fighter Boss (Phase 1, Phase 2)

Stage 2
└─ ...

Stage 10+
└─ Endless mode
```

### Difficulty Scaling

```cpp
// Difficulty multiplier increases with stage
float difficultyMultiplier = 1.0f + (stage - 1) * 0.15f;

// Applied to:
// - Enemy health: health *= difficultyMultiplier
// - Enemy damage: damage *= difficultyMultiplier
// - Enemy speed: speed *= difficultyMultiplier
// - Enemy spawn rate: faster spawning
```

### Victory Conditions

```
- Defeat all waves in a stage
- Defeat the boss
- Survive for specific time (endless mode)
```

### Defeat Conditions

```
- Player health reaches 0
- Player collides with boss (some bosses)
- Time expires (if applicable)
```

## Integration with Engine

### ECS Components Used

**From Engine**:
- `Position` - Entity location
- `Velocity` - Entity movement
- `Sprite` - Visual representation
- `Animation` - Sprite animation
- `Collider` - Collision bounds
- `Health` - Hit points

**Game-Specific**:
- `Player` - Player data
- `Enemy` - Enemy type and state
- `Weapon` - Weapon configuration
- `PowerUp` - Power-up type
- `Projectile` - Bullet/missile data

### Systems Used

**From Engine**:
- `MovementSystem` - Update positions
- `RenderSystem` - Draw sprites
- `AnimationSystem` - Update animations
- `CollisionSystem` - Detect collisions

**Game-Specific**:
- `PlayerControlSystem` - Handle input
- `EnemyAISystem` - Update enemy behavior
- `WeaponSystem` - Fire projectiles
- `PowerUpSystem` - Handle collectibles
- `StageProgressionSystem` - Manage stage flow

### Lua Integration

```lua
-- assets/scripts/init.lua
GameAPI.SpawnEnemy("fighter", 100, 50)
GameAPI.GetPlayerHealth()
GameAPI.SetStage(1)
GameAPI.SetDifficulty(3)
```

---

## Conclusion

The Game module brings the R-Type gameplay to life by implementing:
- Player control mechanics
- Enemy AI and spawning
- Power-up systems
- Stage progression

All while leveraging the flexible ECS architecture provided by the Engine module.

For more details, see [Gameplay Mechanics](../gameplay-mechanics.md) and [Enemy AI](../gameplay/enemy-ai.md).
