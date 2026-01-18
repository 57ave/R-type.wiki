# Complete Wiki File Guide

A comprehensive index of all documentation files in the R-Type Wiki with descriptions and relationships.

## Quick Links by Purpose

### 🚀 Getting Started
- [Home.md](Home.md) - Main wiki entry point
- [build-and-run.md](build-and-run.md) - How to build and run the project
- [development-tools.md](development-tools.md) - Setting up development environment

### 🏗️ Architecture & Design
- [game-architecture.md](game-architecture.md) - High-level architecture overview
- [architecture/README.md](architecture/README.md) - Architecture documentation index
- [WIKI_ARCHITECTURE.md](WIKI_ARCHITECTURE.md) - How the wiki is organized (for contributors)
- [STRUCTURE_BEFORE_AFTER.md](STRUCTURE_BEFORE_AFTER.md) - Before/after of reorganization

### 🔧 Engine Details
- [engine.md](engine.md) - Engine quick reference
- [architecture/engine-detailed.md](architecture/engine-detailed.md) - Complete engine architecture
- [architecture/ecs-system.md](architecture/ecs-system.md) - Entity-Component-System deep dive

### 🎮 Game & Gameplay
- [game.md](game.md) - Game module quick reference
- [architecture/game-module.md](architecture/game-module.md) - Game mechanics architecture
- [gameplay-mechanics.md](gameplay-mechanics.md) - Detailed gameplay mechanics
- [gameplay/power-ups.md](gameplay/power-ups.md) - Power-up system details

### 🌐 Networking & Multiplayer
- [server.md](server.md) - Server quick reference
- [architecture/client-module.md](architecture/client-module.md) - Client networking details
- [architecture/server-module.md](architecture/server-module.md) - Server networking details
- [networking/overview.md](networking/overview.md) - Networking architecture overview
- [networking/protocol.md](networking/protocol.md) - Network protocol specification

### 📝 Scripting & Configuration
- [lua-scripting.md](lua-scripting.md) - Lua scripting integration guide

### 📚 Reference
- [reference/file-structure.md](reference/file-structure.md) - Project file organization
- [README.md](README.md) - Repository root README

### 👥 Community
- [contributing.md](contributing.md) - Contributing guidelines
- [troubleshooting.md](troubleshooting.md) - Common issues and solutions
- [future-enhancements.md](future-enhancements.md) - Planned features and improvements

---

## Complete File Listing

### Root Directory Files

#### Navigation & Entry Points
| File | Lines | Purpose | Audience |
|------|-------|---------|----------|
| [Home.md](Home.md) | ~150 | Main entry point with quick navigation | Everyone |
| [README.md](README.md) | — | Repository root README | Everyone |

#### Quick References (< 50 lines each)
| File | Purpose | See Also |
|------|---------|----------|
| [engine.md](engine.md) | Engine module summary | [architecture/engine-detailed.md](architecture/engine-detailed.md) |
| [game.md](game.md) | Game module summary | [architecture/game-module.md](architecture/game-module.md) |
| [server.md](server.md) | Server module summary | [architecture/server-module.md](architecture/server-module.md) |

#### Architecture & Design Overviews
| File | Lines | Purpose | Audience |
|------|-------|---------|----------|
| [game-architecture.md](game-architecture.md) | ~200 | High-level architecture with module interaction | All developers |
| [WIKI_ARCHITECTURE.md](WIKI_ARCHITECTURE.md) | ~250 | Documentation organization standards | Contributors |
| [STRUCTURE_BEFORE_AFTER.md](STRUCTURE_BEFORE_AFTER.md) | ~350 | Documentation reorganization details | Contributors |
| [REORGANIZATION_SUMMARY.md](REORGANIZATION_SUMMARY.md) | ~300 | Summary of changes made | Contributors |

#### Guides & Setup
| File | Purpose | Audience |
|------|---------|----------|
| [build-and-run.md](build-and-run.md) | Building and running the project | Developers |
| [development-tools.md](development-tools.md) | Development environment setup | Developers |
| [lua-scripting.md](lua-scripting.md) | Lua scripting integration | Game designers, Scripters |
| [contributing.md](contributing.md) | Contribution guidelines | Contributors |
| [troubleshooting.md](troubleshooting.md) | Troubleshooting common issues | Everyone |
| [future-enhancements.md](future-enhancements.md) | Planned features | Project managers |

#### Gameplay Details
| File | Purpose | Audience |
|------|---------|----------|
| [gameplay-mechanics.md](gameplay-mechanics.md) | Detailed gameplay mechanics | Game designers, Programmers |

---

