# Network Protocol Specification

This document is the **authoritative technical reference** for the R-Type Binary UDP Protocol.
It defines the exact wire format, packet types, and serialization rules used by the engine.

## 1. Packet Structure

All packets begin with a fixed 14-byte header. Multi-byte integers are serialized in **Little-Endian**.

### Header Format

| Offset | Size | Type | Field | Description |
|---|---|---|---|---|
| 0 | 2 | `uint16` | **Magic** | Fixed `0x5254` ("RT"). |
| 2 | 1 | `uint8` | **Version** | Protocol Version (Default: 1). |
| 3 | 1 | `uint8` | **Flags** | Reserved (Bit 0: Compressed). |
| 4 | 2 | `uint16` | **Type** | Packet Type ID (see Section 2). |
| 6 | 4 | `uint32` | **Seq** | Sequence number (monotonic). |
| 10 | 4 | `uint32` | **Timestamp** | Sender timestamp (ms). |

**Total Header Size**: 14 Bytes.
**Payload**: Follows immediately after the header.

---

## 2. Packet Type Registry

ID values are `uint16`.

### Connection & System (0x00 - 0x0F)
| ID | Name | Direction | Payload | Description |
|---|---|---|---|---|
| `0x0001` | **CLIENT_HELLO** | Client -> Server | *Empty* | Initial handshake request. |
| `0x0002` | **CLIENT_INPUT** | Client -> Server | `ClientInput` | Per-frame player input. |
| `0x0003` | **CLIENT_PING** | Client -> Server | *Empty* | Keep-alive / Latency check. |
| `0x0004` | **CLIENT_DISCONNECT** | Client -> Server | *Empty* | Graceful disconnection. |

### Gameplay State (0x10 - 0x1F)
| ID | Name | Direction | Payload | Description |
|---|---|---|---|---|
| `0x0010` | **SERVER_WELCOME** | Server -> Client | `uint8` | Connection accepted. Payload is assigned PlayerID. |
| `0x0011` | **WORLD_SNAPSHOT** | Server -> Client | `Snapshot` | Complete game state update. |
| `0x0012` | **ENTITY_SPAWN** | Server -> Client | `EntityState` | (Optim) New entity created. |
| `0x0013` | **ENTITY_DESTROY** | Server -> Client | `uint32` | Entity ID to remove. |
| `0x0014` | **PLAYER_DIED** | Server -> Client | `PlayerDied` | Notification of player death. |
| `0x0015` | **SERVER_PING_REPLY** | Server -> Client | *Empty* | Pong response. |
| `0x0016` | **CLIENT_LEFT** | Server -> Client | *Empty* | Notification that a remote client disconnected. |

### Room Management (0x20 - 0x3F)
These packets manage the Lobby and Room lifecycle.

**Client Requests (0x20 - 0x2F)**
| ID | Name | Payload | Description |
|---|---|---|---|
| `0x0020` | **CREATE_ROOM** | `CreateRoomPayload` | Request to create a new room. |
| `0x0021` | **JOIN_ROOM** | `JoinRoomPayload` | Request to join a specific room. |
| `0x0022` | **ROOM_LIST** | *Empty* | Request list of all public rooms. |
| `0x0023` | **GAME_START** | *Empty* | Host request to start the game. |
| `0x0024` | **RENAME_ROOM** | `RenameRoomPayload` | Host request to rename room. |

**Server Responses (0x30 - 0x3F)**
| ID | Name | Payload | Description |
|---|---|---|---|
| `0x0030` | **ROOM_JOINED** | `RoomJoinedPayload` | Confirmation of joining a room. |
| `0x0031` | **ROOM_LIST_REPLY** | `RoomListPayload` | Response containing list of rooms. |
| `0x0032` | **ROOM_CREATED** | `uint32` | Confirmation of room creation (Payload: RoomID). |
| `0x0033` | **ROOM_PLAYERS_UPDATE**| `RoomPlayersPayload`| Broadcast of current player list in room. |
| `0x0034` | **CLIENT_TOGGLE_PAUSE**| *Empty* | Host toggles pause. |
| `0x0035` | **SERVER_SET_PAUSE** | *Empty* | Broadcast pause state change. |

### Communication (0x40 - 0x4F)
| ID | Name | Direction | Payload | Description |
|---|---|---|---|---|
| `0x0040` | **CHAT_MESSAGE** | Bidirectional | `ChatMessage` | Text message relay. |

---

## 3. Payload Specifications

All helper types (strings, lists) use the standard `Serializer`:
*   **String**: `uint32 length` + `char[] bytes`.
*   **Vector/List**: `uint32 count` + `T[] items`.

### 3.1 Input & Gameplay

#### ClientInput (Packet 0x0002)
Packed POD structure (3 Bytes).
```cpp
struct ClientInput {
    uint8_t playerId;    // 0..255
    uint8_t inputMask;   // Bitmask (0:Up, 1:Down, 2:Left, 3:Right, 4:Fire)
    uint8_t chargeLevel; // 0=Normal, 1-5=Charged
};
```

#### WorldSnapshot (Packet 0x0011)
Header followed by N entities.
```cpp
struct SnapshotHeader {
    uint32_t entityCount;
};
// Followed by `entityCount` instances of EntityState (19 bytes each)
```

#### EntityState
Used in Snapshots and Spawn packets.
```cpp
struct EntityState {
    uint32_t id;             // Unique Entity ID
    uint8_t  type;           // EntityType Enum
    int16_t  x, y;           // Position (Pixels)
    int16_t  vx, vy;         // Velocity
    uint8_t  hp;             // Health Points
    uint8_t  playerLine;     // Sprite color index
    uint8_t  playerId;       // Owner (if player)
    uint8_t  chargeLevel;    // Missile charge
    uint8_t  enemyType;      // Enemy variant
    uint8_t  projectileType; // Projectile variant
};
```

### 3.2 Room & Lobby

#### CreateRoom (0x0020)
```cpp
string name;
uint8  maxPlayers;
```

#### JoinRoom (0x0021)
```cpp
uint32 roomId;
```

#### RoomJoined (0x0030)
Sent to the client who successfully joined.
```cpp
uint32 roomId;
string roomName;
uint8  maxPlayers;
uint32 hostPlayerId;
```

#### RoomListReply (0x0031)
```cpp
uint32 count;
// Followed by `count` instances of RoomInfo:
struct RoomInfo {
    uint32 id;
    string name;
    uint8  currentPlayers;
    uint8  maxPlayers;
};
```

#### RoomPlayersUpdate (0x0033)
Broadcast to room members when someone joins/leaves.
```cpp
uint32 roomId;
uint32 count;
// Followed by `count` instances of PlayerInRoomInfo:
struct PlayerInRoomInfo {
    uint32 playerId;
    string playerName;
    bool   isHost;
    bool   isReady;
};
```

### 3.3 Chat
#### ChatMessage (0x0040)
```cpp
uint32 senderId;
string senderName;
string messageContent;
uint32 roomId; // 0 for Global Lobby, >0 for Specific Room
```
