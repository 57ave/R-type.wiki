# Enemy AI

This document provides detailed information about enemy types, behaviors, and AI patterns in R-Type.

## Table of Contents

1. [Enemy Types](#enemy-types)
2. [AI Architecture](#ai-architecture)
3. [Behavior Patterns](#behavior-patterns)
4. [Boss Encounters](#boss-encounters)
5. [Spawning System](#spawning-system)
6. [Configuration](#configuration)

## Enemy Types

### Fighter

**Stats**:
- Health: 30 HP
- Damage: 10 HP (collision)
- Movement Speed: 100 pixels/second
- Reward: 100 points

**Characteristics**:
- Most basic enemy type
- No weapon
- Simple straight-line movement
- Effective in large numbers

**Spawn Pattern**:
- Wave 1: 8 fighters
- Wave 2: 2 fighters (mixed with shooters)
- Wave 3: 2 fighters (mixed with other types)

**Behavior**:
```
Entry: Spawn at top of screen
Movement: Straight line downward
No interaction: Pass through player area
Exit: Leave screen at bottom
```

### Shooter

**Stats**:
- Health: 50 HP
- Damage: 15 HP (projectile), 10 HP (collision)
- Movement Speed: 80 pixels/second
- Fire Rate: 0.5 seconds
- Projectile Speed: 150 pixels/second
- Reward: 250 points

**Characteristics**:
- Fires projectiles at player
- Moderate difficulty
- Requires dodging

**Spawn Pattern**:
- Wave 2: 3 shooters
- Wave 3: 4 shooters

**Behavior**:
```
Entry: Spawn at top, staggered positions
Movement: Move toward player X position
Firing: When player in line of sight
        Fire in player direction (with leading)
Exit: Remove when defeated or leave screen
```

### Bomber

**Stats**:
- Health: 80 HP
- Damage: 30 HP (explosion), 20 HP (collision)
- Movement Speed: 40 pixels/second
- Explosion Radius: 80 pixels
- Reward: 500 points

**Characteristics**:
- Slow but powerful
- Explodes on contact
- Large danger zone
- Requires careful avoidance

**Spawn Pattern**:
- Wave 3: 2 bombers
- Boss stage: 1-2 bombers as minions

**Behavior**:
```
Entry: Spawn at top-middle
Movement: Slow descent toward player
Collision: Explodes on contact
           Deals splash damage to nearby entities
Timeout: Explodes after 10 seconds if no collision
Exit: Remove after explosion
```

### Mini-Boss

**Stats**:
- Health: 200 HP
- Damage: 20 HP (projectile), 15 HP (collision)
- Movement Speed: 120 pixels/second
- Fire Rate: 0.3 seconds (higher RoF)
- Reward: 1000 points

**Characteristics**:
- Stronger than normal enemies
- Intelligent movement (dodges player shots)
- Rapid fire pattern
- Appears midway through later stages

**Behavior**:
```
Entry: Dramatic entrance
Movement: Circular/figure-8 pattern
Firing: Continuous projectile stream
Evasion: Dodge pattern when player shoots
Exit: Explosion with item drops on defeat
```

### Stage Boss

**Stats**:
- Health: 500 HP (varies per stage)
- Damage: Varies by attack (20-50 HP)
- Movement Speed: Limited (mostly stationary)
- Fire Rate: Varies by phase
- Reward: 5000 + 1000×stage points

**Characteristics**:
- Multiple phases
- Complex attack patterns
- Stationary or slow movement
- Dramatic visuals and audio

**Phases**:
1. **Phase 1** (100% → 66% HP)
   - Basic attack pattern
   - Projectile volleys
   - Simple dodging required

2. **Phase 2** (66% → 33% HP)
   - Increased fire rate
   - Spawns minions
   - More complex patterns

3. **Phase 3** (33% → 0% HP)
   - Desperate attack
   - Projectile walls
   - Final phase requires skill

**Defeat Sequence**:
```
Boss health → 0
Animation: Dramatic explosion
Items: Multiple power-ups drop
Audio: Boss defeated theme plays
Score: Large bonus awarded
Progression: Next stage unlocked
```

## AI Architecture

### State Machine

All enemies (except fighters) use a state machine:

```
┌──────────────────────────────────────┐
│         IDLE STATE                   │
│  Wait for spawn signal               │
└──────────────────────────────────────┘
         │
         ├─────────────────┐
         ▼                 ▼
    ┌─────────────┐   ┌────────────────┐
    │ CHASE       │   │ PATROL         │
    │ Move toward │   │ Simple pattern │
    │ player      │   │                │
    └─────────────┘   └────────────────┘
         │                 │
         ▼                 ▼
    ┌─────────────────────────────┐
    │  ATTACK STATE              │
    │  Fire weapon (if equipped)  │
    └─────────────────────────────┘
         │
         ▼
    ┌─────────────────────────────┐
    │  DEATH STATE               │
    │  Play explosion            │
    │  Spawn items               │
    └─────────────────────────────┘
```

### Movement Patterns

**Linear**:
```
┌─────────────────────────────┐
│  ────────►                  │
│  ────────►                  │
│  ────────►                  │
│  ────────►                  │
└─────────────────────────────┘
Simple straight line movement
```

**Sine Wave**:
```
┌─────────────────────────────┐
│  ▁▂▃▂▁▂▃▂▁  Direction: Right │
│           ▔▓▔▓▔             │
└─────────────────────────────┘
Oscillates side-to-side
```

**Circular**:
```
┌─────────────────────────────┐
│      ▁▂▃▂▁                  │
│    ▔     ▔                  │
│   ▔       ▔                 │
│    ▁▂▃▂▁                    │
└─────────────────────────────┘
Orbits around center point
```

**Figure-8**:
```
Combination of two circles
More complex pattern
Higher difficulty
```

## Behavior Patterns

### Targeting System

Enemies use predictive targeting:

```cpp
// Calculate where player will be
float travelTime = distance / projectileSpeed;
Vector2 futurePlayerPos = 
    playerPos + (playerVelocity * travelTime);

// Fire toward future position
FireAt(futurePlayerPos);
```

### Aggression Levels

| Level | Fire Rate | Accuracy | Movement |
|-------|-----------|----------|----------|
| Passive | Slow (2s) | 70% | Predictable |
| Aggressive | Normal (0.5s) | 85% | Erratic |
| Berserk | Fast (0.2s) | 95% | Chaotic |

Difficulty scaling increases aggression level:
- Stage 1-2: Passive
- Stage 3-5: Aggressive
- Stage 6+: Berserk

### Attack Patterns

**Single Shot**:
- One projectile per volley
- Low damage, easy to dodge
- Used by early-game enemies

**Spread Shot**:
- 3 projectiles in cone
- Covers wider area
- Requires precise dodging

**Salvo**:
- Multiple shots in rapid succession
- High burst damage
- Harder to avoid

**Wall Pattern**:
- Projectiles form wall
- Requires movement through gaps
- Used by bosses

## Boss Encounters

### Boss 1: Fighter Captain

**Theme**: Waves of fighters and projectiles

**Phase 1** (100-66% HP):
- Attack: 5-projectile spread shot
- Pattern: Stationary, fires downward
- Weakness: Player can circle behind

**Phase 2** (66-33% HP):
- Movement: Slow horizontal movement
- Attack: Faster spread shots
- Minions: Spawns 3 shooters

**Phase 3** (33-0% HP):
- Attack: Projectile walls
- Movement: Erratic dodging
- Final: Desperation attack sequence

### Boss 2: Destroyer (Later Stages)

**Theme**: Heavy bombardment

**Stats**: 750 HP  
**Attacks**: 
- Missile volley
- Laser beam sweep
- Minion waves

### Boss 3: Behemoth (Final Stages)

**Stats**: 1000+ HP  
**Difficulty**: Maximum  
**Attacks**: Multi-directional assault

## Spawning System

### Wave Definition

```lua
-- assets/scripts/waves.lua
Waves = {
    [1] = {
        {type = "fighter", x = 100, y = -50, delay = 0},
        {type = "fighter", x = 200, y = -50, delay = 0.5},
        {type = "fighter", x = 300, y = -50, delay = 1.0},
    },
    [2] = {
        {type = "shooter", x = 150, y = -50, delay = 0},
        {type = "shooter", x = 250, y = -50, delay = 0},
        {type = "fighter", x = 100, y = -50, delay = 1.0},
    },
}
```

### Spawn Mechanics

**Spawn Point**: Top of screen (y = -50)
**Timing**: Enemies spawn at specified delays
**Count**: Wave ends when all enemies defeated
**Progression**: Next wave starts automatically

### Difficulty Adjustments

```
For stage > 1:
multiplier = 1 + (stage - 1) * 0.2

Applied to:
- Health: health *= multiplier
- Damage: damage *= multiplier
- Speed: speed *= multiplier
- Fire Rate: increased by sqrt(multiplier)
```

## Configuration

### Enemy Configuration File

```lua
-- assets/scripts/enemies_config.lua

EnemyTypes = {
    fighter = {
        health = 30,
        speed = 100,
        damage = 10,
        texture = "enemy_fighter.png",
        animationFrames = 4,
        size = {width = 32, height = 32},
    },
    
    shooter = {
        health = 50,
        speed = 80,
        damage = 15,
        fireRate = 0.5,
        projectileSpeed = 150,
        texture = "enemy_shooter.png",
        animationFrames = 4,
        size = {width = 40, height = 40},
    },
    
    -- More enemy types...
}
```

### AI Behavior Configuration

```lua
-- assets/scripts/ai_config.lua

AIBehaviors = {
    aggression = {
        [1] = { fireRate = 2.0, accuracy = 0.7 },  -- Passive
        [2] = { fireRate = 0.5, accuracy = 0.85 }, -- Aggressive
        [3] = { fireRate = 0.2, accuracy = 0.95 }, -- Berserk
    },
    
    movementPatterns = {
        linear = { speed = 100, amplitude = 0 },
        sine = { speed = 100, amplitude = 100, frequency = 2 },
        circular = { radius = 150, speed = 100 },
    },
}
```

---

## Conclusion

R-Type's enemy system provides:
- ✅ Variety of enemy types
- ✅ Intelligent AI behaviors
- ✅ Scalable difficulty
- ✅ Memorable boss encounters
- ✅ Configurable patterns

For more on gameplay, see [Gameplay Mechanics](../gameplay-mechanics.md).
