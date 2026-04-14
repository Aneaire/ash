# AIRI Codebase References

Files in the AIRI monorepo that Ash should reference when implementing similar features.

## Critical References

### Minecraft Bot Core

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| `minecraft/runtime.ts` | `services/minecraft/src/minecraft-bot-runtime.ts` | Bot lifecycle: connect, reconnect, update config, stop |
| `minecraft/index.ts` | `services/minecraft/src/libs/mineflayer/core.ts` | Mineflayer wrapper: plugin management, commands, tick loop, interrupt, death/respawn, time events |
| `minecraft/plugins/` | `services/minecraft/src/libs/mineflayer/plugin.ts` | Plugin interface (created, spawned, beforeCleanup hooks) |
| `config.ts` | `services/minecraft/src/composables/config.ts` | Zod schema for env config, defaults, validation |

### Skills (Port Directly)

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| `skills/movement.ts` | `services/minecraft/src/skills/movement.ts` | goToPosition, goToPlayer, goToNearestBlock, followPlayer |
| `skills/combat.ts` | `services/minecraft/src/skills/combat.ts` | attackNearest, attackEntity, defendSelf |
| `skills/crafting.ts` | `services/minecraft/src/skills/crafting.ts` | craftRecipe, smeltItem, clearNearestFurnace |
| `skills/inventory.ts` | `services/minecraft/src/skills/inventory.ts` | equip, discard, giveToPlayer, consume |
| `skills/world.ts` | `services/minecraft/src/skills/world.ts` | getNearestBlocks, getNearbyEntities, getInventoryCounts |
| `skills/blocks.ts` | `services/minecraft/src/skills/blocks.ts` | placeBlock with raycasting |
| `skills/containers.ts` | `services/minecraft/src/skills/containers.ts` | withContainer, withFurnace |
| `skills/patched-goto.ts` | `services/minecraft/src/skills/patched-goto.ts` | ETA-based timeout, stagnation detection |

### Brain Architecture

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| `brain/index.ts` | `services/minecraft/src/cognitive/conscious/brain.ts` | Event queue, LLM lifecycle, safety guards, conversation history, action queue management |
| `brain/planner.ts` | `services/minecraft/src/cognitive/conscious/js-planner.ts` | Sandbox setup, tool bridge protocol, query DSL bootstrap, execution lifecycle |
| `brain/llm.ts` | `services/minecraft/src/cognitive/conscious/llm-agent.ts` | LLM client wrapper with abort/timeout |
| `brain/context-builder.ts` | `services/minecraft/src/cognitive/conscious/context-view.ts` | Build text context from world state |
| `brain/prompts/system-prompt.md` | `services/minecraft/src/cognitive/conscious/prompts/brain-prompt.md` | System prompt structure, tool formatting, response format rules |

### Actions

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| `brain/actions/minecraft.ts` | `services/minecraft/src/cognitive/action/llm-actions.ts` | All 22 action definitions with Zod schemas |
| `brain/actions/registry.ts` | `services/minecraft/src/cognitive/action/action-registry.ts` | Action validation, dispatch, schema checking |
| `brain/actions/executor.ts` | `services/minecraft/src/cognitive/action/task-executor.ts` | Action lifecycle events (started, completed, failed) |

### Event System

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| `perception/event-bus.ts` | `services/minecraft/src/cognitive/event-bus.ts` | Typed pub/sub, pattern matching, traced events, deep freeze |
| `perception/minecraft-events.ts` | `services/minecraft/src/cognitive/perception/events/` | Event definitions for entity moved, damage, arm swing, sneak, system messages |
| `perception/rules/` | `services/minecraft/src/cognitive/perception/rules/` | YAML rule engine, temporal detectors |

### Reflex Behaviors

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| `minecraft/reflex.ts` | `services/minecraft/src/cognitive/reflex/reflex-manager.ts` | Reflex coordination, mode selection |
| `minecraft/reflex-gaze.ts` | `services/minecraft/src/cognitive/reflex/behaviors/idle-gaze.ts` | Idle gaze behavior pattern |
| `minecraft/reflex-context.ts` | `services/minecraft/src/cognitive/reflex/context.ts` | Reactive context with alien-signals |

### Discord Bot

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| `discord/index.ts` | `services/discord-bot/src/adapters/airi-adapter.ts` | Discord client setup, event routing, message forwarding, response handling, 2000-char splitting |
| `discord/commands/` | `services/discord-bot/src/bots/discord/commands/` | Slash command registration pattern |
| `discord/voice/` | `services/discord-bot/src/pipelines/tts.ts` | TTS pipeline |
| `discord/voice/manager.ts` | `services/discord-bot/src/adapters/airi-adapter.ts` (voice section) | Voice channel join/leave |

### DI / Container

| Ash Target | AIRI File | What to Reference |
|---|---|---|
| (skip DI, use simple imports) | `services/minecraft/src/cognitive/container.ts` | Understand how AIRI wires things, but Ash uses simpler module pattern |

## Patterns to Adopt

1. **Zod schemas for all actions** — Every action has a Zod schema for params validation
2. **EventEmitter3 for event bus** — Lightweight, typed pub/sub
3. **Valibot for config validation** — Or use Zod (both work, Zod is already used for actions)
4. **Action interface** — `{ name, description, execution, schema, perform }` pattern
5. **Budget guards** — no-action budget, error burst guard to prevent infinite loops
6. **Priority event queue** — Player chat > danger > perception > feedback
7. **Evaluate-then-act pattern** — Read state first turn, act second turn
8. **2000-char Discord splitting** — Split at last newline before limit

## Patterns to Change for Bun

1. **No tsx needed** — Bun runs TypeScript natively
2. **No Awilix DI** — Use simple module imports with top-level await
3. **Bun APIs** — Use `Bun.env` instead of `process.env`, `Bun.file()` for file I/O
4. **Built-in test runner** — `bun test` instead of Vitest (or keep Vitest if preferred)
5. **Built-in bundler** — `Bun.build()` if needed for the Fabric mod client

## Patterns to Skip

1. **AIRI server connection** — Ash doesn't use server-sdk, has its own LLM
2. **Plugin protocol** — No need for Eventa/IPC, Ash is a single process
3. **Debug MCP server** — Can add later if needed, not MVP
4. **Prismarine viewer** — Nice to have, not required for Discord gameplay
5. **YAML rule engine** — Simplify perception to direct event subscriptions
6. **Awilix DI container** — Overkill for a single-process app
