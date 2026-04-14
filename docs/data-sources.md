# Cobblemon Game Data

## Type Chart

18 Pokémon types with effectiveness relationships. Ash needs this data for:
- LLM system prompt (battle strategy)
- Battle action selection logic
- Discord embed type indicators

### Type Effectiveness Format

```typescript
interface TypeChart {
  attack: Record<Type, Record<Type, Effectiveness>>
}

type Type = 'normal' | 'fire' | 'water' | 'electric' | 'grass' | 'ice'
           | 'fighting' | 'poison' | 'ground' | 'flying' | 'psychic'
           | 'bug' | 'rock' | 'ghost' | 'dragon' | 'dark' | 'steel' | 'fairy'

type Effectiveness = 2 | 1 | 0.5 | 0

// Example:
// fire vs grass = 2 (super effective)
// fire vs water = 0.5 (not very effective)
// fire vs fire = 0.5
// ghost vs normal = 0 (no effect)
```

### Data Source

The type chart should be stored as a JSON file and loaded at startup.

Sources for complete type chart data:
- Cobblemon source code (Kotlin enum with effectiveness table)
- Bulbapedia/Serebii type chart
- PokeAPI (https://pokeapi.co/api/v2/type/{id}/)

### File: `data/type-chart.json`

Complete 18×18 matrix. Must include:
- Super effective (2x) relationships
- Not very effective (0.5x) relationships
- No effect (0x) relationships
- Default (1x) when not listed

### File: `data/type-emojis.json`

Discord emoji mappings for each type:
```json
{
  "normal": "⚪",
  "fire": "🔴",
  "water": "🔵",
  "electric": "🟡",
  "grass": "🟢",
  "ice": "🧊",
  "fighting": "🥊",
  "poison": "🟣",
  "ground": "🟤",
  "flying": "🌪️",
  "psychic": "🟣",
  "bug": "🐛",
  "rock": "🪨",
  "ghost": "👻",
  "dragon": "🐉",
  "dark": "🌑",
  "steel": "⚙️",
  "fairy": "🧚"
}
```

---

## Move Database

### What Ash Needs

For each move Ash's Pokémon might use:
- Name
- Type
- Power (or null for status moves)
- Accuracy
- PP (power points)
- Category (physical, special, status)
- Effect description (brief)

### File: `data/moves.json`

```typescript
interface MoveData {
  name: string           // "Flamethrower"
  type: Type             // "fire"
  category: 'physical' | 'special' | 'status'
  power: number | null   // 90
  accuracy: number       // 100
  pp: number             // 15
  effect: string         // "Has 10% chance to burn"
}
```

### Scope

Start with Generation 1-5 moves that appear in Cobblemon. Cobblemon implements a subset of all Pokémon moves. Check Cobblemon's move implementation directory for the actual available moves.

**Cobblemon move source**: `common/src/main/kotlin/com/cobblemon/mod/common/battles/moves/`

### Priority Moves for Initial Data

Focus on commonly used moves first:
- STAB moves (Same Type Attack Bonus) for common Pokémon
- Status moves (Thunder Wave, Toxic, etc.)
- Recovery moves (Rest, Recover, etc.)
- Entry hazards (Stealth Rock, Spikes)
- High-power moves (Hydro Pump, Thunder, Fire Blast, Blizzard)

---

## Spawn Tables

### What Ash Needs

For deciding where to hunt specific Pokémon:
- Which species spawn in which biomes
- Time of day restrictions
- Weather conditions
- Rarity/weight
- Level range

### File: `data/spawn-tables.json`

```typescript
interface SpawnEntry {
  species: string          // "pikachu"
  biomes: string[]         // ["forest", "plains"]
  timeRange?: string       // "day" | "night" | "dawn" | "dusk" | "any"
  weather?: string[]       // ["clear", "rain", "thunder"]
  rarity: 'common' | 'uncommon' | 'rare' | 'ultra-rare' | 'legendary'
  levelRange: [number, number]  // [3, 15]
  conditions?: string[]    // ["on_sand", "near_water", "in_trees"]
}
```

### Data Source

Cobblemon defines spawns via datapacks. Check:
- Default Cobblemon spawn pool: `common/src/main/resources/data/cobblemon/spawn_pool/`
- Each JSON file defines a spawn pool with conditions

### Biome Mapping

Minecraft biomes that matter for Cobblemon spawns:
- `forest`, `birch_forest`, `dark_forest` — Bug, Grass, Flying types
- `plains`, `sunflower_plains` — Normal, Flying types
- `desert` — Ground, Rock, Fire types
- `ocean`, `river`, `beach` — Water types
- `mountains`, `jagged_peaks` — Flying, Rock, Ice types
- `swamp` — Poison, Water, Grass types
- `jungle` — Bug, Grass, Poison types
- `taiga`, `snowy_taiga` — Ice, Steel types
- `nether` — Fire, Ghost, Dark types
- `end` — Dragon, Psychic types

---

## Pokémon Base Stats

### File: `data/pokemon-stats.json`

```typescript
interface PokemonStats {
  species: string
  nationalPokedexNumber: number
  types: Type[]
  baseStats: {
    hp: number
    attack: number
    defense: number
    specialAttack: number
    specialDefense: number
    speed: number
  }
  abilities: string[]
  hiddenAbility?: string
  catchRate: number       // 0-255
  baseFriendship: number
  growthRate: string      // "medium_fast", "medium_slow", etc.
  evolutionChain?: Array<{
    to: string
    condition: string     // "level_16", "use_fire_stone", etc.
  }>
}
```

### Data Source

- PokeAPI: https://pokeapi.co/api/v2/pokemon/{id}/
- Cobblemon species definitions: `common/src/main/kotlin/com/cobblemon/mod/common/pokemon/`

---

## Evolution Data

### File: `data/evolutions.json`

```typescript
interface EvolutionData {
  from: string
  to: string
  conditions: Array<{
    type: 'level' | 'item' | 'trade' | 'friendship' | 'time' | 'biome' | 'move'
    value?: string | number
  }>
}
```

---

## Items (Cobblemon-specific)

### File: `data/cobblemon-items.json`

```typescript
interface CobblemonItem {
  name: string
  category: 'pokeball' | 'medicine' | 'berry' | 'tm' | 'held' | 'evolution_stone' | 'misc'
  effect?: string
  craftable?: {
    recipe: Array<{ item: string, count: number }>
    station?: string     // "crafting_table"
  }
}
```

Key items Ash needs to know about:
- **Poké Balls**: Poké Ball, Great Ball, Ultra Ball, Master Ball, Apricorn variants
- **Medicine**: Potion, Super Potion, Hyper Potion, Max Potion, Revive, etc.
- **Berries**: Oran, Sitrus, Leppa, etc.
- **Evolution Stones**: Fire Stone, Water Stone, Thunder Stone, Leaf Stone, Moon Stone, etc.
- **Held Items**: Choice items, Leftovers, etc.
- **TMs**: Teach specific moves

### Crafting

Cobblemon adds crafting recipes for Poké Balls using apricorns:
- Red Apricorn → Poke Ball disc
- Blue Apricorn → Great Ball disc
- Yellow Apricorn → Ultra Ball disc
- Iron Base + Ball Disc → Poké Ball

---

## Data Loading Strategy

```typescript
// src/minecraft/cobblemon/knowledge/loader.ts

async function loadGameData() {
  const typeChart = await Bun.file('data/type-chart.json').json()
  const moves = await Bun.file('data/moves.json').json()
  const spawns = await Bun.file('data/spawn-tables.json').json()
  const stats = await Bun.file('data/pokemon-stats.json').json()
  const evolutions = await Bun.file('data/evolutions.json').json()
  const items = await Bun.file('data/cobblemon-items.json').json()

  return { typeChart, moves, spawns, stats, evolutions, items }
}
```

Loaded once at startup, cached in memory, passed to context builder and brain.

---

## Data Generation Scripts

Consider writing scripts to pull data from PokeAPI and Cobblemon source:

```bash
bun run scripts/fetch-data.ts
# - Fetches from PokeAPI
# - Reads Cobblemon spawn pool JSONs
# - Generates data/*.json files
```
