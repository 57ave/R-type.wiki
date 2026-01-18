# Client Module - Architecture

This document describes the Client module, which handles the client-side implementation of the R-Type multiplayer game.

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Connection Management](#connection-management)
4. [Input Handling](#input-handling)
5. [State Synchronization](#state-synchronization)
6. [Rendering](#rendering)
7. [Error Handling](#error-handling)

## Overview

The Client module is responsible for:
- Connecting to the multiplayer server
- Sending player input to the server
- Receiving and applying game state updates
- Rendering the game world for the player
- Managing client-side prediction and interpolation

## Architecture

### Component Diagram

```
┌─────────────────────────────────────────────┐
│         Client Application                  │
├─────────────────────────────────────────────┤
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │ Network Layer                       │   │
│  ├──────────────┬──────────────────────┤   │
│  │ NetworkClient│ Packet Serialization │   │
│  └──────────────┴──────────────────────┘   │
│              │                              │
│              ▼                              │
│  ┌─────────────────────────────────────┐   │
│  │ Input Processing                    │   │
│  │ - Capture keyboard input            │   │
│  │ - Send to server                    │   │
│  └─────────────────────────────────────┘   │
│              │                              │
│              ▼                              │
│  ┌─────────────────────────────────────┐   │
│  │ Game State Management               │   │
│  │ - Receive entity updates            │   │
│  │ - Update local ECS                  │   │
│  │ - Interpolate positions             │   │
│  └─────────────────────────────────────┘   │
│              │                              │
│              ▼                              │
│  ┌─────────────────────────────────────┐   │
│  │ Rendering                           │   │
│  │ - Draw game entities                │   │
│  │ - UI and HUD                        │   │
│  └─────────────────────────────────────┘   │
│                                             │
└─────────────────────────────────────────────┘
```

### Data Flow

```
Player Input
    ↓
[InputSystem captures keyboard]
    ↓
[Client sends ClientInput packet]
    ↓
[Server processes input]
    ↓
[Server sends WorldSnapshot]
    ↓
[Client receives packet]
    ↓
[EntitySpawn/EntityUpdate/EntityDestroy processed]
    ↓
[Local ECS updated]
    ↓
[RenderSystem draws updated state]
    ↓
Frame Rendered
```

## Connection Management

### Network Client

Located in `engine/include/network/NetworkClient.hpp`:

**Responsibilities**:
- Establish UDP connection to server
- Send and receive packets
- Handle connection timeouts
- Manage reconnection logic

**Key Methods**:
```cpp
class NetworkClient {
public:
    // Connect to server
    bool Connect(const std::string& serverIP, uint16_t port);
    
    // Disconnect gracefully
    void Disconnect();
    
    // Send packet to server
    void SendPacket(const NetworkPacket& packet);
    
    // Receive packet from server
    bool ReceivePacket(NetworkPacket& packet);
    
    // Check connection status
    bool IsConnected() const;
    
    // Handle timeout/ping
    void Update(float dt);
};
```

### Connection Lifecycle

```
1. Initialization
   └─ Create NetworkClient instance

2. Connection
   ├─ Connect to server (IP, port)
   ├─ Send CLIENT_HELLO packet
   └─ Wait for SERVER_WELCOME

3. Handshake Complete
   ├─ Receive initial game state
   ├─ Initialize local ECS
   └─ Start gameplay loop

4. Active Session
   ├─ Send CLIENT_INPUT every frame
   ├─ Receive WORLD_SNAPSHOT regularly
   ├─ Process entity updates
   └─ Render frame

5. Disconnection
   ├─ Send CLIENT_DISCONNECT
   ├─ Close socket
   └─ Clean up resources

6. Shutdown
   └─ Cleanup and exit
```

## Input Handling

### Input Capture

```cpp
class ClientInputSystem : public ECS::System {
    void Update(float dt) override {
        // Get player input
        InputState input = InputManager::GetCurrentInput();
        
        // Create ClientInput packet
        ClientInput clientInput;
        clientInput.playerId = localPlayerID;
        clientInput.inputMask = EncodeInput(input);
        
        // Send to server
        networkClient.SendPacket(clientInput);
    }
    
private:
    uint8_t EncodeInput(const InputState& input) {
        uint8_t mask = 0;
        if (input.moveLeft)  mask |= 0x01;
        if (input.moveRight) mask |= 0x02;
        if (input.moveUp)    mask |= 0x04;
        if (input.moveDown)  mask |= 0x08;
        if (input.fire)      mask |= 0x10;
        return mask;
    }
};
```

### Input Encoding

```
Bit 0: Move Left
Bit 1: Move Right
Bit 2: Move Up
Bit 3: Move Down
Bit 4: Fire
Bits 5-7: Reserved
```

### Send Rate

- **Frequency**: Every frame (typically 60 times per second)
- **Optimization**: Only send if input changed
- **Network Usage**: ~5 bytes per update

## State Synchronization

### Packet Types

**CLIENT_INPUT** (Client → Server)
```cpp
struct ClientInput {
    uint8_t playerId;
    uint8_t inputMask;
};
```

**WORLD_SNAPSHOT** (Server → Client)
```cpp
struct WorldSnapshot {
    uint32_t tick;              // Server tick
    uint32_t timestamp;         // Server time
    uint16_t entityCount;       // Number of entities
    // Followed by entity data
};
```

**ENTITY_SPAWN** (Server → Client)
```cpp
struct EntitySpawn {
    uint32_t networkId;
    uint8_t entityType;
    uint16_t x, y;
    // Component data...
};
```

**ENTITY_DESTROY** (Server → Client)
```cpp
struct EntityDestroy {
    uint32_t networkId;
};
```

### State Update Processing

```cpp
class NetworkReceiveSystem : public ECS::System {
    void Update(float dt) override {
        NetworkPacket packet;
        
        while (networkClient.ReceivePacket(packet)) {
            switch (packet.type) {
                case PacketType::WORLD_SNAPSHOT:
                    ProcessSnapshot(static_cast<WorldSnapshot&>(packet));
                    break;
                    
                case PacketType::ENTITY_SPAWN:
                    ProcessEntitySpawn(static_cast<EntitySpawn&>(packet));
                    break;
                    
                case PacketType::ENTITY_DESTROY:
                    ProcessEntityDestroy(static_cast<EntityDestroy&>(packet));
                    break;
                    
                case PacketType::SERVER_PING_REPLY:
                    UpdatePing(static_cast<ServerPingReply&>(packet));
                    break;
            }
        }
    }
    
private:
    void ProcessSnapshot(const WorldSnapshot& snapshot) {
        // Update all entities with new state
        for (size_t i = 0; i < snapshot.entityCount; ++i) {
            // Deserialize entity data
            // Update positions, velocities, health, etc.
            // Handle interpolation
        }
    }
};
```

### Interpolation

Client-side interpolation smooths entity movement between server updates:

```cpp
struct InterpolationData {
    Position lastPosition;
    Position currentPosition;
    Position targetPosition;
    float interpolationFactor;  // 0.0 to 1.0
};

// Update interpolation factor
float alpha = (Time::Now() - snapshotTime) / snapshotInterval;
interpolationData.interpolationFactor = Clamp(alpha, 0.0f, 1.0f);

// Interpolated position
Position interpolatedPos = Lerp(
    interpolationData.lastPosition,
    interpolationData.currentPosition,
    interpolationData.interpolationFactor
);
```

## Rendering

### Render Pipeline

```cpp
class ClientRenderSystem : public ECS::System {
    void Update(float dt) override {
        // Clear screen
        renderer.Clear();
        
        // For each entity with Sprite and Position
        for (auto entity : mEntities) {
            auto& pos = coordinator.GetComponent<Position>(entity);
            auto& sprite = coordinator.GetComponent<Sprite>(entity);
            
            // Apply interpolation if available
            if (coordinator.HasComponent<InterpolationData>(entity)) {
                pos = GetInterpolatedPosition(entity);
            }
            
            // Draw sprite at position
            renderer.DrawSprite(sprite, pos);
        }
        
        // Draw HUD (player health, score, etc.)
        DrawHUD();
        
        // Present frame
        renderer.Present();
    }
    
private:
    void DrawHUD() {
        // Draw player health
        // Draw score
        // Draw stage/wave info
        // Draw ping/connection status
    }
};
```

### UI Elements

```
┌─────────────────────────────────────┐
│  Health: ██████░░░░  100/150       │
│  Score: 12345                       │
│  Stage: 1  Wave: 3                  │
│  Ping: 45ms  Players: 2/4           │
│                                     │
│         [Game Viewport]             │
│                                     │
│  Paused [P]  Options [O]            │
└─────────────────────────────────────┘
```

## Error Handling

### Connection Errors

```cpp
class NetworkErrorHandler {
    void HandleDisconnection() {
        switch (disconnectReason) {
            case DisconnectReason::Timeout:
                ShowMessage("Connection lost. Reconnecting...");
                AttemptReconnect();
                break;
                
            case DisconnectReason::ServerShutdown:
                ShowMessage("Server is shutting down.");
                ReturnToMainMenu();
                break;
                
            case DisconnectReason::KickedByServer:
                ShowMessage("You were kicked from the server.");
                ReturnToMainMenu();
                break;
        }
    }
    
    void AttemptReconnect() {
        // Exponential backoff: 1s, 2s, 4s, 8s, max 30s
        float backoffTime = min(pow(2, reconnectAttempts), 30.0f);
        
        if (reconnectAttempts++ < 5) {
            // Schedule reconnection
            scheduler.ScheduleIn(backoffTime, [this]() {
                if (networkClient.Connect(serverIP, serverPort)) {
                    reconnectAttempts = 0;
                } else {
                    AttemptReconnect();
                }
            });
        } else {
            ShowMessage("Failed to reconnect. Returning to menu...");
            ReturnToMainMenu();
        }
    }
};
```

### Packet Validation

```cpp
bool ValidatePacket(const NetworkPacket& packet) {
    // Check packet size
    if (packet.size < MINIMUM_PACKET_SIZE) {
        return false;
    }
    
    // Check packet type is valid
    if (!IsValidPacketType(packet.type)) {
        return false;
    }
    
    // Check checksum (if implemented)
    if (!VerifyChecksum(packet)) {
        return false;
    }
    
    return true;
}
```

---

## Key Takeaways

The Client module provides:
- ✅ Reliable connection management
- ✅ Efficient input transmission
- ✅ Smooth state synchronization
- ✅ Client-side interpolation
- ✅ Robust error handling

For more details on networking, see [Networking Overview](../networking/overview.md) and [Protocol Specification](../networking/protocol.md).