### `/architecture` Directory - Comprehensive Technical Documentation

All files in this directory are detailed technical references for specific components.

| File | Lines | Purpose | Update Frequency | See Also |
|------|-------|---------|-----------------|----------|
| [architecture/README.md](architecture/README.md) | ~150 | Navigation hub for architecture docs | Rarely | Other architecture files |
| [architecture/engine-detailed.md](architecture/engine-detailed.md) | ~400 | Complete engine architecture and subsystems | Medium | [engine.md](engine.md) |
| [architecture/ecs-system.md](architecture/ecs-system.md) | ~799 | Comprehensive ECS pattern guide with examples | Medium | [architecture/engine-detailed.md](architecture/engine-detailed.md) |
| [architecture/client-module.md](architecture/client-module.md) | ~444 | Client networking implementation details | Medium | [architecture/server-module.md](architecture/server-module.md) |
| [architecture/server-module.md](architecture/server-module.md) | ~521 | Server networking implementation details | Medium | [architecture/client-module.md](architecture/client-module.md) |
| [architecture/game-module.md](architecture/game-module.md) | ~424 | Game-specific mechanics implementation | Medium | [gameplay-mechanics.md](gameplay-mechanics.md) |

---

### `/networking` Directory - Networking-Specific Documentation

| File | Purpose | Audience | See Also |
|------|---------|----------|----------|
| [networking/overview.md](networking/overview.md) | Networking concepts and architecture | Network programmers | [networking/protocol.md](networking/protocol.md) |
| [networking/protocol.md](networking/protocol.md) | Network protocol specification | Network programmers | [networking/overview.md](networking/overview.md) |

---

### `/gameplay` Directory - Gameplay Mechanics

| File | Purpose | Audience |
|------|---------|----------|
| [gameplay/power-ups.md](gameplay/power-ups.md) | Power-up system detailed documentation | Game designers, Programmers |

---

### `/reference` Directory - Reference Materials

| File | Purpose | Audience |
|------|---------|----------|
| [reference/file-structure.md](reference/file-structure.md) | Project directory structure and file organization | Developers |

---

## Organization by Depth Level

### Level 1: Entry Points
- [Home.md](Home.md) - Main entry, provides navigation for all use cases

### Level 2: Quick References (< 50 lines)
- [engine.md](engine.md), [game.md](game.md), [server.md](server.md)
- Summarize module responsibilities
- Link to detailed documentation

### Level 3: Architectural Overviews
- [game-architecture.md](game-architecture.md) - Module interactions
- [networking/overview.md](networking/overview.md) - Networking architecture
- Provide context and data flows

### Level 4: Comprehensive Technical
- All files in `/architecture` directory
- 100+ lines with code examples
- Complete reference for implementation

### Level 5: Specialized Deep Dives
- [networking/protocol.md](networking/protocol.md) - Protocol specs
- [lua-scripting.md](lua-scripting.md) - Scripting API
- [gameplay/power-ups.md](gameplay/power-ups.md) - Specific systems

---

## Documentation by Topic

### Entity-Component-System (ECS)
1. Quick reference: [engine.md](engine.md) → "Entity-Component-System"
2. Architectural context: [game-architecture.md](game-architecture.md) → "Modules"
3. Comprehensive guide: [architecture/ecs-system.md](architecture/ecs-system.md)
4. Engine integration: [architecture/engine-detailed.md](architecture/engine-detailed.md)

### Rendering
1. Quick reference: [engine.md](engine.md) → "Rendering"
2. Engine details: [architecture/engine-detailed.md](architecture/engine-detailed.md) → "Rendering Pipeline"
3. Client rendering: [architecture/client-module.md](architecture/client-module.md) → "Rendering"

### Networking & Multiplayer
1. Overview: [networking/overview.md](networking/overview.md)
2. Architecture: [game-architecture.md](game-architecture.md) → "Client-Server Model"
3. Client details: [architecture/client-module.md](architecture/client-module.md)
4. Server details: [architecture/server-module.md](architecture/server-module.md)
5. Protocol spec: [networking/protocol.md](networking/protocol.md)

### Game Mechanics
1. Quick reference: [game.md](game.md)
2. Architecture: [architecture/game-module.md](architecture/game-module.md)
3. Detailed mechanics: [gameplay-mechanics.md](gameplay-mechanics.md)
4. Power-ups: [gameplay/power-ups.md](gameplay/power-ups.md)

### Scripting
1. Guide: [lua-scripting.md](lua-scripting.md)

