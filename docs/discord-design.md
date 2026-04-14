# Discord Bot Design

## Overview

Ash's Discord bot is built on **discord.js v14** and serves as the primary user interface. It handles slash commands, message forwarding, rich embeds, and voice chat.

## Client Setup

```typescript
import { Client, GatewayIntentBits } from 'discord.js'

const client = new Client({
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.MessageContent,
    GatewayIntentBits.GuildVoiceStates,
    GatewayIntentBits.DirectMessages,
  ],
})
```

## Slash Commands

### `/ping`
Health check. Returns latency.

### `/status`
Shows current Minecraft bot status.
- Position, health, food, game mode
- Current activity (exploring, battling, idle)
- Online duration

### `/team`
Shows current Pokémon team as rich embed.
- Up to 6 Pokémon with sprites (if available) or emoji
- Each shows: species, level, HP bar, types, moves

### `/catches`
Recent catch log.
- Last 10 caught Pokémon
- Species, level, caught at (relative time)
- Total catch count

### `/battle`
Current battle state (if in battle).
- Active Pokémon with HP
- Opponent Pokémon with HP
- Turn number
- Available moves

### `/summon`
Join a voice channel. Ash enters the channel for voice chat.

### `/dismiss`
Leave voice channel.

## Rich Embeds

### Team Embed

```
┌─────────────────────────────────────────┐
│  🎒 Ash's Team                          │
│                                          │
│  🔥 Charizard  Lv.36                    │
│  HP: ████████░░ 85/120                  │
│  Fire/Flying | Flamethrower, Air Slash,  │
│  Dragon Claw, Slash                      │
│                                          │
│  ⚡ Pikachu  Lv.12                      │
│  HP: ██████████ 35/40                   │
│  Electric | Thunder Shock, Quick Attack  │
│                                          │
│  ... (up to 6 Pokémon)                  │
│                                          │
│  📦 PC Storage: 23 Pokémon              │
│  🏆 Total Caught: 45                    │
└─────────────────────────────────────────┘
```

### Battle Embed

```
┌─────────────────────────────────────────┐
│  ⚔️ Battle! Turn 3                       │
│                                          │
│  🔥 Charizard Lv.36 vs 🌿 Venusaur Lv.40│
│                                          │
│  Charizard: ████████░░ 85/120 (71%)     │
│  Venusaur: ██████░░░░ 72/130 (55%)      │
│                                          │
│  Available Moves:                        │
│  1. Flamethrower (Fire, 90 pow) ✅ SE   │
│  2. Air Slash (Flying, 75 pow)           │
│  3. Dragon Claw (Dragon, 80 pow)         │
│  4. Slash (Normal, 70 pow)               │
│                                          │
│  💡 Flamethrower is super effective!     │
└─────────────────────────────────────────┘
```

### Status Embed

```
┌─────────────────────────────────────────┐
│  🎮 Ash - Online                        │
│                                          │
│  📍 Position: (120, 64, -45)           │
│  ❤️ Health: 18/20                       │
│  🍖 Food: 16/20                         │
│  🌍 Game Mode: Survival                 │
│  ⏱️ Online for: 2h 34m                  │
│                                          │
│  🎯 Current Task: Exploring forest      │
│  📊 Team: 4/6 Pokémon                   │
└─────────────────────────────────────────┘
```

## Message Handling

### Inbound (Discord → Brain)

```
User sends message mentioning @Ash or DMs Ash
  → Discord client captures MessageCreate
  → Filter out bot's own messages
  → Extract: channelId, userId, username, content, guildId
  → Emit 'discord:message' event
  → Brain processes, generates response
```

### Outbound (Brain → Discord)

```
Brain emits 'brain:chat_discord' with channelId + message
  → Discord client sends to channel
  → If message > 2000 chars, split into chunks
  → Chunk at last newline before 2000 chars
  → Send chunks sequentially with brief delay
```

## Voice Pipeline

### TTS (Text-to-Speech)

```
Brain generates text response
  → TTS service converts to audio
  → Audio encoded as Opus packets
  → @discordjs/voice streams to Discord voice channel
```

Options for TTS:
- OpenAI TTS API (if using OpenAI)
- Local TTS (e.g., Piper, Coqui TTS)
- Edge TTS (free, good quality)

### STT (Speech-to-Text)

```
@discordjs/voice receives audio from Discord
  → Audio decoded from Opus
  → STT service transcribes
  → Text forwarded as 'discord:message' event
  → Brain processes normally
```

Options for STT:
- OpenAI Whisper API
- Local Whisper (whisper.cpp)
- Browser Web Speech API (not applicable here)

### Voice Manager

```typescript
interface VoiceManager {
  joinChannel(channelId: string): Promise<void>
  leaveChannel(): void
  speak(text: string): Promise<void>
  isSpeaking(): boolean
  isInChannel(): boolean
}
```

## Automatic Notifications

Ash proactively sends notifications to a configured Discord channel:

| Event | Notification |
|---|---|
| Pokémon caught | "Caught a wild Pikachu (Lv.12)!" with embed |
| Rare spawn detected | "Rare spawn nearby: Dragonite (Lv.50)!" |
| Battle started | "Battle started vs wild Venusaur!" |
| Battle won | "Battle won! Charizard gained 450 XP" |
| Battle lost | "Battle lost. Heading to healer..." |
| Level up | "Charizard leveled up to 37!" |
| Evolution | "Charmander evolved into Charmeleon!" |
| Death | "Died to a Creeper. Respawning..." |
| New Pokédex entry | "New Pokédex entry: #25 Pikachu!" |

## Configuration Channel

A dedicated Discord channel for Ash status updates (configurable):
- Periodic status embed (every 5 minutes)
- Automatic event notifications
- Not for chat interaction (Ash ignores messages here)

## Discord Bot Events to Handle

| Event | Handler |
|---|---|
| `ready` | Log ready, register slash commands |
| `interactionCreate` | Route slash commands |
| `messageCreate` | Forward mentions/DMs to brain |
| `voiceStateUpdate` | Track voice channel changes |
| `error` | Log and recover |
| `warn` | Log warnings |
