# Gameplay Mechanics

This document describes the core gameplay mechanics of R-Type.

## Table of Contents

1. [Player Controls](#player-controls)
2. [Movement and Physics](#movement-and-physics)
3. [Weapon System](#weapon-system)
4. [Health and Damage](#health-and-damage)
5. [Enemy Behavior](#enemy-behavior)
6. [Power-ups and Upgrades](#power-ups-and-upgrades)
7. [Stage Progression](#stage-progression)
8. [Game Modes](#game-modes)
9. [Scoring System](#scoring-system)

## Player Controls

### Keyboard Controls

| Input | Action |
|-------|--------|
| **Arrow Keys** or **WASD** | Move player |
| **Space** | Fire weapon |
| **Shift** | Special ability |
| **Escape** | Pause menu |
| **~** | Dev console |

### Movement

**Movement Properties**:
- **Max Speed**: 300 pixels/second
- **Acceleration**: Instant (no ramping)
- **Direction**: 8-way movement (N, NE, E, SE, S, SW, W, NW)

**Boundaries**:
- Player cannot move off-screen
- Left/Right boundaries: x = 0 to 1024
- Top/Bottom boundaries: y = 0 to 768

### Special Abilities

Players can perform special moves with increased power:

- **Charge Shot**: Hold space for up to 2 seconds
- **Shield**: Temporary invulnerability (from power-up)
- **Dash**: Quick lateral movement (future feature)

## Movement and Physics

### Velocity System

```
Position Update:
position.x += velocity.x * deltaTime
position.y += velocity.y * deltaTime

where velocity is updated by:
- Player input
- Momentum/inertia (minimal in R-Type)
- Force effects (knockback, explosions)
```

### Coordinate System

```
(0, 0) ──────► (1024, 0)
  │                │
  │    Game        │
  │    Area        │
  │                │
  ▼                ▼
(0, 768) ──────► (1024, 768)
```

### Collision Detection

**Type**: AABB (Axis-Aligned Bounding Box)

```cpp
bool AABB(const Box& a, const Box& b) {
    return (a.x < b.x + b.width &&
            a.x + a.width > b.x &&
            a.y < b.y + b.height &&
            a.y + a.height > b.y);
}
```

## Weapon System

### Player Weapon

**Default Weapon**:
- **Fire Rate**: 0.1 seconds (10 shots/second max)
- **Damage**: 10 HP per shot
- **Projectile Speed**: 400 pixels/second
- **Projectile Size**: 4x4 pixels

### Weapon Upgrades

**Double Shot**: Fire 2 projectiles per shot (10 second duration)  
**Triple Shot**: Fire 3 projectiles in spread pattern (8 second duration)  
**Rapid Fire**: Fire rate doubled (5 second duration)

## Health and Damage

### Player Health

**Starting Health**: 100 HP

**Damage Sources**:
- Enemy projectiles: 10-20 HP
- Enemy collision: 10-50 HP (varies by enemy)
- Explosions: 5-30 HP (proximity-based)

**Invincibility Frames**: 1.5 seconds after taking damage (player flashes)

## Enemy Behavior

### Enemy Types

| Type | HP | Damage | Behavior | Speed | Reward |
|------|----|---------| -------- | ----- | ------ |
| **Fighter** | 30 | 10 (contact) | Straight line | 100 px/s | 100 pts |
| **Shooter** | 50 | 15 (projectile) | Move + shoot | 80 px/s | 250 pts |
| **Bomber** | 80 | 30 (explosion) | Approach slowly | 40 px/s | 500 pts |
| **Boss** | 500+ | Varies | Multi-phase | Varies | 5000+ pts |

### Enemy AI States

Enemies follow a simple state machine:
1. **Idle**: Wait for trigger
2. **Chase**: Move toward player, fire if in range
3. **Flee**: Move away from player (low health)
4. **Death**: Explosion, drop items

## Power-ups and Upgrades

### Power-up Types

| Type | Effect | Duration | Drop Chance |
|------|--------|----------|------------|
| **Speed Boost** | +50% movement speed | 8s | 15% |
| **Weapon Upgrade** | Double shot | 10s | 10% |
| **Shield** | Full invulnerability | 3s | 5% |
| **Health Restore** | +25 HP | Instant | 20% |
| **Triple Shot** | 3-projectile spread | 8s | 2% |
| **Rapid Fire** | +100% fire rate | 5s | 8% |

**Collection**: Walk over power-up to collect instantly.

## Stage Progression

### Stage Structure

Each stage consists of:
1. **Wave 1**: 8 basic enemies
2. **Wave 2**: 5 fighters + 3 shooters
3. **Wave 3**: 2 bombers + 4 shooters + 2 fighters
4. **Boss Fight**: Unique boss entity

### Difficulty Scaling

```
multiplier = 1.0 + (stage - 1) * 0.2

Stage 1: 1.0x
Stage 2: 1.2x
Stage 5: 1.8x
Stage 10: 2.8x
```

Affects: Enemy health, damage, speed, fire rate

## Game Modes

### Story Mode
- Progress through 10+ stages
- Escalating difficulty
- Boss fights between stages
- High score tracking

### Survival Mode
- Infinite waves of enemies
- Difficulty increases every 2 minutes
- Leaderboard tracking

### Practice Mode
- Single stage, adjustable difficulty
- Infinite ammo/health
- Used for learning patterns

## Scoring System

| Action | Points |
|--------|--------|
| Defeat Fighter | 100 |
| Defeat Shooter | 250 |
| Defeat Bomber | 500 |
| Defeat Boss | 5000 |
| Stage Bonus | 1000 × stage |
| No Damage Bonus | 500 × stage |

**Combo Multiplier**: 1.5x for defeating enemies without damage

---

Refer to the [Lua Scripting](lua-scripting.md) page for details on configuring gameplay mechanics.  
See [Enemy AI](gameplay/enemy-ai.md) for detailed enemy information.  
Check [Power-ups & Items](gameplay/power-ups.md) for collectible details.
