# Cobblemon Integration Plan

## Cobblemon Requirements

- **Minecraft**: 1.20.1 (most mature Cobblemon version)
- **Mod loader**: Fabric
- **Cobblemon version**: Latest 1.x for 1.20.1
- **Dependencies**: Fabric API, Fabric Loader

## Phase 1: Server Commands (Immediate, ~1 week)

### How It Works

Cobblemon exposes extensive server-side commands that require OP/cheat permissions. Ash sends these via `bot.chat()` and parses the output.

### Available Commands

| Category | Commands | What Ash Can Do |
|---|---|---|
| Party | `/givepokemon`, `/takepokemon`, `/healpokemon`, `/levelup` | Manage team composition |
| Moves | `/teach` | Teach moves to Pokémon |
| Spawning | `/spawnpokemon`, `/spawnpokemonat` | Create Pokémon encounters |
| PC Storage | `/pc`, `/pokebox`, `/clearpc`, `/clearparty` | Access PC storage |
| Editing | `/pokemonedit`, `/pokeedit` | Edit Pokémon stats/nature/ability |
| Battle | `/stopbattle` | Stop ongoing battles (limited) |
| Info | `/cobblemon info` | Read Pokémon data |
| NPC | `/spawnnpc`, `/deletenpc` | Manage trainer NPCs |
| Pokédex | `/pokedex grant/revoke` | Pokédex management |

### Implementation

```typescript
// src/minecraft/cobblemon/commands.ts

interface CobblemonCommands {
  givePokemon(slot: number, species: string, level: number): Promise<void>
  takePokemon(slot: number): Promise<void>
  healParty(): Promise<void>
  levelUp(slot: number, amount: number): Promise<void>
  teachMove(slot: number, move: string): Promise<void>
  spawnPokemon(species: string, level: number): Promise<void>
  spawnPokemonAt(species: string, x: number, y: number, z: number, level: number): Promise<void>
  getPokemonInfo(slot: number): Promise<PokemonInfo>
  getPartyInfo(): Promise<PokemonInfo[]>
  stopBattle(): Promise<void>
}
```

### Limitations

- **No real-time battle participation** — No command for selecting moves during battle turns
- **No Pokémon entity detection** — Mineflayer can't see Cobblemon custom entities
- **No authentic catching** — Can only use admin commands, not throw Poké Balls
- **No wild encounter triggers** — Can spawn Pokémon but can't encounter them naturally
- **Requires OP permissions** — All commands need cheat access on the server

### What's Still Possible

Despite limitations, Phase 1 enables:
- Ash can build a team and manage it intelligently
- Ash can "discover" and catch Pokémon (via commands, presented as authentic gameplay)
- Ash can report team status to Discord with rich embeds
- Ash can strategize about type matchups and team composition
- Ash can heal, teach moves, level up based on LLM reasoning
- The LLM brain can make intelligent decisions about which moves to teach, which Pokémon to use

---

## Phase 2: Fabric Bridge Mod (3-6 weeks)

### The Problem

Phase 1 can't handle:
1. **Battles** — No way to select moves during active battle turns
2. **Entity awareness** — Can't see Pokémon in the world
3. **Authentic catching** — Can't throw Poké Balls at wild Pokémon
4. **Real-time events** — No push notifications for spawns, damage, etc.

### The Solution: AshBridge Fabric Mod

A server-side Fabric mod that:
1. Hooks into Cobblemon's internal Kotlin API
2. Exposes a WebSocket server (e.g., port 30080)
3. Bridges real-time Cobblemon events and actions

### Why a Fabric Mod (Not Packet Reverse-Engineering)

| Approach | Pros | Cons |
|---|---|---|
| **Fabric mod (chosen)** | Direct API access, stable across updates, full Cobblemon coverage | Requires server-side install, Kotlin/Java development |
| Packet reverse-engineering | No server-side install | Extremely brittle, undocumented, breaks every Cobblemon update, 50+ packet types |
| Mineflayer-only | No extra work | Can't interact with any Cobblemon content |
| NPC/Trainer approach | Easy | Can only battle, no exploration/catching |

### WebSocket Protocol

#### Server → Ash (Events)

```json
{
  "type": "pokemon:spawned",
  "data": {
    "entityId": 12345,
    "species": "pikachu",
    "level": 12,
    "position": { "x": 100, "y": 64, "z": -200 },
    "rarity": "common",
    "shiny": false
  }
}
```

