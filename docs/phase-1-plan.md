# Phase 1: MVP Plan

**Goal**: Working Ash bot that plays Minecraft, manages Pokémon via commands, and interacts on Discord.

**Timeline**: 5-6 weeks

---

## Step 1: Project Scaffold (Day 1-2)

### Tasks

- [ ] Initialize Bun project: `bun init`
- [ ] Create folder structure (see below)
- [ ] Install all dependencies
- [ ] Set up `tsconfig.json` with strict mode
- [ ] Create `.env` template with all config vars
- [ ] Create `config.ts` with Zod-validated env loading
- [ ] Set up `src/index.ts` entry point

### Folder Structure

```
src/
├── index.ts                    # Entry point
├── config.ts                   # Zod-validated env config
├── discord/
│   ├── index.ts                # Discord client setup
│   ├── commands/               # Slash commands
│   ├── voice/                  # Voice TTS/STT
│   └── embeds/                 # Rich embed builders
├── minecraft/
│   ├── index.ts                # Mineflayer setup
│   ├── runtime.ts              # Bot lifecycle
│   ├── plugins/                # Mineflayer plugins
│   ├── skills/                 # Low-level MC actions
│   └── cobblemon/
│       ├── commands.ts         # Server command bridge
│       ├── types.ts            # Pokémon types
│       └── knowledge/          # Game data
├── brain/
│   ├── index.ts                # Brain lifecycle
│   ├── llm.ts                  # OpenAI-compatible client
│   ├── planner.ts              # JS sandbox
│   ├── context-builder.ts      # Prompt construction
│   ├── prompts/
│   │   └── system-prompt.md
│   └── actions/
│       ├── minecraft.ts        # Vanilla actions
│       └── cobblemon.ts        # Cobblemon actions
├── perception/
│   ├── event-bus.ts            # Typed pub/sub
│   ├── minecraft-events.ts     # MC event definitions
│   └── discord-events.ts      # Discord event bridge
├── bridge/
│   ├── state.ts                # Shared reactive state
│   ├── discord-forwarder.ts    # MC → Discord
│   └── mc-forwarder.ts         # Discord → MC
└── utils/
    ├── logger.ts
    └── errors.ts
```

### Config (`config.ts`)

```typescript
import { z } from 'zod'

const schema = z.object({
  discord: z.object({
    token: z.string().min(1),
    guildId: z.string().optional(),
  }),
  minecraft: z.object({
    host: z.string().default('localhost'),
    port: z.number().default(25565),
    username: z.string().default('Ash'),
    auth: z.enum(['offline', 'microsoft']).default('offline'),
    password: z.string().optional(),
    version: z.string().default('1.20.1'),
  }),
  openai: z.object({
    baseUrl: z.string().url(),
    apiKey: z.string().min(1),
    model: z.string().default('gpt-4o'),
  }),
  debug: z.object({
    viewer: z.boolean().default(false),
    logLevel: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
  }),
})

export type Config = z.infer<typeof schema>
```

### Entry Point (`index.ts`)

```typescript
import { createConfig } from './config'
import { createDiscordBot } from './discord'
import { createMinecraftBot } from './minecraft'
import { createBrain } from './brain'
import { createEventBus } from './perception/event-bus'
import { createSharedState } from './bridge/state'

async function main() {
  const config = createConfig()
  const eventBus = createEventBus()
  const state = createSharedState()

  const minecraft = createMinecraftBot({ config: config.minecraft, eventBus, state })
  const brain = createBrain({ config: config.openai, eventBus, state, minecraft })
  const discord = createDiscordBot({ config: config.discord, eventBus, state, brain })

  await minecraft.start()
  await discord.start()

  // Graceful shutdown
  process.on('SIGINT', async () => {
    await brain.stop()
    await minecraft.stop()
    await discord.stop()
    process.exit(0)
  })
}

main()
```

---

## Step 2: Minecraft Bot (Days 3-7)

