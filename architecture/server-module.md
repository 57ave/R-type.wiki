# Server Module - Architecture

This document describes the Server module, which handles the server-side implementation of the R-Type multiplayer game.

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Client Management](#client-management)
4. [Authoritative Game State](#authoritative-game-state)
5. [State Broadcasting](#state-broadcasting)
6. [Input Processing](#input-processing)
7. [Rule Enforcement](#rule-enforcement)
8. [Performance Optimization](#performance-optimization)

## Overview

The Server module is responsible for:
- Accepting client connections
- Maintaining the authoritative game state
- Processing player inputs
- Broadcasting state updates to all clients
- Enforcing game rules and preventing cheating
- Managing game progression and difficulty

The server is the **source of truth** for all game state. Clients only send input and receive state updates.

## Architecture

### Component Diagram

```
┌──────────────────────────────────────────────┐
│         Game Server                          │
├──────────────────────────────────────────────┤
│                                              │
│  ┌───────────────────────────────────────┐  │
│  │ Network Layer                         │  │
│  ├─────────────┬──────────────────────────┤  │
│  │ NetworkServer│ Client Session Manager   │  │
│  └─────────────┴──────────────────────────┘  │
│              │                                │
│              ▼                                │
│  ┌───────────────────────────────────────┐  │
│  │ Input Processing                      │  │
│  │ - Receive CLIENT_INPUT packets        │  │
│  │ - Validate and queue for processing   │  │
│  └───────────────────────────────────────┘  │
│              │                                │
│              ▼                                │
│  ┌───────────────────────────────────────┐  │
│  │ Game Simulation                       │  │
│  │ - Update game state (ECS)             │  │
│  │ - Process all systems                 │  │
│  │ - Advance game tick                   │  │
│  └───────────────────────────────────────┘  │
│              │                                │
│              ▼                                │
│  ┌───────────────────────────────────────┐  │
│  │ State Broadcasting                    │  │
│  │ - Send WORLD_SNAPSHOT to all clients  │  │
│  │ - Send entity updates                 │  │
│  └───────────────────────────────────────┘  │
│                                              │
└──────────────────────────────────────────────┘
```

### Server Loop

```
while (Running) {
    // 1. Accept new connections
    ProcessNewConnections();
    
    // 2. Receive input from all clients
    ReceiveClientInputs();
    
    // 3. Validate inputs
    ValidateInputs();
    
    // 4. Apply inputs to game state
    ApplyInputsToECS();
    
    // 5. Run all game systems (physics, AI, etc.)
    UpdateGameSystems(deltaTime);
    
    // 6. Broadcast updated state to clients
    BroadcastWorldSnapshot();
    
    // 7. Handle client disconnections
    ProcessDisconnections();
    
    // 8. Frame timing
    WaitForNextTick();
}
```

## Client Management

### Client Session

```cpp
struct ClientSession {
    uint32_t playerId;
    std::string address;
    uint16_t port;
    
    // Connection state
    bool connected;
    float lastMessageTime;
    int missedPings;
    
    // Player entity reference
    Entity playerEntity;
    
    // Input queue
    std::queue<ClientInput> inputQueue;
    
    // Network statistics
    int packetsReceived;
    int packetsSent;
    float averagePing;
};
```

### Connection Lifecycle

```
1. New Connection Request
   └─ Receive CLIENT_HELLO packet
   
2. Validation
   ├─ Check max players
   ├─ Validate protocol version
   └─ Create ClientSession
   
3. Initialization
   ├─ Create player entity in game
   ├─ Send SERVER_WELCOME
   ├─ Send current game state
   └─ Notify other clients
   
4. Active Session
   ├─ Receive CLIENT_INPUT regularly
   ├─ Receive CLIENT_PING
   └─ Monitor connection health
   
5. Disconnection
   ├─ Detect timeout (no message for 30s)
   ├─ Receive CLIENT_DISCONNECT
   ├─ Remove player from game
   ├─ Send entity destruction to others
   └─ Cleanup session
```

### Server Methods

```cpp
class NetworkServer {
public:
    // Start listening for connections
    bool Start(const std::string& bindAddress, uint16_t port, int maxClients);
    
    // Accept new client connections
    std::vector<ClientSession> AcceptConnections();
    
    // Receive packets from all clients
    void ReceivePackets();
    
    // Send packet to specific client
    void SendPacketToClient(uint32_t playerId, const NetworkPacket& packet);
    
    // Broadcast packet to all clients
    void BroadcastPacket(const NetworkPacket& packet);
    
    // Disconnect client
    void DisconnectClient(uint32_t playerId, DisconnectReason reason);
    
    // Shutdown server
    void Shutdown();
};
```

## Authoritative Game State

### Server-Side ECS

The server maintains a complete ECS world:

```cpp
class GameServer {
private:
    ECS::Coordinator coordinator;
    std::map<uint32_t, ClientSession> clients;
    std::map<uint32_t, Entity> playerEntities;  // Map playerId → Entity
};
```

### Entity Ownership

```
Server Side:
┌─────────────────────────────────────┐
│ ECS World (Authoritative)           │
├─────────────────────────────────────┤
│ Player 1 Entity                     │
├─────────────────────────────────────┤
│ Player 2 Entity                     │
├─────────────────────────────────────┤
│ Enemy Entities (AI-controlled)      │
├─────────────────────────────────────┤
│ Projectiles                         │
├─────────────────────────────────────┤
│ Power-ups                           │
└─────────────────────────────────────┘
     │
     │ WORLD_SNAPSHOT
     │ (Every 100ms)
     ▼
┌─────────────────────────────────────┐
│ Client 1                            │
│ - Knows about all entities          │
│ - Interpolates positions            │
│ - Can predict movement              │
└─────────────────────────────────────┘
```

### State Consistency

**Rule**: The server is always right. If there's a conflict, server state wins.

```cpp
void ProcessClientInput(uint32_t playerId, const ClientInput& input) {
    // Get player entity
    Entity playerEntity = playerEntities[playerId];
    
    // Validate input
    if (!IsValidInput(input)) {
        LOG_WARNING("Received invalid input from player " + playerId);
        return;
    }
    
    // Apply input to game state
    auto& velocity = coordinator.GetComponent<Velocity>(playerEntity);
    
    if (input.inputMask & INPUT_MOVE_LEFT)  velocity.x = -MAX_SPEED;
    if (input.inputMask & INPUT_MOVE_RIGHT) velocity.x = MAX_SPEED;
    if (input.inputMask & INPUT_MOVE_UP)    velocity.y = -MAX_SPEED;
    if (input.inputMask & INPUT_MOVE_DOWN)  velocity.y = MAX_SPEED;
    if (input.inputMask & INPUT_FIRE) {
        FireWeapon(playerEntity);
    }
}
```

## State Broadcasting

### Snapshot Transmission

**Frequency**: Every 100ms (10 updates per second)
- This is 10 packets/second × 100+ players in a massive match = manageable bandwidth
- Clients interpolate between updates for smooth motion

**Packet Structure**:

```cpp
struct WorldSnapshot {
    uint32_t tick;              // Incrementing tick number
    uint32_t timestamp;         // Server time in milliseconds
    uint16_t entityCount;       // Number of entities to follow
    // EntityData[] array follows...
};

struct EntityData {
    uint32_t networkId;         // Unique entity identifier
    uint8_t entityType;         // PLAYER, ENEMY, PROJECTILE, etc.
    uint16_t x, y;              // Position (quantized)
    int8_t vx, vy;              // Velocity (quantized)
    
    // Optional component data (conditionally included)
    // Health (if damaged)
    // Animation state
    // etc.
};
```

### Differential Updates

Instead of sending full state every frame, only send changes:

```cpp
struct DeltaSnapshot {
    uint32_t tick;
    uint16_t updateCount;
    // Only includes changed entities
};
```

### Broadcasting Code

```cpp
void GameServer::Update(float dt) {
    static float snapshotTimer = 0;
    const float SNAPSHOT_INTERVAL = 0.1f;  // 100ms
    
    snapshotTimer += dt;
    if (snapshotTimer >= SNAPSHOT_INTERVAL) {
        snapshotTimer = 0;
        BroadcastWorldSnapshot();
    }
}

void GameServer::BroadcastWorldSnapshot() {
    WorldSnapshot snapshot;
    snapshot.tick = currentTick++;
    snapshot.timestamp = GetServerTimeMS();
    
    // Serialize all entities
    std::vector<EntityData> entities;
    for (auto entity : allEntities) {
        EntityData data = SerializeEntity(entity);
        entities.push_back(data);
    }
    
    snapshot.entityCount = entities.size();
    
    // Send to all connected clients
    networkServer.BroadcastPacket(snapshot);
}
```

## Input Processing

### Input Queue

Inputs are queued and processed in order:

```cpp
std::queue<InputEvent> inputQueue;

// Receive thread adds to queue
void ReceiveInputs() {
    NetworkPacket packet;
    while (networkServer.ReceivePacket(packet)) {
        InputEvent event;
        event.playerId = packet.playerId;
        event.input = static_cast<ClientInput&>(packet);
        inputQueue.push(event);
    }
}

// Main thread processes queue
void ProcessInputQueue() {
    while (!inputQueue.empty()) {
        InputEvent event = inputQueue.front();
        inputQueue.pop();
        
        ProcessClientInput(event.playerId, event.input);
    }
}
```

### Input Validation

```cpp
bool ValidateClientInput(uint32_t playerId, const ClientInput& input) {
    // Check player is connected
    if (clients.find(playerId) == clients.end()) {
        return false;
    }
    
    // Check input makes sense
    // E.g., can't move in opposite directions simultaneously
    int moveX = 0;
    if (input.inputMask & INPUT_MOVE_LEFT)  moveX--;
    if (input.inputMask & INPUT_MOVE_RIGHT) moveX++;
    
    if (moveX != 0 && moveX != 1 && moveX != -1) {
        return false;  // Invalid movement
    }
    
    // Check fire rate isn't exceeded
    auto& weapon = coordinator.GetComponent<Weapon>(playerEntities[playerId]);
    if (input.inputMask & INPUT_FIRE && weapon.cooldownTimer > 0) {
        return false;  // Can't fire yet
    }
    
    return true;
}
```

## Rule Enforcement

### Anti-Cheat

```cpp
class AnticheatSystem : public ECS::System {
    void Update(float dt) override {
        for (auto entity : mEntities) {
            auto& pos = coordinator.GetComponent<Position>(entity);
            auto& health = coordinator.GetComponent<Health>(entity);
            
            // Check position is within game bounds
            if (pos.x < 0 || pos.x > GAME_WIDTH || 
                pos.y < 0 || pos.y > GAME_HEIGHT) {
                LOG_WARNING("Player position out of bounds");
                // Teleport back or disconnect
            }
            
            // Check health is valid
            if (health.current < 0 || health.current > health.max) {
                LOG_WARNING("Invalid health detected");
                health.current = Clamp(health.current, 0, health.max);
            }
            
            // Check movement speed isn't excessive
            auto& vel = coordinator.GetComponent<Velocity>(entity);
            float speed = std::sqrt(vel.x * vel.x + vel.y * vel.y);
            if (speed > MAX_PLAYER_SPEED * 1.5f) {
                LOG_WARNING("Player moving too fast");
                vel = {0, 0};  // Stop movement
            }
        }
    }
};
```

### Collision Authority

Collisions are resolved on server:

```cpp
class ServerCollisionSystem : public ECS::System {
    void Update(float dt) override {
        // Detect all collisions
        // Apply damage
        // Spawn explosions
        // All authoritative - clients can't dispute this
        
        for (auto projectile : projectiles) {
            for (auto enemy : enemies) {
                if (Collision(projectile, enemy)) {
                    DamageEnemy(enemy, projectile);
                    DestroyProjectile(projectile);
                    // Broadcast to all clients
                }
            }
        }
    }
};
```

## Performance Optimization

### Tick Rate vs Snapshot Rate

```
Server Loop Tick Rate: 60 Hz (16.6ms per tick)
├─ Process inputs
├─ Update physics
├─ Run AI
└─ Check collisions

Snapshot Broadcast Rate: 10 Hz (100ms per snapshot)
└─ Send world state to clients
   └─ Clients interpolate between snapshots
```

This allows high-frequency game simulation while keeping bandwidth reasonable.

### Entity Interest Management

For large numbers of players, don't send all entities to all clients:

```cpp
void BroadcastWorldSnapshot(uint32_t clientId) {
    Entity clientPlayer = playerEntities[clientId];
    auto& clientPos = coordinator.GetComponent<Position>(clientPlayer);
    
    // Only send entities within visibility range
    const float VISIBILITY_RANGE = 1000.0f;
    
    for (auto entity : allEntities) {
        auto& pos = coordinator.GetComponent<Position>(entity);
        
        float distance = Distance(clientPos, pos);
        if (distance > VISIBILITY_RANGE) {
            continue;  // Don't send this entity to this client
        }
        
        SendEntityToClient(entity, clientId);
    }
}
```

### Network Bandwidth

**Typical packet sizes**:
- CLIENT_INPUT: ~10 bytes
- WORLD_SNAPSHOT (100 entities): ~5KB
- ENTITY_SPAWN: ~100 bytes
- ENTITY_DESTROY: ~10 bytes

**For 100 players, 100 entities per snapshot**:
- Input received: 100 clients × 10 bytes × 60/sec = 60 KB/s upstream
- Snapshots sent: 100 clients × 5 KB × 10/sec = 5 MB/s downstream (very high!)
- With interest management: ~500 KB/s downstream (much better)

---

## Key Takeaways

The Server module provides:
- ✅ Authoritative game state management
- ✅ Scalable client connection handling
- ✅ Efficient state broadcasting
- ✅ Anti-cheat measures
- ✅ High-performance simulation

For more details on networking, see [Networking Overview](../networking/overview.md) and [Synchronization](../networking/synchronization.md).