```json
{
  "type": "battle:turn",
  "data": {
    "battleId": "abc-123",
    "turn": 3,
    "activePokemon": {
      "species": "charizard",
      "level": 36,
      "hp": { "current": 85, "max": 120 },
      "types": ["fire", "flying"],
      "availableMoves": [
        { "name": "Flamethrower", "type": "fire", "power": 90, "pp": 15 },
        { "name": "Air Slash", "type": "flying", "power": 75, "pp": 20 },
        { "name": "Dragon Claw", "type": "dragon", "power": 80, "pp": 15 },
        { "name": "Slash", "type": "normal", "power": 70, "pp": 20 }
      ]
    },
    "opponent": {
      "species": "blastoise",
      "level": 38,
      "hp": { "current": 60, "max": 140 },
      "types": ["water"]
    }
  }
}
```

```json
{
  "type": "battle:ended",
  "data": {
    "battleId": "abc-123",
    "result": "win",
    "experienceGained": 450,
    "levelsGained": { "charizard": 1 }
  }
}
```

#### Ash → Server (Actions)

```json
{
  "type": "battle:select_move",
  "data": {
    "battleId": "abc-123",
    "moveIndex": 0
  }
}
```

```json
{
  "type": "battle:switch",
  "data": {
    "battleId": "abc-123",
    "slotIndex": 2
  }
}
```

```json
{
  "type": "throw_ball",
  "data": {
    "targetEntityId": 12345,
    "ballType": "poke_ball"
  }
}
```

```json
{
  "type": "interact:healer",
  "data": {}
}
```

### Fabric Mod Structure

```
fabric-mod/
├── src/main/kotlin/ash/bridge/
│   ├── AshBridgeMod.kt          # @Mod entry point
│   ├── websocket/
│   │   ├── WSServer.kt          # WebSocket server (port 30080)
│   │   ├── WSHandler.kt         # Message routing
│   │   └── Protocol.kt          # Message type definitions
│   ├── cobblemon/
│   │   ├── CobblemonHooks.kt    # Event subscriptions (battle, spawn, party)
│   │   ├── BattleBridge.kt      # Battle event ↔ WS bridge
│   │   ├── EntityTracker.kt     # Track nearby Pokémon entities
│   │   ├── CatchHandler.kt      # Ball throwing via Cobblemon API
│   │   └── PartyBridge.kt       # Party/PC state queries
│   └── util/
│       └── Serialization.kt     # JSON serialization helpers
├── build.gradle
├── gradle.properties
└── README.md
```

### Cobblemon API Entry Points

Based on Cobblemon source research:

```kotlin
// Access Cobblemon instance
val cobblemon = Cobblemon.implementation

// Party access
val party = Cobblemon.storage.getParty(playerUUID)
val pokemon = party.get(0) // first slot

// Battle events
CobblemonEvents.BATTLE_STARTED_PRE.subscribe { ... }
CobblemonEvents.BATTLE_STARTED_POST.subscribe { ... }
CobblemonEvents.BATTLE_FAINTED.subscribe { ... }
CobblemonEvents.BATTLE_ENDED_POST.subscribe { ... }
CobblemonEvents.BATTLE_TURN_STARTED.subscribe { ... }

// Spawn events
CobblemonEvents.POKEMON_ENTITY_SPAWN.subscribe { ... }
CobblemonEvents.POKEMON_ENTITY_DESPAWN.subscribe { ... }

// Party events
CobblemonEvents.POKEMON_LEVELLED_UP.subscribe { ... }
CobblemonEvents.POKEMON_EVOLVED.subscribe { ... }
CobblemonEvents.POKEMON_CAPTURED.subscribe { ... }

// Battle actions (server-side)
battleTile.selectMove(moveIndex)
battleTile.switchPokemon(slotIndex)
battleTile.runFromBattle()
```

### Fake Player Consideration

For Cobblemon to treat Ash as a real player (with a party, able to encounter wild Pokémon):

**Option A**: Use Carpet Mod's fake player system (`/player ash spawn`)
- Ash logs in via Mineflayer as normal
- Cobblemon treats Mineflayer bots as real players
- This is the simplest approach — test if it works first

**Option B**: Create a server-side fake player entity in the bridge mod
- More complex but doesn't require Carpet Mod dependency
- Use Fabric's `ServerPlayerEntity` directly

**Recommendation**: Test Option A first. If Cobblemon recognizes Mineflayer bots as players (they should, since Mineflayer speaks the vanilla protocol), no fake player needed at all.

---

## Phase Comparison

| Feature | Phase 1 (Commands) | Phase 2 (Fabric Mod) |
|---|---|---|
| Team management | Admin commands | Direct API |
| Battle participation | Stop only | Full (select moves, switch, run) |
| Catching Pokémon | Admin command (fake) | Authentic (throw ball at entity) |
| Pokémon entity detection | None | Real-time tracking |
| Wild encounters | Spawn command | Natural spawning |
| Real-time events | None | Battle turns, spawns, level-ups |
| Requires OP | Yes | No (mod handles auth) |
| Server requirements | Cobblemon only | Cobblemon + AshBridge mod |
