# Network Protocol Specification

This document specifies the R-Type network protocol in detail.

## Table of Contents

1. [Protocol Overview](#protocol-overview)
2. [Packet Format](#packet-format)
3. [Packet Types](#packet-types)
4. [Serialization](#serialization)
5. [Examples](#examples)

## Protocol Overview

### Key Parameters

| Parameter | Value | Note |
|-----------|-------|------|
| **Transport** | UDP | Low latency |
| **Default Port** | 4242 | Configurable |
| **Packet Size** | ~512 bytes | Conservative limit |
| **Tick Rate** | 60 Hz | Server simulation |
| **Snapshot Rate** | 10 Hz | Broadcasting frequency |
| **Timeout** | 30s | Client inactivity |

### Protocol Version

```
Current Version: 1.0
Backwards Compatible: No
Protocol Magic: 0x52545950 ("RTYP")
```

## Packet Format

### Header Structure

All packets start with a consistent header:

```
Offset  Size  Field              Type
──────  ────  ─────              ────
0       4     Magic              uint32_t (0x52545950)
4       2     Version            uint16_t (0x0100 = v1.0)
6       2     PacketType         uint16_t
8       2     PayloadLength      uint16_t (bytes of payload)
10      4     Timestamp          uint32_t (server ms)
14      4     Checksum           uint32_t (CRC32)
                                ────────
Total Header Size: 18 bytes
```

### Example: Basic Packet Layout

```
┌─────────────────┬─────────────┬─────────────────┐
│  Header (18B)   │ Payload     │ Checksum (4B)   │
├─────────────────┼─────────────┼─────────────────┤
│ Magic (4)       │             │                 │
│ Version (2)     │ Varies      │ CRC32           │
│ Type (2)        │             │                 │
│ Length (2)      │             │                 │
│ Timestamp (4)   │             │                 │
│ Checksum (4)    │             │                 │
└─────────────────┴─────────────┴─────────────────┘
```

## Packet Types

All packet types are defined in `engine/include/network/RTypeProtocol.hpp`:

```cpp
enum class GamePacketType : uint16_t {
    // Client → Server
    CLIENT_HELLO = 0x01,
    CLIENT_INPUT = 0x02,
    CLIENT_PING = 0x03,
    CLIENT_DISCONNECT = 0x04,
    
    // Server → Client
    SERVER_WELCOME = 0x10,
    WORLD_SNAPSHOT = 0x11,
    ENTITY_SPAWN = 0x12,
    ENTITY_DESTROY = 0x13,
    PLAYER_DIED = 0x14,
    SERVER_PING_REPLY = 0x15,
    CLIENT_LEFT = 0x16
};
```

### CLIENT_HELLO (0x01)

Sent by client to initiate connection.

```cpp
struct ClientHello {
    uint16_t protocolVersion;       // 0x0100
    uint8_t clientVersion[4];       // "1.0.0"
    char playerName[32];            // Player name
    uint32_t reserved;              // Future use
};
```

**Size**: 42 bytes  
**Sent**: Once at connection  
**Example**:
```
Player "Alice" connecting with v1.0.0
```

### SERVER_WELCOME (0x10)

Sent by server in response to CLIENT_HELLO.

```cpp
struct ServerWelcome {
    uint32_t playerId;              // Assigned player ID
    uint32_t gameState;             // Current game phase
    uint16_t maxPlayers;            // Server capacity
    uint16_t currentPlayers;        // Players connected
    uint16_t mapWidth;              // Game world width
    uint16_t mapHeight;             // Game world height
    uint32_t serverVersion;         // Server version
};
```

**Size**: 22 bytes  
**Sent**: Once per client connection  
**Example**:
```
Player assigned ID 1001
Server version 1.0.0
Map size 1024x768
10 of 16 players connected
```

### CLIENT_INPUT (0x02)

Sent by client every frame with input.

```cpp
struct ClientInput {
    uint32_t playerId;              // Player ID
    uint32_t sequenceNumber;        // Input sequence (for ordering)
    uint8_t inputMask;              // Input bits
    uint8_t reserved;               // Padding
};
```

**Input Mask Bits**:
```
Bit 0: Move Left
Bit 1: Move Right
Bit 2: Move Up
Bit 3: Move Down
Bit 4: Fire/Shoot
Bit 5: Special Ability
Bits 6-7: Reserved
```

**Size**: 10 bytes  
**Sent**: Every frame (60 Hz)  
**Example**:
```
inputMask = 0x14 (binary: 00010100)
= Move Right (bit 1) + Fire (bit 4)
```

### WORLD_SNAPSHOT (0x11)

Sent by server with current game state.

```cpp
struct WorldSnapshot {
    uint32_t tick;                  // Server tick number
    uint32_t timestamp;             // Server time (ms)
    uint16_t entityCount;           // Number of entities
    uint16_t removedCount;          // Entities to remove
    
    // Followed by:
    // EntityData[] entities (entityCount entries)
    // uint32_t[] removedEntityIds (removedCount entries)
};

struct EntityData {
    uint32_t networkId;             // Unique entity ID
    uint8_t entityType;             // Type (see EntityType enum)
    uint16_t x;                     // Quantized X (0-2047)
    uint16_t y;                     // Quantized Y (0-1535)
    int8_t vx;                      // Quantized velocity X
    int8_t vy;                      // Quantized velocity Y
    uint8_t animation;              // Animation frame
    uint8_t health;                 // Health percentage (0-100)
    uint16_t flags;                 // Entity flags
};
```

**Entity Types**:
```cpp
enum class EntityType : uint8_t {
    ENTITY_PLAYER = 0,
    ENTITY_MONSTER = 1,
    ENTITY_PLAYER_MISSILE = 2,
    ENTITY_MONSTER_MISSILE = 3,
    ENTITY_OBSTACLE = 4,
    ENTITY_POWERUP = 5,
    ENTITY_EFFECT = 6
};
```

**Flags**:
```
Bit 0: Invincible
Bit 1: Damaged
Bit 2: Dead
Bits 3-15: Reserved
```

**Size**: 10 bytes (header) + 12 bytes per entity  
**Sent**: Every 100ms (10 Hz)  
**Example**:
```
Snapshot tick 600
100 entities total
Removed: entity 520, 521
Entity 0: Player at (512, 384) with health 80%
Entity 1: Enemy at (800, 200) moving left
...
```

### ENTITY_SPAWN (0x12)

Sent by server when new entity appears (optimization).

```cpp
struct EntitySpawn {
    uint32_t networkId;
    uint8_t entityType;
    uint16_t x;
    uint16_t y;
    uint8_t team;                   // Team affiliation
    uint32_t templateId;            // Entity template ID
};
```

**Size**: 14 bytes  
**Sent**: As needed  

### ENTITY_DESTROY (0x13)

Sent by server when entity is removed.

```cpp
struct EntityDestroy {
    uint32_t networkId;
    uint8_t reason;                 // Why destroyed
    uint16_t x;                     // Death location
    uint16_t y;
};
```

**Destroy Reasons**:
```
0: Normal removal
1: Defeated/killed
2: Despawned
3: Left game area
```

**Size**: 10 bytes

### CLIENT_PING (0x03)

Sent by client to check connection.

```cpp
struct ClientPing {
    uint32_t clientTimestamp;       // Client's sending time
    uint8_t reserved[4];
};
```

**Size**: 8 bytes  
**Sent**: Every 5 seconds or on demand

### SERVER_PING_REPLY (0x15)

Sent by server in response to ping.

```cpp
struct ServerPingReply {
    uint32_t clientTimestamp;       // Echo client timestamp
    uint32_t serverTimestamp;       // Server time
    uint8_t packetLoss;             // Estimated packet loss %
};
```

**Size**: 12 bytes  
**Allows client to calculate**: Latency = (serverTime - clientTime) / 2

### PLAYER_DIED (0x14)

Notification when a player is defeated.

```cpp
struct PlayerDied {
    uint32_t victimPlayerId;
    uint32_t killerPlayerId;        // 0 if environment/AI
    uint16_t x;
    uint16_t y;
};
```

### CLIENT_DISCONNECT (0x04)

Sent by client when gracefully disconnecting.

```cpp
struct ClientDisconnect {
    uint32_t playerId;
    uint8_t reason;                 // 0=User quit, 1=Game over
    uint8_t reserved[3];
};
```

## Serialization

### Quantization

**Position**: 0-2047 (11 bits)
```
Real: 0.0 to 1024.0 pixels
Quantized: 0 to 2047
Conversion: (position / 1024) * 2047
```

**Velocity**: -127 to 127 (8 bits signed)
```
Real: -256 to 256 pixels/second
Quantized: -128 to 127
Conversion: (velocity / 256) * 127
```

### Checksum (CRC32)

```cpp
uint32_t CalculateCRC32(const uint8_t* data, size_t length) {
    uint32_t crc = 0xFFFFFFFF;
    
    for (size_t i = 0; i < length; ++i) {
        crc = CRC32_TABLE[(crc ^ data[i]) & 0xFF] ^ (crc >> 8);
    }
    
    return crc ^ 0xFFFFFFFF;
}
```

## Examples

### Example 1: Connection Sequence

```
Client                           Server
  │                                │
  ├──────── CLIENT_HELLO ────────►  │
  │ Player: "Alice"                 │
  │ Version: 1.0.0                  │
  │                                 │
  │ ◄─────── SERVER_WELCOME ───────┤
  │ PlayerId: 1001                  │
  │ MapSize: 1024x768               │
  │                                 │
  │ ◄─── WORLD_SNAPSHOT (initial) ──┤
  │ 50 entities in game             │
  │                                 │
```

### Example 2: Gameplay Loop

```
Frame 1 (t=0ms)
Client                           Server
  │ (renders last state)            │
  │                                 │
  ├──────── CLIENT_INPUT ────────►  │
  │ inputMask: 0x06 (move right)    │
  │ sequence: 1                     │
  │                                 │

Frame 2-6 (t=100ms)
  │ (more inputs sent)              │
  │                                 │
  │ ◄─── WORLD_SNAPSHOT ───────────┤
  │ tick: 6                         │
  │ 50 entities with new positions  │
  │ (client interpolates 100ms ago) │
  │                                 │
```

### Example 3: Damage Notification

```
Server detects collision between projectile and enemy

Server broadcasts:
  ├─ ENTITY_DESTROY (projectile)
  ├─ WORLD_SNAPSHOT (enemy health decreased)
  └─ Enemy position updates to all clients

Client receives and renders:
  ├─ Enemy sprite flashes red
  ├─ Explosion effect at collision point
  └─ Health bar decreased
```

---

## Notes on Design

### Why UDP?

- **Latency**: No handshake or acknowledgment delays
- **Bandwidth**: No retransmission of old data
- **Suitability**: Real-time games tolerate packet loss

### Why Quantization?

- **Bandwidth Reduction**: 2 bytes instead of 4-8 per coordinate
- **Acceptable Loss**: Game doesn't need pixel-perfect accuracy
- **Smooth Interpolation**: Clients interpolate smoothly anyway

### Why Snapshots vs. Deltas?

- **Snapshots**: Every 100ms sends all entity data
- **Advantage**: Simpler implementation, easier to debug
- **Optimization Opportunity**: Send only changed entities

### Why CRC32?

- **Detection**: Catches bit-flips from network noise
- **Not Encryption**: Doesn't prevent cheating (needs server validation)
- **Performance**: Fast computation on modern CPUs

---

For implementation details, see [Networking Overview](overview.md) and [Client Module](../architecture/client-module.md).
