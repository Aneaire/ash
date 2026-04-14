# Architecture

## Overview

Ash is a **single Bun process** running three core subsystems:

1. **Discord Bot** — discord.js client handling slash commands, messages, embeds, and voice
2. **Minecraft Bot** — Mineflayer client handling world interaction and Cobblemon commands
3. **Brain** — LLM-powered cognitive engine for game reasoning and conversation

All three communicate through a shared **Event Bus** and **reactive state store**.

## Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  Discord                         Shared State                Minecraft      │
│  ────────                        ────────────                ──────────     │
│                                                                             │
│  User message ──┐               ┌── team         ┌── chat event            │
│  Slash command ─┤               │    battle       │    damage event         │
│  Voice input ───┤               │    position     │    spawn event          │
│                 ▼               │    catches      │    cobblemon event      │
│          Discord Adapter        │    inventory    ▼                         │
│                 │               │           MC Adapter                      │
│                 │               ▲                │                         │
│                 │               │                │                         │
│                 └───────┬───────┴────────────────┘                         │
│                         │                                                    │
│                         ▼                                                    │
│                    ┌──────────┐                                              │
│                    │Event Bus │  (typed pub/sub, eventemitter3)             │
│                    └────┬─────┘                                              │
│                         │                                                    │
│                         ▼                                                    │
│                    ┌──────────┐                                              │
│                    │  Brain   │                                              │
│                    │          │                                              │
│                    │ 1. Event Queue (priority: player > danger > routine)  │
│                    │ 2. Context Builder (world state → prompt)             │
│                    │ 3. LLM Call (OpenAI-compatible)                       │
│                    │ 4. JS Sandbox (execute action plan)                    │
│                    │ 5. Action Router (dispatch to MC or Discord)          │
│                    └──────────┘                                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘

Phase 2 addition:

  Minecraft Server (Fabric 1.20.1 + Cobblemon + AshBridge Mod)
       │
       │ WebSocket (port 30080)
       ▼
  fabric-bridge.ts ◄── Cobblemon events (battle turns, spawns, catches)
                    ──► Cobblemon actions (select move, throw ball, switch)
```

## Component Responsibilities

### Discord Bot (`src/discord/`)

| Responsibility | Implementation |
|---|---|
| Slash commands | `SlashCommandBuilder` + REST registration |
| Message handling | `MessageCreate` event → forward to Brain via EventBus |
| Rich embeds | `EmbedBuilder` for team display, battle state, catches |
| Voice TTS | `@discordjs/voice` + TTS pipeline for speaking |
| Voice STT | `@discordjs/voice` + STT pipeline for listening |
| Status forwarding | Shared state changes → periodic Discord embed updates |

### Minecraft Bot (`src/minecraft/`)

| Responsibility | Implementation |
|---|---|
| Connection | Mineflayer `createBot()` with reconnect logic |
| Movement | mineflayer-pathfinder for A* navigation |
| Mining/crafting | Skill functions ported from AIRI |
| Combat | mineflayer-pvp for vanilla combat |
| Inventory | mineflayer-armor-manager, mineflayer-auto-eat |
| Cobblemon commands | `bot.chat('/givepokemon ...')` with output parsing (Phase 1) |
| Cobblemon bridge | WebSocket client to Fabric mod (Phase 2) |

### Brain (`src/brain/`)

| Responsibility | Implementation |
|---|---|
| Event processing | Priority queue: player chat > danger > perception > feedback |
| LLM calls | OpenAI-compatible API via fetch or @xsai/generate-text |
| Action planning | LLM returns JS code, executed in isolated-vm sandbox |
| Context building | Self state + world snapshot + conversation history → prompt |
| Action dispatch | Validates Zod schemas, routes to MC skills or Discord API |
| Memory | Conversation history (capped), cross-turn mem object |
| Budget guards | No-action budget, error burst guard |

### Shared State (`src/bridge/state.ts`)

Reactive object that both Discord and MC adapters read/write:

```typescript
interface AshState {
  minecraft: {
    online: boolean
    position: { x: number, y: number, z: number }
    health: number
    food: number
    gameMode: string
    inventory: Array<{ name: string, count: number }>
    nearbyPlayers: string[]
  }
  cobblemon: {
    team: Array<{
      species: string
      nickname?: string
      level: number
      hp: { current: number, max: number }
      types: string[]
      moves: Array<{ name: string, pp: number, maxPp: number }>
      heldItem?: string
    }>
    pcCount: number
    recentCatches: Array<{ species: string, level: number, caughtAt: Date }>
    battleState: null | {
      opponent: { species: string, level: number, hp: { current: number, max: number }, types: string[] }
      activePokemon: number // team index
      turn: number
      availableMoves: string[]
    }
  }
  discord: {
    guilds: string[]
    activeChannels: string[]
    voiceChannel?: string
  }
  brain: {
    status: 'idle' | 'processing' | 'acting' | 'paused'
    lastAction?: string
    currentTask?: string
  }
}
```

### Event Bus (`src/perception/event-bus.ts`)

Typed pub/sub using `eventemitter3`:

```typescript
interface AshEvents {
  // Minecraft events
  'mc:connected': () => void
  'mc:disconnected': (reason?: string) => void
  'mc:chat': (username: string, message: string) => void
  'mc:damage': (amount: number, source?: string) => void
  'mc:death': () => void
  'mc:spawn': () => void

  // Cobblemon events (Phase 1: command-based; Phase 2: WebSocket)
  'cobblemon:party_update': (team: AshState['cobblemon']['team']) => void
  'cobblemon:catch': (species: string, level: number) => void
  'cobblemon:battle_start': (opponent: unknown) => void
  'cobblemon:battle_turn': (state: unknown) => void
  'cobblemon:battle_end': (result: 'win' | 'lose' | 'flee') => void
  'cobblemon:level_up': (species: string, newLevel: number) => void
  'cobblemon:evolution': (from: string, to: string) => void

  // Discord events
  'discord:message': (channelId: string, userId: string, content: string) => void
  'discord:slash': (command: string, args: unknown) => void
  'discord:voice_join': (channelId: string) => void
  'discord:voice_leave': () => void

  // Brain events
  'brain:action': (action: string, params: unknown) => void
  'brain:chat': (target: 'discord' | 'minecraft', message: string) => void

  // Fabric bridge (Phase 2)
  'fabric:connected': () => void
  'fabric:disconnected': () => void
  'fabric:pokemon_spawned': (data: unknown) => void
  'fabric:pokemon_despawned': (data: unknown) => void
}
```

## Design Principles (from AIRI)

1. **Separation of Concerns** — Each layer has distinct responsibility
2. **Event-Driven** — Loose coupling via centralized event system
3. **Evaluate Then Act** — LLM inspects state before committing to actions
4. **Budget Guards** — Prevent infinite loops (no-action budget, error burst guard)
5. **Priority Scheduling** — Player messages > danger signals > routine perception
6. **Action Queue** — Max 5 concurrent actions (1 executing + 4 pending)
7. **Sandboxed Execution** — LLM code runs in isolated-vm, never trusted

## Key Differences from AIRI

| Aspect | AIRI | Ash |
|---|---|---|
| Runtime | Node.js (tsx) | Bun |
| Process model | Separate services + AIRI server hub | Single Bun process |
| AI routing | All AI through AIRI server | Own LLM, direct API calls |
| Communication | server-sdk WebSocket protocol | Discord.js + Mineflayer |
| Cobblemon | None | Phased integration |
| State sharing | AIRI server relay | In-process shared state |
| DI container | Awilix | Simple module imports |
| Config format | .env + runtime JSON | .env + Bun native |
