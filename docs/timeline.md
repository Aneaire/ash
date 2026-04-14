# Timeline

## Phase 1: MVP (5-6 weeks)

### Week 1: Project Foundation

| Days | Task | Files |
|---|---|---|
| 1-2 | Project scaffold, config, env validation | `package.json`, `tsconfig.json`, `src/config.ts`, `src/index.ts` |
| 3-4 | Minecraft bot core — Mineflayer wrapper, lifecycle, plugins | `src/minecraft/index.ts`, `src/minecraft/runtime.ts` |
| 5-7 | Basic MC skills — movement, inventory, crafting, world queries | `src/minecraft/skills/*.ts` |

### Week 2: Brain Core

| Days | Task | Files |
|---|---|---|
| 8-9 | Event bus + perception pipeline | `src/perception/event-bus.ts`, `src/perception/minecraft-events.ts` |
| 10-11 | LLM client + retry/backoff | `src/brain/llm.ts` |
| 12-14 | JS sandbox (isolated-vm) + tool bridge | `src/brain/planner.ts` |

### Week 3: Brain Completion

| Days | Task | Files |
|---|---|---|
| 15-16 | Context builder + system prompt | `src/brain/context-builder.ts`, `src/brain/prompts/system-prompt.md` |
| 17-18 | Action definitions (vanilla MC) with Zod schemas | `src/brain/actions/minecraft.ts` |
| 19-21 | Brain orchestration loop (event queue, budget guards, conversation) | `src/brain/index.ts` |

### Week 4: Cobblemon Integration

| Days | Task | Files |
|---|---|---|
| 22-23 | Cobblemon command bridge + output parsing | `src/minecraft/cobblemon/commands.ts`, `src/minecraft/cobblemon/types.ts` |
| 24-25 | Cobblemon actions + knowledge base | `src/brain/actions/cobblemon.ts`, `src/minecraft/cobblemon/knowledge/` |
| 26-28 | Game data files (type chart, moves, spawns) | `data/*.json` |

### Week 5: Discord Bot

| Days | Task | Files |
|---|---|---|
| 29-30 | Discord client setup + slash commands | `src/discord/index.ts`, `src/discord/commands/` |
| 31-33 | Rich embeds + shared state bridge | `src/discord/embeds/`, `src/bridge/state.ts`, `src/bridge/discord-forwarder.ts` |
| 34-35 | Message handling (inbound/outbound) | `src/bridge/mc-forwarder.ts` |

### Week 6: Voice + Polish

| Days | Task | Files |
|---|---|---|
| 36-38 | Voice TTS/STT pipeline | `src/discord/voice/` |
| 39-42 | Integration testing, bug fixes, polish | All files |
| | Write README, example .env | `README.md`, `.env.example` |

---

## Phase 2: Fabric Bridge (5-8 weeks)

### Week 7-8: Fabric Mod Foundation

| Days | Task | Files |
|---|---|---|
| 43-49 | Fabric mod scaffold (Gradle, Fabric 1.20.1, Cobblemon dep) | `fabric-mod/build.gradle`, `fabric-mod/src/main/kotlin/ash/bridge/AshBridgeMod.kt` |
| 50-56 | WebSocket server in mod | `fabric-mod/src/main/kotlin/ash/bridge/websocket/` |

### Week 8-10: Cobblemon Hooks

| Days | Task | Files |
|---|---|---|
| 57-63 | Battle event hooks + serialization | `fabric-mod/src/main/kotlin/ash/bridge/cobblemon/EventSubscriber.kt`, `BattleBridge.kt` |
| 64-70 | Entity tracker + spawn/despawn events | `EntityTracker.kt` |
| 71-77 | Catch handler + ball throwing | `CatchHandler.kt` |
| 78-84 | Party bridge + level/evolution events | `PartyBridge.kt` |

### Week 11-12: Ash Client Integration

| Days | Task | Files |
|---|---|---|
| 85-91 | WebSocket client in Ash, replace Phase 1 actions | `src/minecraft/cobblemon/fabric-bridge.ts` |
| 92-98 | New perception events + brain actions | `src/perception/cobblemon-events.ts`, `src/brain/actions/cobblemon.ts` (updated) |
| 99-105 | Updated system prompt, Discord battle embeds, testing | `src/brain/prompts/system-prompt.md`, `src/discord/embeds/battle-embed.ts` |

---

## Total Estimate

| Phase | Weeks | Description |
|---|---|---|
| Phase 1 | 5-6 | Full MVP: MC bot + Cobblemon commands + Discord + voice |
| Phase 2 | 5-8 | Fabric mod for real-time battles + catching + entity tracking |
| **Total** | **10-14** | Full Ash experience |

## Milestones

| # | Milestone | Target |
|---|---|---|
| M1 | Minecraft bot connects, moves, mines, crafts | Week 1 |
| M2 | Brain reasons, generates plans, executes actions | Week 3 |
| M3 | Cobblemon command integration working | Week 4 |
| M4 | Discord bot responds, shows team/status | Week 5 |
| M5 | Voice chat operational | Week 6 |
| **Phase 1 Complete** | Ash plays Minecraft, manages team, talks on Discord | Week 6 |
| M6 | Fabric mod connects, streams battle events | Week 9 |
| M7 | Real-time battles with move selection | Week 11 |
| M8 | Authentic Pokémon catching | Week 12 |
| **Phase 2 Complete** | Full Cobblemon gameplay experience | Week 14 |