### Tasks

- [ ] Create Mineflayer wrapper (`minecraft/index.ts`)
- [ ] Implement bot lifecycle (`minecraft/runtime.ts`) — connect, reconnect, die/respawn
- [ ] Load Mineflayer plugins (pathfinder, auto-eat, armor-manager, collectblock, pvp)
- [ ] Port movement skills from AIRI (`skills/movement.ts`)
- [ ] Port combat skills from AIRI (`skills/combat.ts`)
- [ ] Port crafting skills from AIRI (`skills/crafting.ts`)
- [ ] Port inventory skills from AIRI (`skills/inventory.ts`)
- [ ] Port world query skills from AIRI (`skills/world.ts`)
- [ ] Implement tick loop and time events

### AIRI References

| Ash File | AIRI Reference |
|---|---|
| `minecraft/runtime.ts` | `services/minecraft/src/minecraft-bot-runtime.ts` |
| `minecraft/index.ts` | `services/minecraft/src/libs/mineflayer/core.ts` |
| `skills/movement.ts` | `services/minecraft/src/skills/movement.ts` |
| `skills/combat.ts` | `services/minecraft/src/skills/combat.ts` |
| `skills/crafting.ts` | `services/minecraft/src/skills/crafting.ts` |
| `skills/inventory.ts` | `services/minecraft/src/skills/inventory.ts` |
| `skills/world.ts` | `services/minecraft/src/skills/world.ts` |

### Bot Lifecycle

```typescript
interface MinecraftBot {
  start(): Promise<void>
  stop(): Promise<void>
  reconnect(): Promise<void>

  // Wrapped Mineflayer API
  chat(message: string): void
  interrupt(reason: string): void

  // State
  readonly online: boolean
  readonly position: Vec3
  readonly health: number
  readonly food: number
}
```

---

## Step 3: Event Bus + Perception (Days 8-9)

### Tasks

- [ ] Implement typed event bus (`perception/event-bus.ts`)
- [ ] Define Minecraft event bindings (`perception/minecraft-events.ts`)
- [ ] Define Discord event bindings (`perception/discord-events.ts`)
- [ ] Wire MC events to event bus (chat, damage, death, spawn, entity movement)
- [ ] Wire Discord events to event bus (messages, slash commands, voice)

### AIRI References

| Ash File | AIRI Reference |
|---|---|
| `perception/event-bus.ts` | `services/minecraft/src/cognitive/event-bus.ts` |
| `perception/minecraft-events.ts` | `services/minecraft/src/cognitive/perception/events/` |

### Event Bus Design

```typescript
import EventEmitter from 'eventemitter3'

type AshEventMap = {
  'mc:chat': (username: string, message: string) => void
  'mc:damage': (amount: number, source?: string) => void
  'mc:death': () => void
  'mc:spawn': () => void
  'mc:connected': () => void
  'mc:disconnected': (reason?: string) => void
  'discord:message': (channelId: string, userId: string, content: string) => void
  'discord:slash': (command: string, interaction: unknown) => void
  'brain:action': (action: string, params: Record<string, unknown>) => void
  'brain:chat_mc': (message: string) => void
  'brain:chat_discord': (channelId: string, message: string) => void
  'cobblemon:party_update': () => void
  'cobblemon:catch': (species: string, level: number) => void
  'cobblemon:battle_start': () => void
  'cobblemon:battle_end': (result: string) => void
}

function createEventBus() {
  return new EventEmitter<AshEventMap>()
}
```

---

## Step 4: Brain — LLM + Sandbox (Days 10-16)

### Tasks

