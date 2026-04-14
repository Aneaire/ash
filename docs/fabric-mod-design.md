# Fabric WebSocket Bridge Mod Design

## Overview

A server-side Fabric 1.20.1 mod that runs alongside Cobblemon and exposes a WebSocket server for Ash to connect to. The mod hooks into Cobblemon's internal API for battle events, entity tracking, party management, and catching.

## Architecture

```
┌──────────────────────────────────────────────────┐
│  Minecraft Server (Fabric 1.20.1)                │
│                                                   │
│  ┌─────────────┐     ┌─────────────────────────┐ │
│  │  Cobblemon   │     │  AshBridge Mod           │ │
│  │  (mod)       │────►│                          │ │
│  │              │     │  ┌────────────────────┐  │ │
│  │ - Battles    │     │  │ Event Subscriber   │  │ │
│  │ - Entities   │     │  │ - BattleStarted    │  │ │
│  │ - Party      │     │  │ - BattleTurn       │  │ │
│  │ - Spawns     │     │  │ - PokemonSpawn     │  │ │
│  │              │     │  │ - PartyChange      │  │ │
│  └─────────────┘     │  └────────┬───────────┘  │ │
│                       │           │               │ │
│                       │  ┌────────▼───────────┐  │ │
│                       │  │ WebSocket Server    │  │ │
│                       │  │ port 30080          │  │ │
│                       │  │                     │  │ │
│                       │  │ ┌─────────────────┐ │  │ │
│                       │  │ │ Auth Middleware  │ │  │ │
│                       │  │ │ Token-based     │ │  │ │
│                       │  │ └────────┬────────┘ │  │ │
│                       │  │          │          │  │ │
│                       │  │ ┌────────▼────────┐ │  │ │
│                       │  │ │ Message Router  │ │  │ │
│                       │  │ │ - battle:*      │ │  │ │
│                       │  │ │ - party:*       │ │  │ │
│                       │  │ │ - entity:*      │ │  │ │
│                       │  │ │ - catch:*       │ │  │ │
│                       │  │ └─────────────────┘ │  │ │
│                       │  └─────────────────────┘  │ │
│                       └─────────────────────────┘ │
└──────────────────────────────────────────────────┘
                          │
                    WebSocket
                    port 30080
                          │
                          ▼
                   Ash (Bun process)
                   fabric-bridge.ts
```

## WebSocket Protocol

### Authentication

```
Client → Server:
{
  "type": "auth",
  "data": { "token": "shared-secret-token" }
}

Server → Client:
{
  "type": "auth_result",
  "data": { "success": true }
}
```

### Event Messages (Server → Client)

#### `pokemon:spawned`
```json
{
  "type": "pokemon:spawned",
  "data": {
    "entityId": 12345,
    "species": "pikachu",
    "level": 12,
    "position": { "x": 100.5, "y": 64.0, "z": -200.3 },
    "rarity": "common",
    "shiny": false,
    "types": ["electric"],
    "despawnTime": 30000
  }
}
```

#### `pokemon:despawned`
```json
{
  "type": "pokemon:despawned",
  "data": {
    "entityId": 12345,
    "species": "pikachu",
    "reason": "timeout" | "caught" | "killed" | "unload"
  }
}
```

#### `battle:started`
```json
{
  "type": "battle:started",
  "data": {
    "battleId": "uuid-string",
    "battleType": "wild" | "trainer" | "pvp",
    "opponent": {
      "species": "venusaur",
      "level": 40,
      "hp": { "current": 130, "max": 130 },
      "types": ["grass", "poison"]
    },
    "activePokemon": {
      "slotIndex": 0,
      "species": "charizard",
      "level": 36,
      "hp": { "current": 120, "max": 120 },
      "types": ["fire", "flying"],
      "moves": [
        { "name": "Flamethrower", "type": "fire", "category": "special", "power": 90, "accuracy": 100, "pp": 15, "maxPp": 15 },
        { "name": "Air Slash", "type": "flying", "category": "special", "power": 75, "accuracy": 95, "pp": 20, "maxPp": 20 },
        { "name": "Dragon Claw", "type": "dragon", "category": "physical", "power": 80, "accuracy": 100, "pp": 15, "maxPp": 15 },
        { "name": "Slash", "type": "normal", "category": "physical", "power": 70, "accuracy": 100, "pp": 20, "maxPp": 20 }
      ]
    }
  }
}
```

