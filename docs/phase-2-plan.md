# Phase 2: Fabric Bridge Mod

**Goal**: Real-time battle participation, Pokémon entity awareness, and authentic catching.

**Timeline**: 5-8 weeks after Phase 1

**Prerequisites**: Phase 1 complete, working Ash bot, access to the Minecraft server for mod installation.

---

## Overview

Phase 2 adds a **server-side Fabric mod** (AshBridge) that hooks directly into Cobblemon's Kotlin API and exposes a WebSocket bridge. Ash connects to this bridge for real-time Cobblemon interaction that server commands can't provide.

```
┌─────────────────┐         WebSocket          ┌──────────────────┐
│  Ash (Bun)       │◄──────────────────────────►│  AshBridge Mod   │
│  fabric-bridge.ts│         port 30080         │  (Fabric mod)    │
│                  │                             │                  │
│  - battle AI     │                             │  - Cobblemon API │
│  - catch logic   │                             │  - Event hooks   │
│  - entity track  │                             │  - Fake player?  │
└─────────────────┘                             └──────────────────┘
                                                        │
                                                        ▼
                                                Cobblemon (server-side)
```

---

## Step 1: Fabric Mod Scaffold (Week 1-2)

### Tasks

- [ ] Create Fabric mod project with Gradle
- [ ] Set up `build.gradle` with Fabric 1.20.1 + Cobblemon dependency
- [ ] Create `AshBridgeMod.kt` entry point with `@Mod` annotation
- [ ] Add WebSocket server library (ktor-server-websockets or java-websocket)
- [ ] Implement basic WS server that Ash can connect to
- [ ] Add config file for WS port and auth token

### build.gradle Key Dependencies

```gradle
dependencies {
    minecraft("com.mojang:minecraft:1.20.1")
    mappings("net.fabricmc:yarn:1.20.1+build.10:v2")
    modImplementation("net.fabricmc:fabric-loader:0.15.0")
    modImplementation("net.fabricmc.fabric-api:fabric-api:0.92.0+1.20.1")
    modImplementation("com.cobblemon:cobblemon:1.x.x+1.20.1")  // Latest Cobblemon for 1.20.1

    implementation("io.ktor:ktor-server-websockets:2.3.7")
    implementation("io.ktor:ktor-server-cio:2.3.7")
}
```

### Mod Structure

```
fabric-mod/
├── src/main/kotlin/ash/bridge/
│   ├── AshBridgeMod.kt
│   ├── config/
│   │   └── BridgeConfig.kt
│   ├── websocket/
│   │   ├── WSServer.kt
│   │   ├── WSHandler.kt
│   │   ├── Protocol.kt
│   │   └── AuthMiddleware.kt
│   ├── cobblemon/
│   │   ├── EventSubscriber.kt
│   │   ├── BattleBridge.kt
│   │   ├── EntityTracker.kt
│   │   ├── CatchHandler.kt
│   │   └── PartyBridge.kt
│   └── util/
│       └── Serialization.kt
├── src/main/resources/
│   └── fabric.mod.json
├── build.gradle
├── gradle.properties
└── README.md
```

---

## Step 2: Cobblemon Event Hooks (Week 2-3)

### Tasks

- [ ] Subscribe to `BattleStartedPostEvent` → emit `battle:started` over WS
- [ ] Subscribe to `BattleTurnStartedEvent` → emit `battle:turn` with available moves
- [ ] Subscribe to `BattleFaintedEvent` → emit `battle:fainted`
- [ ] Subscribe to `BattleEndedPostEvent` → emit `battle:ended`
- [ ] Subscribe to `PokemonEntitySpawnEvent` → emit `pokemon:spawned`
- [ ] Subscribe to `PokemonEntityDespawnEvent` → emit `pokemon:despawned`
- [ ] Subscribe to `PokemonLevelUpEvent` → emit `pokemon:level_up`
- [ ] Subscribe to `PokemonCapturedEvent` → emit `pokemon:captured`
- [ ] Subscribe to `PokemonEvolvedEvent` → emit `pokemon:evolved`
- [ ] Implement JSON serialization for all event data

### Event Hook Pattern

```kotlin
object EventSubscriber {
    fun register() {
        CobblemonEvents.BATTLE_STARTED_POST.subscribe { event ->
            val battleData = serializeBattleState(event.battle)
            wsServer.broadcast(Message("battle:started", battleData))
        }

        CobblemonEvents.POKEMON_ENTITY_SPAWN.subscribe { event ->
            val entityData = serializePokemonEntity(event.entity)
            wsServer.broadcast(Message("pokemon:spawned", entityData))
        }
    }
}
```

---

## Step 3: Battle Bridge (Week 3-5)

### Tasks

- [ ] Implement `battle:select_move` handler — select a move during battle turn
- [ ] Implement `battle:switch` handler — switch active Pokémon
- [ ] Implement `battle:run` handler — flee from wild battle
- [ ] Implement `battle:throw_ball` handler — throw Poké Ball during wild battle
- [ ] Implement battle state serialization (HP, status effects, stat stages)
- [ ] Handle edge cases (forced switches, multi-battles, status conditions)

### Battle Flow

```
Wild Pokémon appears near Ash
  → AshBridge emits pokemon:spawned
  → Ash brain decides to engage
  → Ash sends battle:engage via WS (or Mineflayer attacks entity)
  → Cobblemon battle starts
  → AshBridge emits battle:started
  → Each turn:
    → AshBridge emits battle:turn (available moves, HP, opponent info)
    → Ash brain analyzes type matchups, selects move
    → Ash sends battle:select_move
    → Turn resolves
    → Repeat until battle ends
  → AshBridge emits battle:ended (result, XP gained)
  → If wild and want to catch:
    → During battle, Ash sends battle:throw_ball
    → Catch calculation happens server-side
    → AshBridge emits catch result
```

