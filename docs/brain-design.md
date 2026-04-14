# Brain Design

## Overview

Ash's brain is a **cognitive engine** inspired by AIRI's Minecraft service architecture. It receives events from Minecraft and Discord, reasons about them using an LLM, generates JavaScript action plans, and executes them in a sandboxed environment.

## Architecture

```
┌──────────────────────────────────────────────┐
│                  Brain                        │
│                                               │
│  ┌─────────────┐    ┌──────────────────────┐ │
│  │ Event Queue  │───►│ Context Builder      │ │
│  │ (priority)   │    │ - self state         │ │
│  └─────────────┘    │ - world snapshot     │ │
│                      │ - team/battle state  │ │
│                      │ - conversation hist  │ │
│                      └──────────┬───────────┘ │
│                                 │              │
│                      ┌──────────▼───────────┐ │
│                      │ LLM Client           │ │
│                      │ - system prompt      │ │
│                      │ - messages array     │ │
│                      │ - retry/backoff      │ │
│                      └──────────┬───────────┘ │
│                                 │              │
│                      ┌──────────▼───────────┐ │
│                      │ JS Sandbox           │ │
│                      │ - isolated-vm        │ │
│                      │ - tool bridge        │ │
│                      │ - query DSL          │ │
│                      │ - 5 tool calls/turn  │ │
│                      │ - 750ms timeout      │ │
│                      └──────────┬───────────┘ │
│                                 │              │
│                      ┌──────────▼───────────┐ │
│                      │ Action Router        │ │
│                      │ - sync → immediate   │ │
│                      │ - async → queue      │ │
│                      │ - max 5 concurrent   │ │
│                      └──────────────────────┘ │
└──────────────────────────────────────────────┘
```

## Components

### Event Queue

Priority-sorted queue that determines which events the brain processes first.

| Priority | Event Type | Examples |
|---|---|---|
| 1 (highest) | Player chat | "Ash, catch that Pikachu!" |
| 2 | Danger | Low health, under attack |
| 3 | Cobblemon events | Wild Pokémon spawned, battle turn |
| 4 | Perception changes | Entity movement, time change |
| 5 | Feedback | Action completed, action failed |
| 6 (lowest) | No-action followup | Continue reasoning from previous turn |

### LLM Client

```typescript
interface LLMClient {
  chat(messages: Array<{ role: string, content: string }>): Promise<string>
  abort(): void
}

interface LLMConfig {
  baseUrl: string
  apiKey: string
  model: string
  maxTokens?: number
  temperature?: number
}
```

Features:
- Retry up to 3 attempts with exponential backoff
- Abort support (for pause/stop)
- Rate limit detection (429 responses)
- Token usage tracking

### Context Builder

Constructs the user message for each LLM turn:

```
[SELF] HP: 20/20, Food: 18/20, Pos: (120, 64, -45), Holding: iron_pickaxe
[TEAM] Charizard L36 (85/120 HP), Pikachu L12 (35/40 HP)
[BATTLE] None
[INVENTORY] iron_pickaxe x1, cobblestone x32, oak_planks x16, poke_ball x5
[NEARBY] Players: Alex (12 blocks), Bob (30 blocks)
[PERCEPTION] Alex said: "Ash, catch that Pikachu!"
[PREV_ACTION] None
[QUEUE] empty
```

### JS Sandbox (isolated-vm)

The sandbox provides a safe execution environment for LLM-generated JavaScript:

**Globals provided:**
- `self` — Bot state (position, health, food, held item)
- `team` — Current Pokémon team (species, level, HP, moves, types)
- `battleState` — Active battle info (null if no battle)
- `inventory` — Inventory summary
- `environment` — Nearby entities, time, weather
- `event` — Current triggering event
- `query` — Read-only query DSL (blocks, entities, inventory)
- `mem` — Persistent cross-turn memory object
- `patterns` — Known action patterns/recipes
- `history` — Conversation history search

**Tool functions (max 5 per turn):**
- All vanilla MC actions (chat, goTo, collect, craft, etc.)
- All Cobblemon actions (catch, heal, teachMove, levelUp, etc.)
- `log(...)` — Debug logging
- `notifyDiscord(channelId, message)` — Send to Discord
- `updateContext(text, tags)` — Update shared state summary

**Constraints:**
- 750ms execution timeout
- 32MB memory limit
- Max 5 tool calls per turn
- No filesystem access
- No network access (tools are bridged)

### Action Router

After sandbox execution:

1. **Sync actions** (chat, skip, giveUp) — execute immediately
2. **Async actions** (goTo, collect, catch) — add to FIFO action queue
3. **Query results** — stored as return value for next turn

Action queue:
- Max 5 total (1 executing + 4 pending)
- FIFO ordering
- New actions rejected when full (must `stop()` first)
- Completion/failure generates feedback event

### Budget Guards

**No-action budget**: After eval-only turns (no tools called), a budget counter decrements. When exhausted, the brain must either act or giveUp.

- Default budget: 3 turns
- Max budget: 8 turns
- Resets on player chat

**Error burst guard**: If N consecutive turns produce errors, force a giveUp.

- Threshold: 3 consecutive errors
- Action: emit `[ERROR_BURST_GUARD]`, brain must giveUp

### Conversation History

- Capped at ~200 messages
- System prompt is always first
- Oldest messages trimmed when cap exceeded
- Each turn adds user message + assistant response

## System Prompt Structure

```
# Role Definition
You are Ash, an autonomous Pokémon trainer playing Minecraft with Cobblemon.

## Self-Knowledge & Capabilities
- Stateful existence with memory
- Interruption handling
- Perception of environment
- JS runtime with tools

## Pokémon Knowledge
### Type Chart
(normal → fire → water → electric → grass → ice → fighting → poison → ...)
(Accurate type effectiveness chart)

### Battle Strategy
- Type matchups matter: super effective = 2x, not very effective = 0.5x
- Switch when at type disadvantage
- Use status moves strategically
- Preserve PP for important moves

### Catching Guidelines
- Weaken target first (lower HP = higher catch rate)
- Use better balls for harder catches
- Don't waste balls on easy catches

## Available Tools
{{toolsFormatted}}

## Query DSL
- query.self(), query.blocks(), query.entities(), query.inventory()
- query.team(), query.battleState(), query.nearbyPokemon()

## Response Format
JavaScript only. No markdown fences.
Maximum 5 tool calls per turn.

## Rules
- Prioritize catching new species
- Heal before exploring dangerous areas
- Report rare finds to Discord
- Chat discipline: no spam, respond meaningfully
```

## Brain Lifecycle

```typescript
interface Brain {
  init(): void
  destroy(): void
  pushEvent(event: AshEvent): void
  togglePaused(): boolean
  getReplState(): BrainReplState
}
```

States:
- `idle` — Waiting for events
- `processing` — Building context, calling LLM
- `executing` — Running sandbox, dispatching actions
- `paused` — Ignoring all events until resumed

## Differences from AIRI's Brain

| Aspect | AIRI Brain | Ash Brain |
|---|---|---|
| Priority events | 4 levels | 6 levels (added cobblemon + discord) |
| Query DSL | blocks, entities, inventory, map, gaze | + team, battleState, nearbyPokemon |
| Tool limit | 5/turn | 5/turn (same) |
| Memory | `mem` object | `mem` + `mem.team` + `mem.pokedex` |
| Communication | notifyAiri() | notifyDiscord(), chat() |
| Cobblemon awareness | None | Full type chart, battle strategy |
| Action queue | 5 max | 5 max (same) |
