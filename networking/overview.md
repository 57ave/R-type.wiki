# Networking Overview

This document provides an overview of the networking architecture in R-Type, covering client-server communication, packet structure, and synchronization strategies.

## Table of Contents

1. [Architecture](#architecture)
2. [Communication Model](#communication-model)
3. [Transport Protocol](#transport-protocol)
4. [Packet System](#packet-system)
5. [Latency Handling](#latency-handling)
6. [Bandwidth Optimization](#bandwidth-optimization)

## Quick Reference

For detailed implementation documentation:
- **[Client Module Architecture](../architecture/client-module.md)** - Client-side networking implementation
- **[Server Module Architecture](../architecture/server-module.md)** - Server-side implementation
- **[Network Protocol](protocol.md)** - Detailed packet specifications

## Architecture

### Client-Server Model

R-Type uses a **dedicated server architecture**:

```
┌─────────────┐         Network         ┌─────────────┐
│   Client 1  │◄───────────────────────►│             │
└─────────────┘                         │             │
                                        │   Server    │
┌─────────────┐                         │             │
│   Client 2  │◄───────────────────────►│             │
└─────────────┘                         └─────────────┘

┌─────────────┐
│   Client N  │◄───────────────────────►
└─────────────┘
```

**Characteristics**:
- Server is the **authority** on all game state
- Clients send input, receive updates
- All game logic runs on server
- Clients only render received state
- Prevents most forms of cheating

### Information Flow

```
Client Side              Network              Server Side
───────────────         ───────              ────────────

Input Events    ──────────────────────►   Input Processing
   (Keyboard)                               Input Validation
                                           Game Simulation
                                             Physics
                                             AI
                                             Collisions
                                           State Updates
                                         
                        ◄─────────────────── Game State
                       (World Snapshot)      (Entities,
                                            Positions,
                                            Health, etc.)
                                            
Render Frame
```

## Communication Model

### Request-Response vs. State Synchronization

R-Type uses **state synchronization** rather than request-response:

```
❌ Request-Response (not used)
Client: "What's the game state?"
Server: "Here's everything..."
(Inefficient, high latency)

✅ State Synchronization (used)
Server: "Here are the updates since last frame..."
Client: "Here's my input..."
(Efficient, lower latency)
```

### Tick-Based Synchronization

**Server Tick**: 60 Hz (16.6ms per tick)
- Game simulation runs every tick
- All physics updates calculated
- Collisions resolved
- AI updated

**Broadcast Tick**: 10 Hz (100ms per broadcast)
- World state snapshot created
- Sent to all connected clients
- Clients interpolate between broadcasts

```
Server Simulation:     |  |  |  |  |  |  |  |  |  |  |
                       60 fps

Snapshot Broadcast:    |———————|———————|———————|———————|
                       10 fps (every 6 ticks)

Client Interpolation:  ◀─────►◀─────►◀─────►◀─────►
                       Smooth motion between updates
```

## Transport Protocol

### UDP vs TCP

**Why UDP?**
- Lower latency (no handshake, retransmission)
- No head-of-line blocking
- Suitable for real-time games
- Can drop old packets (newer ones supersede)

**Trade-off**: Packet loss is acceptable
- Old position updates can be discarded
- Recent update is more important than old one
- Critical state can use acknowledgment if needed

### Port Configuration

```
Server Listen:    0.0.0.0:4242    (All interfaces, port 4242)
Client Connect:   <server_ip>:4242
```

### Connection Establishment

```
Client                                Server
  │                                      │
  ├─────── CLIENT_HELLO ──────────────►  │
  │  (Protocol version, player name)     │
  │                                      │
  │  ◄────── SERVER_WELCOME ────────────┤
  │  (Player ID, game state)             │
  │                                      │
  ├───► Ready to play                    │
  │                                      │
  ├─────── CLIENT_INPUT ──────────────►  │
  │  (Every frame)                       │
  │                                      │
  │  ◄──── WORLD_SNAPSHOT ──────────────┤
  │  (Every 100ms)                       │
  │                                      │
```

## Packet System

### Packet Structure

All packets follow this structure:

```
┌──────────────┬──────────────┬────────────────┐
│   Header     │   Payload    │  Checksum      │
├──────────────┼──────────────┼────────────────┤
│ Type (2B)    │ Payload Data │ CRC32 (4B)     │
│ Length (2B)  │ (Variable)   │                │
│ (4B total)   │              │                │
└──────────────┴──────────────┴────────────────┘
```

### Packet Types

Located in `engine/include/network/RTypeProtocol.hpp`:

**Client → Server**:
- `CLIENT_HELLO` (0x01): Initial connection
- `CLIENT_INPUT` (0x02): Player input
- `CLIENT_PING` (0x03): Connection keep-alive
- `CLIENT_DISCONNECT` (0x04): Graceful disconnect

**Server → Client**:
- `SERVER_WELCOME` (0x10): Connection accepted
- `WORLD_SNAPSHOT` (0x11): Game state update
- `ENTITY_SPAWN` (0x12): New entity appeared
- `ENTITY_DESTROY` (0x13): Entity removed
- `PLAYER_DIED` (0x14): Notification
- `SERVER_PING_REPLY` (0x15): Response to ping
- `CLIENT_LEFT` (0x16): Another client disconnected

### Serialization

```cpp
// Example: ClientInput serialization
struct ClientInput {
    uint8_t playerId;
    uint8_t inputMask;
    
    std::vector<char> serialize() const {
        std::vector<char> buffer(sizeof(*this));
        std::memcpy(buffer.data(), this, sizeof(*this));
        return buffer;
    }
    
    static ClientInput deserialize(const char* data) {
        ClientInput input;
        std::memcpy(&input, data, sizeof(input));
        return input;
    }
};
```

## Latency Handling

### Network Latency Impact

```
Ideal case (0ms latency):
- Player presses key → Immediately appears in game

Real case (50ms latency):
- Player presses key at t=0
- Packet arrives at server at t=50ms
- Server processes at t=50ms
- Response reaches client at t=100ms
- Player sees result at t=100ms
```

### Client-Side Prediction

Clients predict player movement before server confirmation:

```cpp
// Local simulation (instant)
position.x += velocity.x * dt;

// Wait for server confirmation (100ms later)
// If mismatch, smoothly correct over 200ms
```

### Server-Side Lag Compensation

Server checks where player was aiming when they fired, not where target is now:

```
Player A fires at Player B
├─ Player A fires at t=0
├─ Packet reaches server at t=50ms
├─ Server checks: "Where was B at t=0?"
├─ Resolves hit against historical position
└─ Fair to both players
```

## Bandwidth Optimization

### Input Compression

```
Input as bitmask (efficient):
  1 byte per input per 60fps = 60 bytes/sec per client

vs.

Input as separate fields (inefficient):
  4 bytes per input per 60fps = 240 bytes/sec per client
```

### Position Quantization

```cpp
// Floating point positions are expensive
Position: (120.456f, 75.234f)  // 8 bytes

// Quantized positions save bandwidth
uint16_t x = 120;              // 2 bytes (0-1023)
uint16_t y = 75;               // 2 bytes (0-767)

// Trade precision for bandwidth (acceptable for game)
// Can still interpolate smoothly on client
```

### Differential Updates

Only send what changed:

```
Full Snapshot: 5KB (all 100 entities)
Differential:  200 bytes (only 5 entities changed)

Sends full snapshot once every 10 frames
Sends differential updates other frames
Average: ~500 bytes per update instead of 5KB
```

### Interest Management

Only send entities relevant to player:

```cpp
// Send only entities within visibility range
const float VISIBILITY = 1000 pixels;

for (auto entity : allEntities) {
    float distance = Distance(player, entity);
    if (distance > VISIBILITY) {
        continue;  // Don't send
    }
}
```

---

## Conclusion

R-Type's networking provides:
- ✅ Low-latency UDP communication
- ✅ Efficient state synchronization
- ✅ Bandwidth optimization
- ✅ Scalable client-server model
- ✅ Lag compensation and prediction

For protocol details, see [Protocol Specification](protocol.md).  
For synchronization strategies, see [Synchronization](synchronization.md).