---

## Step 4: Entity Tracker (Week 4-5)

### Tasks

- [ ] Implement nearby Pokémon entity scanning
- [ ] Track entity positions and update periodically
- [ ] Emit `entity:nearby` updates every N ticks
- [ ] Handle entity add/remove efficiently
- [ ] Include species, level, rarity, shiny status

### Entity Tracker

```kotlin
object EntityTracker {
    private val trackedEntities = mutableMapOf<Int, PokemonEntityData>()

    fun tick(server: MinecraftServer) {
        // Scan near Ash's position
        // Update tracked entities
        // Emit added/removed/moved events
    }

    fun getNearby(center: Vec3d, radius: Double): List<PokemonEntityData> {
        // Return Pokémon entities within radius
    }
}
```

---

## Step 5: Catch Handler (Week 5)

### Tasks

- [ ] Implement `throw_ball` WS handler
- [ ] Use Cobblemon's catch API to calculate catch result
- [ ] Support different ball types (Poké Ball, Great Ball, Ultra Ball, etc.)
- [ ] Return catch result (caught/broke free/shakes)
- [ ] Update party state after successful catch

---

## Step 6: Ash Client Update (Week 5-6)

### Tasks

- [ ] Implement `fabric-bridge.ts` WebSocket client
- [ ] Add WS connection lifecycle (connect, reconnect, auth)
- [ ] Replace Phase 1 command-based actions with WS-based ones
- [ ] Add new perception events: `signal:pokemon_spawned`, `signal:battle_turn`
- [ ] Add new brain actions: `selectMove`, `switchPokemon`, `throwPokeBall`, `runFromBattle`
- [ ] Update system prompt with real-time battle strategy
- [ ] Update shared state to reflect real-time battle data
- [ ] Update Discord embeds to show live battle state

### New Actions (Phase 2)

```typescript
// brain/actions/cobblemon.ts additions

{
  name: 'selectMove',
  description: 'Select a move to use during battle.',
  execution: 'sync',
  schema: z.object({
    moveIndex: z.number().int().min(0).max(3),
  }),
  perform: (bridge) => async (moveIndex: number) => {
    bridge.send({ type: 'battle:select_move', data: { moveIndex } })
    return `Selected move at index ${moveIndex}`
  },
},
{
  name: 'switchPokemon',
  description: 'Switch to a different Pokémon in your party during battle.',
  execution: 'sync',
  schema: z.object({
    slotIndex: z.number().int().min(0).max(5),
  }),
  perform: (bridge) => async (slotIndex: number) => {
    bridge.send({ type: 'battle:switch', data: { slotIndex } })
    return `Switching to party slot ${slotIndex}`
  },
},
{
  name: 'throwPokeBall',
  description: 'Throw a Poké Ball at a wild Pokémon.',
  execution: 'async',
  schema: z.object({
    targetEntityId: z.number(),
    ballType: z.enum(['poke_ball', 'great_ball', 'ultra_ball', 'master_ball']).default('poke_ball'),
  }),
  perform: (bridge) => async (targetEntityId: number, ballType: string) => {
    const result = await bridge.request({ type: 'throw_ball', data: { targetEntityId, ballType } })
    return result
  },
},
{
  name: 'runFromBattle',
  description: 'Attempt to run from a wild Pokémon battle.',
  execution: 'sync',
  schema: z.object({}),
  perform: (bridge) => async () => {
    bridge.send({ type: 'battle:run', data: {} })
    return 'Attempting to run'
  },
}
```

### New Perception Events

```typescript
// perception/cobblemon-events.ts (Phase 2 additions)

'fabric:pokemon_spawned': (data: {
  entityId: number
  species: string
  level: number
  position: { x: number, y: number, z: number }
  rarity: string
  shiny: boolean
}) => void

'fabric:battle_turn': (data: {
  battleId: string
  turn: number
  activePokemon: PokemonBattleState
  opponent: PokemonBattleState
  availableMoves: MoveData[]
}) => void

'fabric:battle_started': (data: {
  battleId: string
  opponent: PokemonBattleState
  type: 'wild' | 'trainer' | 'pvp'
}) => void

'fabric:battle_ended': (data: {
  battleId: string
  result: 'win' | 'lose' | 'flee' | 'catch'
  experienceGained?: number
  caughtPokemon?: PokemonData
}) => void
```

---

## Step 7: Testing + Polish (Week 7-8)

### Tasks

- [ ] Test full battle flow: wild encounter → battle → catch/faint/run
- [ ] Test entity tracking accuracy
- [ ] Test reconnection when WS drops mid-battle
- [ ] Test edge cases (trainer battles, forced switches, status conditions)
- [ ] Update Discord commands for live battle state
- [ ] Add `/encounter` command to manually trigger a wild encounter
- [ ] Performance testing (entity scanning frequency, WS message volume)
- [ ] Write Fabric mod README with installation instructions

---

## Phase 2 Deliverables

At the end of Phase 2, Ash can:
- [x] Detect nearby Pokémon entities in real-time
- [x] Engage in authentic wild Pokémon battles
- [x] Select moves intelligently based on type matchups
- [x] Switch Pokémon during battle
- [x] Throw Poké Balls to catch wild Pokémon
- [x] Run from battles
- [x] React to spawns, level-ups, and evolutions in real-time
- [x] Report live battle state to Discord
- [x] All of Phase 1 features still work
