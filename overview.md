# Networking Overview

This document provides a comprehensive overview of the networking architecture in R-Type. It explains the high-level concepts, communication models, and feature subsystems like Room Management and Chat.

For detailed packet specifications and byte layouts, strictly refer to the **[Protocol Specification](protocol.md)**.

## Table of Contents

1. [Architecture](#architecture)
2. [Communication Model](#communication-model)
3. [Session Management (Lobby & Rooms)](#session-management-lobby--rooms)
4. [Communication Features (Chat)](#communication-features-chat)
5. [Transport Protocol](#transport-protocol)
6. [Synchronization Strategy](#synchronization-strategy)
7. [Optimization & Benchmarks](#optimization--benchmarks)
---

## Architecture

R-Type operates on a **Client-Server Authoritative** architecture.

### core Components

*   **Server**: The single source of truth. Runs the game logic, manages the ECS world, handles physics, AI, and collision. It validates all inputs and broadcasts state updates.
*   **Client**: A dumb terminal for rendering and input capture. It sends raw input to the server and interpolates the received game state for smooth rendering.

### Data Flow

```
[Client Input] -> [Network] -> [Server Input Queue] -> [Game Simulation] -> [State Snapshot] -> [Network] -> [Client Render]
```

---

## Communication Model

The game uses a hybrid communication model depending on the context:

### 1. Game State (UDP Streaming)
During gameplay, communication is continuous and loss-tolerant.
*   **Server -> Client**: Sends `WORLD_SNAPSHOT` packets every 100ms (10Hz). Contains positions, health, and status of all relevant entities.
*   **Client -> Server**: Sends `CLIENT_INPUT` packets every frame (60Hz). Contains local input mask (Up, Down, Fire, etc.).

### 2. Session Events (Reliable-style UDP)
For non-gameplay actions like joining a room or sending a chat message, the system functions more like a request-response model, though still over UDP.
*   **Client**: "I want to create a room." (`CREATE_ROOM`)
*   **Server**: "Okay, here is your Room ID." (`ROOM_CREATED` + `ROOM_JOINED`)

---

## Room Management Protocol

The R-Type server operates on a lobby-based system where players must join a "Room" before the game session begins.
- **Lobby**: The initial state where players can list, create, or join rooms.
- **Room**: A grouping of players who will play a game session together.

### Protocol Lifecycle

#### 1. Listing Rooms
Clients request the list of available rooms to display in the lobby UI.

- **Request**: `ROOM_LIST` (0x22)
  - Payload: Empty.
- **Response**: `ROOM_LIST_REPLY` (0x31)
  - Payload: `RoomListPayload`
    - `uint32 count`: Number of rooms.
    - `RoomInfo[] rooms`: Array of room details.

#### 2. Creating a Room
A player can create a new room, becoming its host.

- **Request**: `CREATE_ROOM` (0x20)
  - Payload: `CreateRoomPayload`
    - `string name`: Name of the room.
    - `uint8 maxPlayers`: Maximum number of players allowed.
- **Response**: `ROOM_CREATED` (0x32)
  - Payload: `uint32 roomId`: The ID of the newly created room.
  - *Note*: The creator implicitly joins the room and receives a `ROOM_JOINED` packet immediately after.

#### 3. Joining a Room
Players join an existing room using its ID.

- **Request**: `JOIN_ROOM` (0x21)
  - Payload: `JoinRoomPayload`
    - `uint32 roomId`: ID of the room to join.
- **Response**: `ROOM_JOINED` (0x30)
  - Payload: `RoomJoinedPayload`
    - `uint32 roomId`: ID of the joined room.
    - `string roomName`: Name of the room.
    - `uint8 maxPlayers`: Max capacity.
    - `uint32 hostPlayerId`: Network ID of the room host.

#### 4. Room Updates
Once inside a room, clients need to know about other players joining, leaving, or changing state (ready/host).

- **Event**: `ROOM_PLAYERS_UPDATE` (0x33)
  - Direction: Server -> Client
  - Triggered when: A player joins, leaves, or changes readiness.
  - Payload: `RoomPlayersPayload`
    - `uint32 roomId`: Current room ID.
    - `uint32 count`: Number of players.
    - `PlayerInRoomInfo[] players`: List of players.

#### 5. Game Start
The host can initiate the game when players are ready.

- **Request**: `GAME_START` (0x23)
  - Payload: Empty.
  - *Condition*: Only the host can send this.
- **Broadcast**: `GAME_START` (0x23)
  - Direction: Server -> All Clients in Room.
  - Action: Clients transition from Lobby state to Playing state.

### Key Data Structures

#### RoomInfo
Used in `ROOM_LIST_REPLY`.
```cpp
struct RoomInfo {
    uint32_t id;
    std::string name;
    uint8_t currentPlayers;
    uint8_t maxPlayers;
};
```

#### PlayerInRoomInfo
Used in `ROOM_PLAYERS_UPDATE`.
```cpp
struct PlayerInRoomInfo {
    uint32_t playerId;
    std::string playerName;
    bool isHost;
    bool isReady;
};
```

### Packet Type Reference (Room Management)

| Packet Name | ID | Description |
| :--- | :--- | :--- |
| `CREATE_ROOM` | 0x20 | Client requests to create room |
| `JOIN_ROOM` | 0x21 | Client requests to join room |
| `ROOM_LIST` | 0x22 | Client requests list of rooms |
| `GAME_START` | 0x23 | Host starts the game |
| `ROOM_JOINED` | 0x30 | Server confirms room join |
| `ROOM_LIST_REPLY` | 0x31 | Server sends room list |
| `ROOM_CREATED` | 0x32 | Server confirms room creation |
| `ROOM_PLAYERS_UPDATE` | 0x33 | Server updates player list |
| `CHAT_MESSAGE` | 0x40 | Chat communication within room |

---

## Communication Features (Chat)

The Chat System is **context-aware**, meaning message routing depends on the player's current state.

### Routing Logic
*   **In Lobby**: Messages could be global (visible to all in lobby) or private (implementation specific).
*   **In Room**: Messages are strictly broadcast only to other players in the **same room**. This prevents cross-game chatter distraction.

### Message Flow
1.  **Sender** types a message.
2.  Client sends `CHAT_MESSAGE` packet.
3.  **Server** looks up sender's current Room ID.
4.  **Server** relays the message (as `CHAT_MESSAGE`) to all other clients with the same Room ID.

---

## Transport Protocol

### UDP Configuration
*   **Port**: 4242 (Default)
*   **Protocol ID**: 0x5254 ("RT") to identify valid R-Type packets.

### Why UDP?
We prioritize **low latency** over perfect reliability. In a fast-paced shooter:
*   TCP's retransmission delays would cause "rubber-banding" and stutter.
*   UDP allows us to drop old packets. If a `WORLD_SNAPSHOT` is lost, the next one arrives 100ms later with even fresher data.

---

## Synchronization Strategy

### Server Authority
The server runs the simulation at **60Hz**. It is the ultimate judge of:
*   Did that bullet hit?
*   Where is the player exactly?
*   Did the enemy die?

### Client Interpolation
Since the server only sends updates at **10Hz** (to save bandwidth), clients must **interpolate** between the last two received snapshots to render smooth movement at 60Hz or 144Hz.

### Input Prediction (Client-Side)
To make the game feel responsive, clients may locally predict their own movement immediately upon keypress, rather than waiting for the server's confirmation round-trip. This is reconciled if the server's authoritative position disagrees (Rubber-banding).

---

## Optimization & Benchmarks

### R-Type Network Snapshot Optimization – Delta Compression and Protocol Refining

**Before**
*   **Sent**: 13 034 B/s
*   **Received**: 1 080 B/s
*   **TotalSent (measured)**: 616 826 B
*   **TotalRecv**: 99 858 B

**After**
*   **Sent**: **8 774 B/s**
*   **Received**: 1 071 B/s
*   **TotalSent (measured)**: 171 640 B
*   **TotalRecv**: 97 785 B

**Key Improvements**
*   **Outbound bandwidth**: 13 034 → **8 774 B/s**
    *   **–4 260 B/s** saved
    *   **–32.7%** reduction (sustained rate)
*   **Cumulative sent bytes**: **–72.2%** (616 kB → 172 kB)
*   **Inbound traffic**: essentially unchanged (–0.8%)

**What Changed (High-Level)**
Replaced full world snapshot broadcast with **delta snapshot system**:
*   Per-room + global cache of last-sent EntityState
*   Only send entities that are **new** or **changed**
*   (position delta > 0.05, velocity Δ > 0.01, or any integer field changed)
*   Skip sending packet to a room if **nothing changed**
*   Force full snapshot at GAME_START

**Quick Math**
*   ~4 260 B/s saved ÷ 30 Hz ≈ **142 bytes less per snapshot** on average
*   Roughly 3–6 fewer full EntityStates sent per tick

**Status**
*   ✅ Implemented & measured
*   ✅ ~33% sustained outbound bandwidth reduction
*   ✅ No meaningful regression in received traffic

**Verdict**
Solid, high-leverage optimisation with very good return for the complexity added.
Adding **sequence numbers + resync** and **on-join full snapshot** will make it production-ready.

