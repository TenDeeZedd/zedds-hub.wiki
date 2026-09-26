For modpack makers and datapack authors: most lists and numbers of the mod live in data, not in code.

## Tags
| Tag | Default | Used for |
|---|---|---|
| `#zedds_cheesemaking:heat_sources` (blocks) | fire, campfire, lava, magma block, lava cauldron | heating a Curdling Vat; slowing aging down. A block with a `lit` property (like a campfire) only counts while lit. |
| `#zedds_cheesemaking:cold_sources` (blocks) | ice, packed ice, blue ice | speeding aging up |
| `#zedds_cheesemaking:curdling_agents` (items) | bone meal | what curdles the milk in a vat |
| `#zedds_cheesemaking:cheese_wax` (items) | honeycomb | what waxes a young cheese |
| `#zedds_cheesemaking:mouse_food` (items) | cheese | what lures mice, what they eat off the ground and what befriends them |
| `#zedds_woodenbucket:milkable` (entity types) | cow, mooshroom, goat | what the Wooden Bucket can milk |

Cheese is also in the common tags `#c:foods/cheese` (and so `#c:foods`) and `#c:cheeses`.

## Cheese aging
`data/zedds_cheesemaking/cheese_aging/cheese.json`:

```json
{
  "stage1_duration": { "type": "uniform", "min_inclusive": 18000, "max_inclusive": 30000 },
  "stage2_duration": { "type": "uniform", "min_inclusive": 18000, "max_inclusive": 30000 },
  "heat_speed_modifier": -0.33,
  "cold_speed_modifier": 0.25,
  "max_light": 7
}
```

- `stage1_duration`, `stage2_duration`: how long each stage takes, in ticks (24000 = one Minecraft day), rolled once per cheese.
- `heat_speed_modifier`, `cold_speed_modifier`: added to the base speed (1.0) when heat or cold is near.
- `max_light`: above this light level, aging stops.

## Mouse spawning
Mice are added to overworld biomes by the NeoForge biome modifier `data/zedds_cheesemaking/neoforge/biome_modifier/mouse.json` (weight 10, groups of 1 to 2). Where exactly they may appear (dark, no cats nearby, forest, village or no sky) is decided by the mod itself.