- [ ] Implement LLM client (`brain/llm.ts`) — OpenAI-compatible chat completions
- [ ] Implement JS sandbox (`brain/planner.ts`) — isolated-vm with tool bridge
- [ ] Implement context builder (`brain/context-builder.ts`) — world state → prompt sections
- [ ] Write system prompt (`brain/prompts/system-prompt.md`)
- [ ] Define vanilla MC actions with Zod schemas (`brain/actions/minecraft.ts`)
- [ ] Define Cobblemon actions with Zod schemas (`brain/actions/cobblemon.ts`)
- [ ] Implement brain orchestration loop (`brain/index.ts`)
- [ ] Implement event queue with priority scheduling
- [ ] Implement conversation history management (cap at ~200 messages)
- [ ] Implement budget guards (no-action budget, error burst guard)

### AIRI References

| Ash File | AIRI Reference |
|---|---|
| `brain/index.ts` | `services/minecraft/src/cognitive/conscious/brain.ts` |
| `brain/planner.ts` | `services/minecraft/src/cognitive/conscious/js-planner.ts` |
| `brain/llm.ts` | `services/minecraft/src/cognitive/conscious/llm-agent.ts` |
| `brain/context-builder.ts` | `services/minecraft/src/cognitive/conscious/context-view.ts` |
| `brain/actions/minecraft.ts` | `services/minecraft/src/cognitive/action/llm-actions.ts` |
| `brain/prompts/system-prompt.md` | `services/minecraft/src/cognitive/conscious/prompts/brain-prompt.md` |

### Brain Flow

```
Event arrives → Enqueue (priority sort)
     ↓
Dequeue event → Build context (self, world, team, battle)
     ↓
Construct messages = [system prompt, ...history, user message]
     ↓
LLM call (retry x3 with backoff)
     ↓
Parse response as JavaScript
     ↓
Execute in isolated-vm sandbox (max 5 tool calls, 750ms timeout)
     ↓
Route results:
  - sync actions (chat, skip) → immediate
  - async actions (goTo, collect) → action queue (max 5)
  - queries → return value to next turn
     ↓
Feedback/completion events → re-enqueue
```

### Action Categories

**Vanilla MC** (port from AIRI):
- `chat`, `skip`, `giveUp`, `stop`
- `goToPlayer`, `goToCoordinate`, `followPlayer`, `clearFollowTarget`
- `givePlayer`, `consume`, `equip`, `discard`
- `collectBlocks`, `mineBlockAt`, `placeHere`
- `craftRecipe`, `smeltItem`
- `attack`, `attackPlayer`
- `goToBed`, `activate`
- `putInChest`, `takeFromChest`
- `recipePlan`

**Cobblemon** (new):
- `catchPokemon` — Use `/givepokemon` to add to party (Phase 1)
- `releasePokemon` — Use `/takepokemon` to remove from party
- `healParty` — Use `/healpokemon`
- `levelUp` — Use `/levelup`
- `teachMove` — Use `/teach`
- `checkTeam` — Parse `/cobblemon info` output
- `checkPokedex` — Query Pokédex status
- `spawnWildPokemon` — Use `/spawnpokemon` for encounters

### System Prompt Sections

1. **Role definition** — Ash's personality (Pokémon trainer companion)
2. **Self-knowledge** — Available tools, limitations, memory model
3. **Query DSL** — How to inspect world state
4. **Pokémon knowledge** — Type chart reference, basic strategy
5. **Catching rules** — When/how to catch, ball selection logic
6. **Battle strategy** — Type matchups, switching logic
7. **Tool definitions** — All action schemas formatted
8. **Response format** — JavaScript-only, max tool calls, guardrails
9. **AIRI communication** — notifyDiscord(), updateContext()
10. **Rules** — Chat discipline, error handling, budget rules

---

## Step 5: Cobblemon Commands Bridge (Days 17-19)

### Tasks

- [ ] Implement `cobblemon/commands.ts` — wrapper functions for all Cobblemon commands
- [ ] Implement command output parser — parse `/cobblemon info` into structured data
- [ ] Define TypeScript types for Pokémon, Move, Team, Battle (`cobblemon/types.ts`)
- [ ] Add type chart data (`cobblemon/knowledge/type-chart.ts`)
- [ ] Add basic move database (`cobblemon/knowledge/moves.ts`)
- [ ] Add spawn table data (`cobblemon/knowledge/spawns.ts`)
- [ ] Wire command results into shared state updates

