# ECS System - Deep Dive

This document provides an in-depth explanation of the Entity-Component-System (ECS) architecture used in the R-Type game.

## Table of Contents

1. [Introduction](#introduction)
2. [Core Concepts](#core-concepts)
3. [Architecture](#architecture)
4. [Components](#components)
5. [Entities](#entities)
6. [Systems](#systems)
7. [The Coordinator](#the-coordinator)
8. [Practical Examples](#practical-examples)
9. [Best Practices](#best-practices)
10. [Performance Analysis](#performance-analysis)

## Introduction

### What is ECS?

ECS is an architectural pattern that separates:
- **Data** (Components)
- **Logic** (Systems)
- **Objects** (Entities)

This is the opposite of traditional Object-Oriented Programming (OOP) where data and logic are bundled in classes.

### Why ECS?

**Advantages over OOP:**
- ✅ Better cache locality (data-oriented design)
- ✅ Easy to add new behaviors without modifying existing code
- ✅ Simple to parallelize (systems operate independently)
- ✅ Reduces code duplication through composition
- ✅ More flexible and reusable components

**Trade-offs:**
- ⚠️ Less intuitive for beginners
- ⚠️ Requires careful system ordering
- ⚠️ Debugging can be harder

## Core Concepts

### Entity

**Definition**: A unique identifier representing an object in the game world.

**Characteristics**:
- Lightweight integer ID
- No data of its own
- Identified by its component composition

**Lifecycle**:
```
Create → Add Components → Update → Remove Components → Destroy
```

### Component

**Definition**: A container for a specific type of data.

**Examples**:
```cpp
// Position component
struct Position {
    float x;
    float y;
};

// Health component
struct Health {
    int currentHP;
    int maxHP;
};

// Sprite component
struct Sprite {
    std::string texture;
    int frame;
};
```

**Characteristics**:
- Pure data (no logic)
- Should be small and focused
- Can be combined with other components

**Common Components**:
- **Transform**: Position, rotation, scale
- **Physics**: Velocity, acceleration
- **Rendering**: Sprite, material
- **Logic**: Health, state
- **Audio**: Sound buffer reference
- **Networking**: Network ID

### System

**Definition**: Logic that operates on entities with specific components.

**Example**:
```cpp
class MovementSystem : public ECS::System {
    void Update(float dt) override {
        for (auto entity : mEntities) {
            auto& position = coordinator.GetComponent<Position>(entity);
            auto& velocity = coordinator.GetComponent<Velocity>(entity);
            
            position.x += velocity.x * dt;
            position.y += velocity.y * dt;
        }
    }
};
```

**Characteristics**:
- Contains all logic for a specific behavior
- Only processes entities with required components
- Runs every frame

### Signature

**Definition**: A bitset representing which components an entity (or system) requires.

**Purpose**:
- Quick matching of systems to entities
- O(1) complexity for checking compatibility

**Example**:
```
Entity signature:    [Position][Velocity][Sprite][Health]
System signature:    [Position][Velocity]
Match:               ✓ (Entity has all required components)
```

## Architecture

### Component Manager

**Responsibilities**:
- Maintain type registry
- Store component data
- Provide fast component access

**Data Structure**:
```
TypeRegistry: Map<ComponentType, Integer>
              "Position" → 0
              "Velocity" → 1
              "Sprite"   → 2

ComponentArrays: Map<ComponentType, ComponentArray>
                 0 → [Position@E0, Position@E5, Position@E12]
                 1 → [Velocity@E0, Velocity@E3]
                 2 → [Sprite@E5, Sprite@E7]
```

**Operations**:
```cpp
// Register a component type
componentManager.RegisterComponent<Position>();

// Add component to entity
componentManager.AddComponent(entity, Position{100, 200});

// Get component
auto& position = componentManager.GetComponent<Position>(entity);

// Remove component
componentManager.RemoveComponent<Position>(entity);

// Check if component exists
bool hasPos = componentManager.HasComponent<Position>(entity);
```

### Entity Manager

**Responsibilities**:
- Create entities with unique IDs
- Destroy entities
- Track entity signatures

**Data Structure**:
```
Entities: Bitset<MAX_ENTITIES> (which IDs are active)
Signatures: Array<Signature> (component composition per entity)
NextEntityID: Integer (next available ID)
```

**Operations**:
```cpp
// Create entity
Entity entity = entityManager.CreateEntity();

// Destroy entity
entityManager.DestroyEntity(entity);

// Get entity signature
Signature sig = entityManager.GetSignature(entity);

// Update signature
entityManager.SetSignature(entity, newSignature);
```

### System Manager

**Responsibilities**:
- Register systems
- Track system signatures
- Notify systems of entity changes

**Data Structure**:
```
Systems: Map<SystemType, System>
Signatures: Map<SystemType, Signature>
EntitySets: Map<SystemType, Set<Entity>>
```

**Operations**:
```cpp
// Register system
auto movementSys = systemManager.RegisterSystem<MovementSystem>();

// Set required components
Signature sig;
sig.set(Position, true);
sig.set(Velocity, true);
systemManager.SetSystemSignature<MovementSystem>(sig);

// Notify of entity change
systemManager.EntitySignatureChanged(entity, newSignature);
```

## Components

### Component Design Principles

**1. Keep Components Small**
```cpp
// ❌ Bad: Too much in one component
struct PlayerComponent {
    float x, y, z;           // Position
    float vx, vy, vz;        // Velocity
    int health;              // Health
    std::string texture;     // Rendering
    // ... 20 more fields
};

// ✅ Good: Focused components
struct Position { float x, y; };
struct Velocity { float vx, vy; };
struct Health { int current, max; };
struct Sprite { std::string texture; };
```

**2. Use Composition Over Inheritance**
```cpp
// ❌ Avoid: Inheritance hierarchy
class GameObject { /* position, velocity */ };
class Character : GameObject { /* health */ };
class Player : Character { /* weapon */ };

// ✅ Prefer: Component composition
struct Position { float x, y; };
struct Health { int hp; };
struct Weapon { /* weapon data */ };
// Combine as needed on entities
```

**3. No Cross-Component Dependencies**
```cpp
// ❌ Bad: Component depends on another
struct Weapon {
    void Fire(Position& playerPos) { /* ... */ }
};

// ✅ Good: Components are independent
struct Weapon {
    float cooldown;
    int damage;
};
// Fire logic goes in a system
```

### Core Components in R-Type

**Position**
```cpp
struct Position {
    float x;
    float y;
    // or 3D: float z;
};
```

**Velocity**
```cpp
struct Velocity {
    float vx;
    float vy;
};
```

**Sprite**
```cpp
struct Sprite {
    std::string texturePath;
    int currentFrame;
    int totalFrames;
    float animationSpeed;
};
```

**Health**
```cpp
struct Health {
    int currentHP;
    int maxHP;
    bool invincible;
};
```

**Collider**
```cpp
struct Collider {
    float width;
    float height;
    std::string tag;  // "player", "enemy", "projectile"
};
```

**Weapon**
```cpp
struct Weapon {
    float fireRate;
    float cooldownTimer;
    int damage;
    std::string projectileType;
};
```

**NetworkId**
```cpp
struct NetworkId {
    uint32_t id;
};
```

## Entities

### Entity Lifecycle

**1. Creation**
```cpp
Entity player = coordinator.CreateEntity();
```

**2. Component Addition**
```cpp
coordinator.AddComponent(player, Position{100, 200});
coordinator.AddComponent(player, Velocity{0, 0});
coordinator.AddComponent(player, Health{100, 100});
coordinator.AddComponent(player, Sprite{"player.png"});
```

**3. Component Queries**
```cpp
auto& pos = coordinator.GetComponent<Position>(player);
bool hasHealth = coordinator.HasComponent<Health>(player);
```

**4. Component Removal**
```cpp
coordinator.RemoveComponent<Weapon>(player);
```

**5. Destruction**
```cpp
coordinator.DestroyEntity(player);
```

### Entity Prefabs

Create reusable entity templates:

```cpp
// Define a prefab factory
Entity CreatePlayerEntity(float x, float y) {
    Entity player = coordinator.CreateEntity();
    coordinator.AddComponent(player, Position{x, y});
    coordinator.AddComponent(player, Velocity{0, 0});
    coordinator.AddComponent(player, Health{100, 100});
    coordinator.AddComponent(player, Sprite{"player.png"});
    coordinator.AddComponent(player, Weapon{0.1f, 0, 25});
    return player;
}

// Usage
Entity player = CreatePlayerEntity(200, 300);
```

### Networking Entities

```cpp
struct NetworkId {
    uint32_t id;  // Unique across network
};

// On server
Entity enemy = coordinator.CreateEntity();
coordinator.SetNetworkId(enemy, 1001);

// On client
Entity enemy = coordinator.GetEntityByNetworkId(1001);
```

## Systems

### System Implementation

**Base Class**:
```cpp
class System {
public:
    virtual void Init() {}
    virtual void Update(float dt) {}
    virtual void Shutdown() {}
    
protected:
    std::set<Entity> mEntities;  // Entities this system operates on
};
```

**Example: Movement System**
```cpp
class MovementSystem : public ECS::System {
public:
    void Update(float dt) override {
        for (auto entity : mEntities) {
            auto& position = coordinator.GetComponent<Position>(entity);
            auto& velocity = coordinator.GetComponent<Velocity>(entity);
            
            position.x += velocity.x * dt;
            position.y += velocity.y * dt;
        }
    }
};
```

### System Ordering

**Critical**: Systems must be called in the correct order.

**Typical Order**:
```
1. InputSystem        - Capture user input
2. PhysicsSystem      - Update positions/velocities
3. CollisionSystem    - Detect and resolve collisions
4. HealthSystem       - Apply damage
5. AnimationSystem    - Update animation frames
6. RenderSystem       - Draw everything
7. NetworkSystem      - Send/receive updates
```

**Bad Order** (causes issues):
```
1. RenderSystem       - Draw with old data ✗
2. PhysicsSystem      - Update positions
```

### System Communication

**Pattern 1: Component Data**
```cpp
// PhysicsSystem updates Position
// RenderSystem reads Position
// Systems communicate through components
```

**Pattern 2: Events**
```cpp
// System A fires event: "PlayerDied"
// System B listens: "PlayerDied"
// (Not implemented in current R-Type)
```

## The Coordinator

### Central Hub

The **Coordinator** is the main interface to the ECS:

```cpp
class Coordinator {
public:
    // Entity operations
    Entity CreateEntity();
    void DestroyEntity(Entity entity);
    
    // Component operations
    template<typename T> void RegisterComponent();
    template<typename T> void AddComponent(Entity, T component);
    template<typename T> void RemoveComponent(Entity);
    template<typename T> T& GetComponent(Entity);
    template<typename T> bool HasComponent(Entity);
    
    // System operations
    template<typename T, typename... Args>
    std::shared_ptr<T> RegisterSystem(Args&&... args);
    template<typename T> void SetSystemSignature(Signature sig);
    
    // Networking
    void SetNetworkId(Entity, NetworkId);
    NetworkId GetNetworkId(Entity) const;
    Entity GetEntityByNetworkId(NetworkId) const;
    
private:
    std::unique_ptr<EntityManager> mEntityManager;
    std::unique_ptr<ComponentManager> mComponentManager;
    std::unique_ptr<SystemManager> mSystemManager;
};
```

### Usage Example

```cpp
// Initialize coordinator
ECS::Coordinator coordinator;
coordinator.Init();

// Register components
coordinator.RegisterComponent<Position>();
coordinator.RegisterComponent<Velocity>();
coordinator.RegisterComponent<Sprite>();
coordinator.RegisterComponent<Health>();

// Register systems
auto movement = coordinator.RegisterSystem<MovementSystem>();
auto render = coordinator.RegisterSystem<RenderSystem>();

ECS::Signature movementSig;
movementSig.set(coordinator.GetComponentType<Position>(), true);
movementSig.set(coordinator.GetComponentType<Velocity>(), true);
coordinator.SetSystemSignature<MovementSystem>(movementSig);

// Create entities
Entity player = coordinator.CreateEntity();
coordinator.AddComponent(player, Position{100, 200});
coordinator.AddComponent(player, Velocity{5, 0});

// Update systems
movement->Update(deltaTime);
render->Update(deltaTime);
```

## Practical Examples

### Example 1: Simple Movement

```cpp
// Components
struct Position { float x, y; };
struct Velocity { float vx, vy; };

// System
class MovementSystem : public ECS::System {
public:
    void Update(float dt) override {
        for (auto entity : mEntities) {
            auto& pos = coordinator.GetComponent<Position>(entity);
            auto& vel = coordinator.GetComponent<Velocity>(entity);
            pos.x += vel.x * dt;
            pos.y += vel.y * dt;
        }
    }
};

// Usage
Entity entity = coordinator.CreateEntity();
coordinator.AddComponent(entity, Position{0, 0});
coordinator.AddComponent(entity, Velocity{10, 20});
```

### Example 2: Health and Damage

```cpp
// Components
struct Health { int current, max; };
struct Damage { int amount; };

// System
class HealthSystem : public ECS::System {
public:
    void Update(float dt) override {
        for (auto entity : mEntities) {
            auto& health = coordinator.GetComponent<Health>(entity);
            if (coordinator.HasComponent<Damage>(entity)) {
                auto& damage = coordinator.GetComponent<Damage>(entity);
                health.current -= damage.amount;
                
                if (health.current <= 0) {
                    // Entity is dead
                    coordinator.DestroyEntity(entity);
                }
                
                coordinator.RemoveComponent<Damage>(entity);
            }
        }
    }
};
```

### Example 3: Collision Detection

```cpp
struct Collider { float width, height; std::string tag; };
struct OnCollision {};

class CollisionSystem : public ECS::System {
public:
    void Update(float dt) override {
        auto entities = std::vector<Entity>(mEntities.begin(), mEntities.end());
        
        for (size_t i = 0; i < entities.size(); ++i) {
            for (size_t j = i + 1; j < entities.size(); ++j) {
                Entity a = entities[i];
                Entity b = entities[j];
                
                auto& posA = coordinator.GetComponent<Position>(a);
                auto& posB = coordinator.GetComponent<Position>(b);
                auto& collA = coordinator.GetComponent<Collider>(a);
                auto& collB = coordinator.GetComponent<Collider>(b);
                
                if (AABB(posA, collA, posB, collB)) {
                    // Collision detected
                    coordinator.AddComponent(a, OnCollision{});
                    coordinator.AddComponent(b, OnCollision{});
                }
            }
        }
    }
    
private:
    bool AABB(const Position& p1, const Collider& c1,
              const Position& p2, const Collider& c2) {
        return (p1.x < p2.x + c2.width &&
                p1.x + c1.width > p2.x &&
                p1.y < p2.y + c2.height &&
                p1.y + c1.height > p2.y);
    }
};
```

## Best Practices

### 1. Component Organization

```
✅ DO:
- One responsibility per component
- Small, focused data structures
- No circular dependencies
- Reusable across entity types

❌ DON'T:
- Mega-components with 20+ fields
- Components that reference each other
- Game logic inside components
- Inheritance hierarchies
```

### 2. System Design

```
✅ DO:
- One primary behavior per system
- Only iterate over entities you need
- Use signatures effectively
- Keep systems independent

❌ DON'T:
- Direct communication between systems
- Creating/destroying entities during iteration
- Assuming specific system order
- Systems that depend on component order
```

### 3. Entity Prefabs

```cpp
// ✅ Good: Reusable factory
Entity CreateEnemy(EnemyType type, float x, float y) {
    Entity enemy = coordinator.CreateEntity();
    coordinator.AddComponent(enemy, Position{x, y});
    // ... add common components
    
    if (type == EnemyType::Shooter) {
        coordinator.AddComponent(enemy, Weapon{...});
    }
    
    return enemy;
}

// ❌ Bad: Manual creation in multiple places
Entity enemy1 = coordinator.CreateEntity();
coordinator.AddComponent(enemy1, Position{...});
// ... repeat 50 times
```

### 4. Performance Optimization

```cpp
// ✅ DO: Cache component references in tight loops
for (auto entity : mEntities) {
    auto& pos = coordinator.GetComponent<Position>(entity);
    auto& vel = coordinator.GetComponent<Velocity>(entity);
    
    // Use references multiple times
    pos.x += vel.x;
    pos.y += vel.y;
}

// ❌ DON'T: Retrieve components multiple times
for (auto entity : mEntities) {
    coordinator.GetComponent<Position>(entity).x += 
        coordinator.GetComponent<Velocity>(entity).x;
    // Multiple lookups = slower
}
```

## Performance Analysis

### Time Complexity

| Operation | Complexity |
|-----------|-----------|
| Create Entity | O(1) |
| Destroy Entity | O(1) |
| Add Component | O(1) amortized |
| Remove Component | O(1) |
| Get Component | O(1) |
| Has Component | O(1) |
| System Iteration | O(n) where n = entities with signature |

### Space Complexity

| Data Structure | Space |
|---|---|
| Component Arrays | O(E × C) where E = entities, C = components |
| Entity Signatures | O(E) |
| System Entities | O(E) total across all systems |

### Memory Layout

```
Component Array (Position):
[Position0][Position1][Position2]...[PositionN]
|←─────── Cache Line ────────→|

Benefits:
- Excellent cache locality
- SIMD-friendly memory layout
- Sequential access patterns
```

### Optimization Opportunities

1. **System Parallelization**
   - Systems operating on different entities can run in parallel
   - Currently single-threaded

2. **System Ordering**
   - Order systems to minimize cache misses
   - CPU prefetcher-friendly access patterns

3. **Component Pooling**
   - Pre-allocate components to avoid allocations
   - Reduce fragmentation

4. **Entity Pooling**
   - Reuse entity IDs instead of creating new ones
   - Avoid destruction/creation overhead

---

## Conclusion

ECS provides a powerful, flexible architecture for game development:
- ✅ High performance through data-oriented design
- ✅ Modularity through composition
- ✅ Extensibility without modification
- ✅ Cache efficiency through array storage

Master these concepts and you'll have a solid foundation for game development!

---

For practical implementation examples, see [Engine Module - Detailed Architecture](engine-detailed.md).
