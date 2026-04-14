# Ash

An AI companion focused on **Discord interaction** and **Cobblemon gameplay in Minecraft 1.20.1**.

Built with **Bun + TypeScript** as a standalone project, using AIRI's architecture as a reference.

## Quick Links

| Document | Purpose |
|---|---|
| [docs/architecture.md](docs/architecture.md) | Full architecture diagram, data flow, component responsibilities |
| [docs/cobblemon-integration.md](docs/cobblemon-integration.md) | Phased Cobblemon integration plan (commands → Fabric mod) |
| [docs/phase-1-plan.md](docs/phase-1-plan.md) | Phase 1 MVP: detailed implementation steps and file layout |
| [docs/phase-2-plan.md](docs/phase-2-plan.md) | Phase 2: Fabric bridge mod for full Cobblemon gameplay |
| [docs/brain-design.md](docs/brain-design.md) | Cognitive architecture design (LLM + JS sandbox + actions) |
| [docs/discord-design.md](docs/discord-design.md) | Discord bot design (commands, embeds, voice) |
| [docs/references.md](docs/references.md) | AIRI codebase references to port/adapt |
| [docs/data-sources.md](docs/data-sources.md) | Cobblemon game data needed (type chart, moves, spawns) |
| [docs/fabric-mod-design.md](docs/fabric-mod-design.md) | Fabric WebSocket bridge mod design |
| [docs/dependencies.md](docs/dependencies.md) | All dependencies and why |
| [docs/timeline.md](docs/timeline.md) | Estimated timeline per phase |

## Tech Stack

- **Runtime**: Bun
- **Language**: TypeScript
- **Minecraft**: Mineflayer + prismarine libraries
- **Discord**: discord.js + @discordjs/voice
- **LLM**: OpenAI-compatible API (@xsai/generate-text or direct fetch)
- **Validation**: Zod + Valibot
- **Sandbox**: isolated-vm for JS plan execution

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│  Ash (single Bun process)                                        │
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐   │
│  │ Discord Bot   │    │ Shared State │    │ Minecraft Bot    │   │
│  │ (discord.js)  │◄──►│ (reactive)   │◄──►│ (Mineflayer)     │   │
│  └──────┬───────┘    └──────┬───────┘    └──────┬───────────┘   │
│         └───────────────────┼────────────────────┘                │
│                    ┌────────▼────────┐                            │
│                    │   Event Bus     │                            │
│                    └────────┬────────┘                            │
│                    ┌────────▼────────┐                            │
│                    │     Brain       │                            │
│                    │ - LLM + Sandbox │                            │
│                    │ - Actions       │                            │
│                    └─────────────────┘                            │
└──────────────────────────────────────────────────────────────────┘
```

## Commands

```bash
bun run dev        # Start in development mode
bun run typecheck  # Type checking
bun run lint       # Lint
bun run test       # Run tests
```
