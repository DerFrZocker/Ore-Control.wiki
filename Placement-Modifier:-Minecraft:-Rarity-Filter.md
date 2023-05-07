#### Table of Contents

1. [Description](#description)
2. [Settings](#Settings)
    1. [Chance](#chance)
3. [Example Settings](#example-settings)
4. [File Configuration](#file-configuration)

## Description

**Key:** `minecraft:rarity_filter`

The rarity filter placement modifier can be used when a feature should only rarely be placed and once a chunk is still
too often. Currently only four features use this placement modifier in vanilla. Which are large diamonds, upper
andesite, upper diorite and upper granit.

## Settings

### Chance

**Value-Type:** [Integer](https://github.com/DerFrZocker/Ore-Control/wiki/Value-Type:-Integer)
<br>
**Value-Range:** [0, ∞)

The chance determines how often a feature should be placed, the chance is used as "on average once every". Meaning the
higher the number the rarer the feature will appear in the world.

## Example Settings

| Feature                        | Chance |
|--------------------------------|:------:|
| `minecraft:ore_diamond_large`  |   9    |
| `minecraft:ore_andesite_upper` |   6    |
| `minecraft:ore_diorite_upper`  |   6    |
| `minecraft:ore_granite_upper`  |   6    |

## File Configuration

**Configuration**

```json
"chance": <integer value>,
"placement_modifier_type": "minecraft:rarity_filter"
```

**Full Example**

```json
"placement_modifier_configurations": [
  {
    "chance": {
      "chance_type": "feature:fixed_double_to_integer",
      "value": 6.0
    },
    "placement_modifier_type": "minecraft:rarity_filter"
  }
]
```