### Project Setup & Development
1. Building: [build-and-run.md](build-and-run.md)
2. Environment: [development-tools.md](development-tools.md)
3. Structure: [reference/file-structure.md](reference/file-structure.md)
4. Troubleshooting: [troubleshooting.md](troubleshooting.md)

### Contributing
1. Guidelines: [contributing.md](contributing.md)
2. Wiki standards: [WIKI_ARCHITECTURE.md](WIKI_ARCHITECTURE.md)

---

## Cross-Reference Matrix

### By Audience Type

#### 👨‍💻 New Developer
Start: [Home.md](Home.md) → [build-and-run.md](build-and-run.md) → [game-architecture.md](game-architecture.md)

#### 🔧 Engine Developer
Start: [engine.md](engine.md) → [architecture/engine-detailed.md](architecture/engine-detailed.md) → [architecture/ecs-system.md](architecture/ecs-system.md)

#### 🎮 Game Programmer
Start: [game.md](game.md) → [architecture/game-module.md](architecture/game-module.md) → [gameplay-mechanics.md](gameplay-mechanics.md)

#### 🌐 Network Programmer
Start: [networking/overview.md](networking/overview.md) → [architecture/client-module.md](architecture/client-module.md) + [architecture/server-module.md](architecture/server-module.md) → [networking/protocol.md](networking/protocol.md)

#### ⚙️ DevOps/Build
Start: [build-and-run.md](build-and-run.md) → [development-tools.md](development-tools.md) → [reference/file-structure.md](reference/file-structure.md)

#### 🤝 Contributor
Start: [contributing.md](contributing.md) → [WIKI_ARCHITECTURE.md](WIKI_ARCHITECTURE.md) → Relevant technical docs

---

## Quick Search Guide

### Find documentation about...

**How to build the project?**
→ [build-and-run.md](build-and-run.md)

**How the ECS system works?**
→ [architecture/ecs-system.md](architecture/ecs-system.md)

**How networking works?**
→ [networking/overview.md](networking/overview.md)

**How the network protocol works?**
→ [networking/protocol.md](networking/protocol.md)

**How the client connects to server?**
→ [architecture/client-module.md](architecture/client-module.md)

**How the server broadcasts state?**
→ [architecture/server-module.md](architecture/server-module.md)

**How to implement game mechanics?**
→ [architecture/game-module.md](architecture/game-module.md)

**How to use Lua scripting?**
→ [lua-scripting.md](lua-scripting.md)

**Where are files organized?**
→ [reference/file-structure.md](reference/file-structure.md)

**How to contribute?**
→ [contributing.md](contributing.md)

**How is the wiki organized?**
→ [WIKI_ARCHITECTURE.md](WIKI_ARCHITECTURE.md)

**What changed in the documentation?**
→ [REORGANIZATION_SUMMARY.md](REORGANIZATION_SUMMARY.md) or [STRUCTURE_BEFORE_AFTER.md](STRUCTURE_BEFORE_AFTER.md)

---

## Statistics

| Category | Count |
|----------|-------|
| Total files | ~30+ |
| Root-level files | ~15 |
| Architecture files | 7 |
| Networking files | 2 |
| Gameplay files | 1 |
| Reference files | 1 |
| Total documentation lines | ~10,000+ |

---

## Maintenance Notes

### Files That Change Frequently
- [gameplay-mechanics.md](gameplay-mechanics.md)
- [architecture/game-module.md](architecture/game-module.md)
- All architecture files (when implementation changes)

### Files That Change Rarely
- [game-architecture.md](game-architecture.md)
- [WIKI_ARCHITECTURE.md](WIKI_ARCHITECTURE.md)
- [reference/file-structure.md](reference/file-structure.md)

### Files That Link Many Others
- [Home.md](Home.md)
- [architecture/README.md](architecture/README.md)
- [game-architecture.md](game-architecture.md)

### Files That Are Referenced By Many
- [engine.md](engine.md), [game.md](game.md), [server.md](server.md)
- [architecture/ecs-system.md](architecture/ecs-system.md)
- [networking/protocol.md](networking/protocol.md)

---

## Version History

- **January 2026**: Documentation reorganized to eliminate duplication and improve clarity
  - Created architecture/README.md
  - Created WIKI_ARCHITECTURE.md
  - Created REORGANIZATION_SUMMARY.md
  - Created STRUCTURE_BEFORE_AFTER.md (this file)
  - Updated Home.md with better navigation
  - Updated root-level docs to link to architecture
  - See [REORGANIZATION_SUMMARY.md](REORGANIZATION_SUMMARY.md) for details

---

See [WIKI_ARCHITECTURE.md](WIKI_ARCHITECTURE.md) for documentation standards and contribution guidelines.
