# Power-ups & Items

This document details the power-up system and collectible items in R-Type.

## Table of Contents

1. [Power-up Types](#power-up-types)
2. [Collection Mechanics](#collection-mechanics)
3. [Duration and Stacking](#duration-and-stacking)
4. [Configuration](#configuration)
5. [Visual Feedback](#visual-feedback)

## Power-up Types

### Speed Boost

**Icon**: Green circle with arrow  
**Effect**: +50% movement speed (300 → 450 px/s)  
**Duration**: 8 seconds  
**Drop Chance**: 15%  
**Rarity**: Common  

**Benefits**:
- Easier to dodge projectiles
- Quicker enemy engagement
- Better boss evasion

**Drawbacks**:
- Harder to control precision movement
- Can overshoot safe areas

### Weapon Upgrade

**Icon**: Blue square with projectile  
**Effect**: Double shot (fire 2 projectiles per shot)  
**Duration**: 10 seconds  
**Drop Chance**: 10%  
**Rarity**: Uncommon  

**Benefits**:
- Increased damage output
- Better crowd control
- Wider coverage area

**Configuration**:
```lua
WeaponUpgrades = {
    doubleShot = {
        projectileCount = 2,
        spreadAngle = 15,      -- degrees between projectiles
        damageMult = 0.9,      -- 90% damage per projectile
        fireRateReduction = 0.9, -- 10% slower fire rate
    },
}
```

### Shield

**Icon**: Purple hexagon with glow  
**Effect**: Temporary invulnerability  
**Duration**: 3 seconds  
**Drop Chance**: 5%  
**Rarity**: Rare  

**Benefits**:
- Absorbs damage
- Allows aggressive play
- Can break through enemy walls

**Visual Indicator**:
```
Player surrounded by blue/purple shield aura
Shield depletes when hit
Breaks after duration expires
```

**Mechanics**:
- Blocks projectiles and collisions
- Doesn't prevent status effects
- Can absorb multiple hits
- Doesn't stack (refreshes duration)

### Health Restore

**Icon**: Red heart  
**Effect**: Restore 25 HP (or 25% of max)  
**Duration**: Instant  
**Drop Chance**: 20%  
**Rarity**: Common  

**Benefits**:
- Extends survivability
- Allows aggressive gameplay
- Cumulative healing

**Rules**:
- Cannot overheal (capped at max HP)
- Shows "+25" floating text on collection
- Plays heal sound effect
- Multiple collectibles stack

### Triple Shot

**Icon**: Yellow star with 3 projectiles  
**Effect**: Fire 3 projectiles in spread pattern  
**Duration**: 8 seconds  
**Drop Chance**: 2%  
**Rarity**: Very Rare  

**Benefits**:
- Highest damage potential
- Covers large area
- Breaks multiple targets

**Mechanics**:
```
Left:   -20° angle
Center:  0° angle (straight)
Right:  +20° angle

Each projectile does 100% damage
Fire rate slightly reduced (0.8x)
```

### Rapid Fire

**Icon**: Orange lightning bolt  
**Effect**: Double fire rate (0.1s → 0.05s cooldown)  
**Duration**: 5 seconds  
**Drop Chance**: 8%  
**Rarity**: Uncommon  

**Benefits**:
- Sustained damage
- Better for group enemies
- Fills screen with projectiles

**Drawbacks**:
- High ammo consumption
- Fills screen (harder to see)
- Individual projectile damage unchanged

## Collection Mechanics

### Pickup System

**Collision Detection**:
```cpp
class PowerUpSystem : public ECS::System {
    void Update(float dt) override {
        auto& powerUpPosition = GetComponent<Position>(powerUp);
        auto& playerPosition = GetComponent<Position>(player);
        
        float distance = Distance(powerUpPosition, playerPosition);
        
        if (distance < PICKUP_RADIUS) {
            CollectPowerUp(powerUp);
        }
    }
};
```

**Pickup Radius**: 40 pixels (fairly generous)

**Collection Effects**:
1. Sound effect plays ("power_collect.wav")
2. Particle effect at collection point
3. "+Power Name" text floats upward
4. Power-up removed from game
5. Effect immediately applied to player

### Spawn Mechanics

**Drop Chance Calculation**:
```lua
-- When enemy defeated
if math.random() < dropChances.speedBoost then
    SpawnPowerUp("speedBoost", enemyX, enemyY)
elseif math.random() < dropChances.weaponUpgrade then
    SpawnPowerUp("weaponUpgrade", enemyX, enemyY)
-- ... etc
end

-- dropChances defined in config
```

**Spawn Location**: Enemy's death position ± random offset (20px)

**Lifetime**: 
- 15 seconds before despawning
- Visual fade warning at 3 seconds
- Sound warning at despawn

## Duration and Stacking

### Duration System

**Display**:
- Remaining duration shown in HUD
- Colored bar indicating time left
- Countdown timer

**Expiration**:
- Effect immediately removed when duration ends
- Sound plays for expiration
- UI updates
- No visual pop-in (smooth fade)

### Stacking Rules

**Same Power-up**:
```
Scenario 1: Collect Speed Boost, then another
├─ Duration resets to full (8 seconds)
├─ Speed stays at 450 px/s (doesn't add)
└─ Visual indicator refreshes

Scenario 2: Collect Triple Shot, then Double Shot
├─ Triple Shot ends, Double Shot activated
├─ No overlap (different types)
└─ Smooth transition
```

**Multiple Effects**:
```
Can have active simultaneously:
- One movement upgrade (Speed Boost) OR
- One weapon upgrade (Double/Triple/RapidFire) - only 1
- One defensive upgrade (Shield)
- Permanent health buff

Priorities:
Shield > Weapon Upgrade > Movement > Health
```

## Configuration

### Power-up Configuration File

```lua
-- assets/scripts/powerups_config.lua

PowerUpConfig = {
    speedBoost = {
        speedMultiplier = 1.5,
        duration = 8.0,
        dropChance = 0.15,
        texture = "speedboost.png",
        size = {width = 24, height = 24},
        sound = "powerup_speed.wav",
    },
    
    weaponUpgrade = {
        projectileCount = 2,
        spreadAngle = 15,
        damageMult = 0.9,
        duration = 10.0,
        dropChance = 0.10,
        texture = "weapon_upgrade.png",
    },
    
    shield = {
        duration = 3.0,
        dropChance = 0.05,
        texture = "shield.png",
        auraTex = "shield_aura.png",
    },
    
    healthRestore = {
        amount = 25,
        maxOverheal = 0,  -- Can't overheal
        dropChance = 0.20,
        texture = "health.png",
    },
    
    tripleShot = {
        projectileCount = 3,
        spreadAngle = 20,
        duration = 8.0,
        dropChance = 0.02,
        texture = "triple_shot.png",
    },
    
    rapidFire = {
        fireRateMultiplier = 2.0,
        duration = 5.0,
        dropChance = 0.08,
        texture = "rapid_fire.png",
    },
}

-- Drop chance table
DropChances = {
    speedBoost = 0.15,
    weaponUpgrade = 0.10,
    shield = 0.05,
    healthRestore = 0.20,
    tripleShot = 0.02,
    rapidFire = 0.08,
    noDropChance = 0.40,  -- 40% chance nothing drops
}
```

## Visual Feedback

### On-Screen Indicators

**Power-up Duration HUD**:
```
┌─────────────────────────────────────┐
│ Active Effects:                     │
│ • Speed Boost: ████░░░░  5.2s      │
│ • Double Shot: ████████░  8.1s     │
│ • Shield:      ██░░░░░░  0.8s      │
└─────────────────────────────────────┘
```

**Color Coding**:
- Green: Beneficial (Speed, Weapons)
- Purple: Defensive (Shield)
- Red: Health related

### Animation and Effects

**Collection**:
- Particle burst at collection point
- "+25 HP" text floats upward and fades
- Power-up icon scales and moves to HUD
- Sound plays immediately

**Active Effect**:
- Player surrounded by visual aura
- Color indicates effect type
- Intensity varies with remaining time
- Fades as duration expires

**Expiration**:
- Aura fades out (0.5s animation)
- Pulsing warning at last 2 seconds
- Sound plays when expired
- HUD bar disappears

---

## Conclusion

The power-up system provides:
- ✅ Strategic resource management
- ✅ Temporary gameplay variety
- ✅ Risk-reward decisions
- ✅ Difficulty balancing
- ✅ Visual excitement and feedback

For more on gameplay, see [Gameplay Mechanics](../gameplay-mechanics.md).
