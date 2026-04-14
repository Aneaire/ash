# Dependencies

## Runtime Dependencies

### Core

| Package | Version | Purpose |
|---|---|---|
| `discord.js` | ^14.26 | Discord bot client, slash commands, embeds, message handling |
| `@discordjs/voice` | ^0.18 | Voice channel join/leave, audio streaming |
| `@discordjs/opus` | ^0.10 | Opus encoding for voice audio |
| `mineflayer` | ^4.33 | Minecraft bot client (connect, move, chat, interact) |
| `mineflayer-pathfinder` | ^2.4 | A* pathfinding for movement |
| `mineflayer-collectblock` | ^1.6 | Block collection automation |
| `mineflayer-pvp` | ^1.3 | Combat AI (vanilla) |
| `mineflayer-armor-manager` | ^2.0 | Auto-equip armor |
| `mineflayer-auto-eat` | ^5.0 | Auto-eat food |
| `minecraft-data` | ^3.102 | Minecraft block/item/entity data |
| `vec3` | ^0.2 | 3D vector math (positions, distances) |
| `prismarine-block` | ^1.23 | Block interaction |
| `prismarine-entity` | ^2.6 | Entity interaction |
| `prismarine-item` | ^1.18 | Item manipulation |
| `prismarine-windows` | ^2.10 | Window/container interaction |

### AI / Brain

| Package | Version | Purpose |
|---|---|---|
| `@xsai/generate-text` | latest | OpenAI-compatible LLM text generation |
| `@xsai/shared-chat` | latest | Chat message types |
| `isolated-vm` | ^5.0 | Sandboxed JavaScript execution for LLM plans |
| `zod` | ^3.23 | Action parameter validation schemas |
| `valibot` | ^1.3 | Alternative/validation (used by AIRI for some schemas) |

### Events & State

| Package | Version | Purpose |
|---|---|---|
| `eventemitter3` | ^5.0 | Typed event bus |

### Utilities

| Package | Version | Purpose |
|---|---|---|
| `es-toolkit` | ^1.45 | Lodash-like utility functions (used in AIRI) |
| `nanoid` | latest | Unique ID generation |
| `yaml` | latest | YAML parsing for config/data files |

### Voice (Optional)

| Package | Version | Purpose |
|---|---|---|
| `libsodium-wrappers` | latest | Encryption for Discord voice |
| `ffmpeg-static` | latest | Audio format conversion |

## Dev Dependencies

| Package | Version | Purpose |
|---|---|---|
| `typescript` | ^5.x | Type checking |
| `@types/node` | latest | Node.js types (Bun compatible) |
| `bun-types` | latest | Bun-specific types |
| `eslint` | ^9.x | Linting |
| `vitest` | latest | Testing (optional, can use `bun test`) |

## Why These Choices

### discord.js over alternatives
- Already proven in AIRI's discord-bot service
- Best TypeScript support (written in TS natively)
- Most active maintenance (26k+ stars, regular releases)
- Full Discord API coverage
- Rich ecosystem (@discordjs/voice, builders, etc.)

### mineflayer
- Standard Node.js Minecraft bot library
- Used and battle-tested in AIRI's Minecraft service
- Rich plugin ecosystem (pathfinder, pvp, auto-eat, etc.)
- Supports Minecraft 1.20.1

### @xsai/generate-text
- Lightweight OpenAI-compatible client
- Used in AIRI for LLM calls
- Works with any OpenAI-compatible endpoint (OpenAI, DeepSeek, local Ollama)

### isolated-vm
- Sandboxed V8 execution environment
- Used in AIRI's js-planner for executing LLM-generated JavaScript
- Memory limits, timeout control, no filesystem/network access
- Alternative: QuickJS (smaller but less feature-complete)

### Bun runtime
- Native TypeScript execution (no tsx/ts-node needed)
- Fast startup and execution
- Built-in file I/O, HTTP client, test runner
- Compatible with most Node.js APIs

## Not Using from AIRI

| AIRI Package | Why Skip |
|---|---|
| `@proj-airi/server-sdk` | Ash doesn't connect to AIRI server |
| `@proj-airi/server-shared` | Not needed without server-sdk |
| `@proj-airi/plugin-protocol` | Not needed without AIRI server |
| `@moeru/eventa` | Overkill for single-process app |
| `awilix` (DI) | Bun doesn't need heavy DI |
| `@guiiai/logg` | Can use Bun's built-in console or simpler logger |