### Command Output Parsing

Cobblemon server commands output to chat. Ash needs to:
1. Send the command: `bot.chat('/cobblemon info')`
2. Listen for the response in chat (filtered by known format)
3. Parse the structured text into TypeScript types
4. Update shared state

---

## Step 6: Discord Bot (Days 20-24)

### Tasks

- [ ] Set up discord.js client (`discord/index.ts`)
- [ ] Implement slash command registration (`discord/commands/index.ts`)
- [ ] Implement `/ping` command
- [ ] Implement `/status` command — MC bot status embed
- [ ] Implement `/team` command — Current Pokémon team embed
- [ ] Implement `/catches` command — Recent catches log embed
- [ ] Implement `/battle` command — Current battle state embed
- [ ] Implement message handler — Forward mentions/DMs to brain
- [ ] Implement response handler — Brain output → Discord messages (2000-char splitting)
- [ ] Build rich embeds (`discord/embeds/`)
- [ ] Implement shared state bridge (`bridge/discord-forwarder.ts`)

### AIRI References

| Ash File | AIRI Reference |
|---|---|
| `discord/index.ts` | `services/discord-bot/src/adapters/airi-adapter.ts` |
| `discord/commands/` | `services/discord-bot/src/bots/discord/commands/` |

### Slash Commands

| Command | Description | Response |
|---|---|---|
| `/ping` | Health check | "Pong! Latency: Xms" |
| `/status` | Bot status | Embed: position, health, food, game mode, activity |
| `/team` | Current team | Embed: 6 Pokémon with types, HP, moves, level |
| `/catches` | Recent catches | Embed: last 10 caught Pokémon with timestamps |
| `/battle` | Battle state | Embed: active Pokémon, opponent, available moves |

### Message Flow

```
Discord message (mention/DM)
  → discord/index.ts captures MessageCreate
  → emit('discord:message', channelId, userId, content)
  → brain processes, generates response
  → emit('brain:chat_discord', channelId, message)
  → discord sends to channel (chunked if >2000 chars)
```

---

## Step 7: Voice Chat (Days 25-28)

### Tasks

- [ ] Implement voice manager (`discord/voice/manager.ts`) — join/leave channels
- [ ] Implement TTS pipeline (`discord/voice/tts.ts`) — Brain text → speech → Discord
- [ ] Implement STT pipeline (`discord/voice/stt.ts`) — Discord audio → text → Brain
- [ ] Add `/summon` command to join voice
- [ ] Add `/dismiss` command to leave voice

### AIRI References

| Ash File | AIRI Reference |
|---|---|
| `discord/voice/manager.ts` | `services/discord-bot/src/adapters/airi-adapter.ts` (voice section) |
| `discord/voice/tts.ts` | `services/discord-bot/src/pipelines/tts.ts` |

---

## Step 8: Integration + Polish (Days 29-35)

### Tasks

- [ ] End-to-end testing: Discord → Brain → MC → Discord
- [ ] Test Cobblemon command flow
- [ ] Polish system prompt with battle strategy knowledge
- [ ] Add error recovery and reconnection for all components
- [ ] Add logging throughout
- [ ] Write README with setup instructions
- [ ] Create example `.env` file

---

## Deliverables

At the end of Phase 1, Ash can:
- [x] Connect to a Fabric 1.20.1 Minecraft server with Cobblemon
- [x] Navigate, mine, craft, and fight (vanilla MC)
- [x] Manage a Pokémon team via server commands
- [x] Make intelligent decisions about team composition and type matchups
- [x] Chat on Discord via slash commands and messages
- [x] Show team status, catches, and battle info via rich embeds
- [x] Participate in voice channels with TTS/STT
- [x] Run autonomously with LLM-driven behavior