#### `battle:turn`
```json
{
  "type": "battle:turn",
  "data": {
    "battleId": "uuid-string",
    "turn": 3,
    "activePokemon": {
      "species": "charizard",
      "hp": { "current": 85, "max": 120 }
    },
    "opponent": {
      "species": "venusaur",
      "hp": { "current": 60, "max": 130 }
    },
    "availableActions": {
      "moves": [
        { "index": 0, "name": "Flamethrower", "available": true, "disabled": false },
        { "index": 1, "name": "Air Slash", "available": true, "disabled": false },
        { "index": 2, "name": "Dragon Claw", "available": true, "disabled": false },
        { "index": 3, "name": "Slash", "available": true, "disabled": false }
      ],
      "switchTargets": [
        { "slotIndex": 1, "species": "pikachu", "hp": { "current": 35, "max": 40 } },
        { "slotIndex": 2, "species": "gyarados", "hp": { "current": 100, "max": 100 } }
      ],
      "canRun": true,
      "canThrowBall": true,
      "availableBalls": ["poke_ball", "great_ball", "ultra_ball"]
    },
    "statusEffects": {
      "active": null,
      "opponent": "poison"
    }
  }
}
```

#### `battle:action_result`
```json
{
  "type": "battle:action_result",
  "data": {
    "battleId": "uuid-string",
    "action": "move",
    "moveName": "Flamethrower",
    "effectiveness": "super_effective",
    "damage": 65,
    "messages": ["Charizard used Flamethrower!", "It's super effective!"]
  }
}
```

#### `battle:ended`
```json
{
  "type": "battle:ended",
  "data": {
    "battleId": "uuid-string",
    "result": "win" | "lose" | "flee" | "catch",
    "experienceGained": { "charizard": 450 },
    "levelsGained": { "charizard": 1 },
    "caughtPokemon": null | {
      "species": "venusaur",
      "level": 40,
      "ballUsed": "ultra_ball"
    }
  }
}
```

#### `party:update`
```json
{
  "type": "party:update",
  "data": {
    "team": [
      {
        "slotIndex": 0,
        "species": "charizard",
        "nickname": null,
        "level": 37,
        "hp": { "current": 85, "max": 125 },
        "types": ["fire", "flying"],
        "moves": ["Flamethrower", "Air Slash", "Dragon Claw", "Slash"],
        "heldItem": null,
        "ability": "Blaze"
      }
    ],
    "pcCount": 23
  }
}
```

#### `entity:nearby`
```json
{
  "type": "entity:nearby",
  "data": {
    "pokemon": [
      {
        "entityId": 12345,
        "species": "pikachu",
        "level": 12,
        "position": { "x": 100, "y": 64, "z": -200 },
        "distance": 15.5,
        "rarity": "common"
      }
    ],
    "scanRadius": 32
  }
}
```

### Action Messages (Client → Server)

#### `battle:select_move`
```json
{
  "type": "battle:select_move",
  "data": {
    "battleId": "uuid-string",
    "moveIndex": 0
  }
}
```

#### `battle:switch`
```json
{
  "type": "battle:switch",
  "data": {
    "battleId": "uuid-string",
    "slotIndex": 2
  }
}
```

#### `battle:run`
```json
{
  "type": "battle:run",
  "data": {
    "battleId": "uuid-string"
  }
}
```

#### `throw_ball`
```json
{
  "type": "throw_ball",
  "data": {
    "targetEntityId": 12345,
    "ballType": "ultra_ball",
    "battleId": "uuid-string"
  }
}
```

#### `query:nearby`
```json
{
  "type": "query:nearby",
  "data": {
    "radius": 32
  }
}
```

#### `query:party`
```json
{
  "type": "query:party",
  "data": {}
}
```

### Response Pattern

Actions that need a response use a request/response pattern with IDs:

```json
// Client request
{ "id": "req-1", "type": "throw_ball", "data": { ... } }

// Server response
{ "id": "req-1", "type": "throw_ball_result", "data": { "success": true, "shakes": 3, "caught": true } }
```

## Mod Implementation

### Entry Point

```kotlin
@Mod("ashbridge")
class AshBridgeMod : ModInitializer {
    override fun onInitialize() {
        val config = BridgeConfig.load()
        val wsServer = WSServer(config.port, config.authToken)
        val eventSubscriber = EventSubscriber(wsServer)
        eventSubscriber.register()
        wsServer.start()
    }
}
```

### Event Subscriptions

```kotlin
object EventSubscriber {
    private lateinit var wsServer: WSServer

    fun register() {
        // Battle events
        CobblemonEvents.BATTLE_STARTED_POST.subscribe { event ->
            wsServer.broadcast(serializeBattleStarted(event))
        }

        CobblemonEvents.BATTLE_TURN_STARTED.subscribe { event ->
            wsServer.broadcast(serializeBattleTurn(event))
        }

        CobblemonEvents.BATTLE_ENDED_POST.subscribe { event ->
            wsServer.broadcast(serializeBattleEnded(event))
        }

        // Spawn events
        CobblemonEvents.POKEMON_ENTITY_SPAWN.subscribe { event ->
            wsServer.broadcast(serializePokemonSpawn(event))
        }

        CobblemonEvents.POKEMON_ENTITY_DESPAWN.subscribe { event ->
            wsServer.broadcast(serializePokemonDespawn(event))
        }

        // Party events
        CobblemonEvents.POKEMON_LEVELLED_UP.subscribe { event ->
            wsServer.broadcast(serializeLevelUp(event))
        }

        CobblemonEvents.POKEMON_EVOLVED.subscribe { event ->
            wsServer.broadcast(serializeEvolution(event))
        }

        CobblemonEvents.POKEMON_CAPTURED.subscribe { event ->
            wsServer.broadcast(serializeCapture(event))
        }
    }
}
```

### Battle Action Handler

```kotlin
class BattleHandler {
    fun handleSelectMove(battleId: String, moveIndex: Int) {
        val battle = findBattle(battleId) ?: return
        val actor = battle.actors.first { it.isAsh() }
        actor.selectedMove = actor.moves[moveIndex]
    }

    fun handleSwitch(battleId: String, slotIndex: Int) {
        val battle = findBattle(battleId) ?: return
        val actor = battle.actors.first { it.isAsh() }
        actor.switchPokemon(slotIndex)
    }

    fun handleRun(battleId: String) {
        val battle = findBattle(battleId) ?: return
        battle.runFromBattle()
    }

    fun handleThrowBall(battleId: String, ballType: String) {
        val battle = findBattle(battleId) ?: return
        battle.throwBall(ballType)
    }
}
```

## Config

```json
// ashbridge.json (in server config directory)
{
  "port": 30080,
  "authToken": "change-me-to-a-secure-token",
  "entityScanRadius": 32,
  "entityScanIntervalTicks": 20,
  "enableEntityTracking": true,
  "enableBattleBridge": true,
  "enablePartyBridge": true,
  "enableCatchBridge": true,
  "logLevel": "INFO"
}
```

## Build & Install

```bash
# Build the mod
cd fabric-mod
./gradlew build

# Copy to server mods folder
cp build/libs/ashbridge-1.0.0.jar /path/to/server/mods/

# Restart server
```

## Security Considerations

- **Auth token** required for all WebSocket connections
- **TLS** recommended if exposing beyond localhost (use a reverse proxy)
- **Rate limiting** on action messages to prevent abuse
- **Input validation** on all incoming messages
- **No RCE surface** — only predefined action types are handled

## Testing the Bridge

```bash
# Connect with wscat for testing
wscat -c ws://localhost:30080

# Auth
> {"type":"auth","data":{"token":"change-me-to-a-secure-token"}}
< {"type":"auth_result","data":{"success":true}}

# Query nearby
> {"type":"query:nearby","data":{"radius":32}}
< {"type":"entity:nearby","data":{"pokemon":[...],"scanRadius":32}}
```
