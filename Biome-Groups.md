Biome Groups are collections of multiple biomes under one upper term. Values that are set to biomes are not extra saved. This mean you override values that you set to one biome, if the biome is in the biome Group. When you change multiple biome groups and one biome is in multiple biome groups, than only the last value that was set with a biome group get saved to the biome.

| Biomes / Biome Groups              | `OCEAN` | `PLAINS` | `DESERT` | `MOUNTAINS` | `FOREST` | `TAIGA` | `SWAMP` | `RIVER` | `BEACH` | `JUNGLE` | `SAVANNA` | `BADLANDS` | `HILLS` | `SNOWY` |
|------------------------------------|:-------:|:--------:|:--------:|:-----------:|:--------:|:-------:|:-------:|:-------:|:-------:|:--------:|:---------:|:----------:|:-------:|:-------:|
| `OCEAN`                            | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `PLAINS`                           |         | **X**    |          |             |          |         |         |         |         |          |           |            |         |         |
| `DESERT`                           |         |          | **X**    |             |          |         |         |         |         |          |           |            |         |         |
| `MOUNTAINS`                        |         |          |          | **X**       |          |         |         |         |         |          |           |            |         |         |
| `FOREST`                           |         |          |          |             | **X**    |         |         |         |         |          |           |            |         |         |
| `TAIGA`                            |         |          |          |             |          | **X**   |         |         |         |          |           |            |         |         |
| `SWAMP`                            |         |          |          |             |          |         | **X**   |         |         |          |           |            |         |         |
| `RIVER`                            |         |          |          |             |          |         |         | **X**   |         |          |           |            |         |         |
| `FROZEN_OCEAN`                     | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `FROZEN_RIVER`                     |         |          |          |             |          |         |         | **X**   |         |          |           |            |         |         |
| `SNOWY_TUNDRA`                     |         |          |          |             |          |         |         |         |         |          |           |            |         | **X**   |
| `SNOWY_MOUNTAINS`                  |         |          |          | **X**       |          |         |         |         |         |          |           |            |         | **X**   |
| `MUSHROOM_FIELDS`                  |         |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `MUSHROOM_FIELD_SHORE`             |         |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `BEACH`                            |         |          |          |             |          |         |         |         | **X**   |          |           |            |         |         |
| `DESERT_HILLS`                     |         |          | **X**    |             |          |         |         |         |         |          |           |            | **X**   |         |
| `WOODED_HILLS`                     |         |          |          |             |          |         |         |         |         |          |           |            | **X**   |         |
| `TAIGA_HILLS`                      |         |          |          |             |          | **X**   |         |         |         |          |           |            | **X**   |         |
| `MOUNTAIN_EDGE`                    |         |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `JUNGLE`                           |         |          |          |             |          |         |         |         |         | **X**    |           |            |         |         |
| `JUNGLE_HILLS`                     |         |          |          |             |          |         |         |         |         | **X**    |           |            | **X**   |         |
| `JUNGLE_EDGE`                      |         |          |          |             |          |         |         |         |         | **X**    |           |            |         |         |
| `DEEP_OCEAN`                       | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `STONE_SHORE`                      |         |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `SNOWY_BEACH`                      |         |          |          |             |          |         |         |         | **X**   |          |           |            |         | **X**   |
| `BIRCH_FOREST`                     |         |          |          |             | **X**    |         |         |         |         |          |           |            |         |         |
| `BIRCH_FOREST_HILLS`               |         |          |          |             | **X**    |         |         |         |         |          |           |            | **X**   |         |
| `DARK_FOREST`                      |         |          |          |             | **X**    |         |         |         |         |          |           |            |         |         |
| `SNOWY_TAIGA`                      |         |          |          |             |          | **X**   |         |         |         |          |           |            |         | **X**   |
| `SNOWY_TAIGA_HILLS`                |         |          |          |             |          | **X**   |         |         |         |          |           |            | **X**   | **X**   |
| `GIANT_TREE_TAIGA`                 |         |          |          |             |          | **X**   |         |         |         |          |           |            |         |         |
| `GIANT_TREE_TAIGA_HILLS`           |         |          |          |             |          | **X**   |         |         |         |          |           |            | **X**   |         |
| `WOODED_MOUNTAINS`                 |         |          |          | **X**       |          |         |         |         |         |          |           |            |         |         |
| `SAVANNA`                          |         |          |          |             |          |         |         |         |         |          | **X**     |            |         |         |
| `SAVANNA_PLATEAU`                  |         |          |          |             |          |         |         |         |         |          | **X**     |            |         |         |
| `BADLANDS`                         |         |          |          |             |          |         |         |         |         |          |           | **X**      |         |         |
| `WOODED_BADLANDS_PLATEAU`          |         |          |          |             |          |         |         |         |         |          |           | **X**      |         |         |
| `BADLANDS_PLATEAU`                 |         |          |          |             |          |         |         |         |         |          |           | **X**      |         |         |
| `WARM_OCEAN`                       | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `LUKEWARM_OCEAN`                   | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `COLD_OCEAN`                       | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `DEEP_WARM_OCEAN`                  | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `DEEP_LUKEWARM_OCEAN`              | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `DEEP_COLD_OCEAN`                  | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `DEEP_FROZEN_OCEAN`                | **X**   |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `SUNFLOWER_PLAINS`                 |         | **X**    |          |             |          |         |         |         |         |          |           |            |         |         |
| `DESERT_LAKES`                     |         |          | **X**    |             |          |         |         |         |         |          |           |            |         |         |
| `GRAVELLY_MOUNTAINS`               |         |          |          | **X**       |          |         |         |         |         |          |           |            |         |         |
| `FLOWER_FOREST`                    |         |          |          |             | **X**    |         |         |         |         |          |           |            |         |         |
| `TAIGA_MOUNTAINS`                  |         |          |          | **X**       |          | **X**   |         |         |         |          |           |            |         |         |
| `SWAMP_HILLS`                      |         |          |          |             |          |         | **X**   |         |         |          |           |            | **X**   |         |
| `ICE_SPIKES`                       |         |          |          |             |          |         |         |         |         |          |           |            |         |         |
| `MODIFIED_JUNGLE`                  |         |          |          |             |          |         |         |         |         | **X**    |           |            |         |         |
| `MODIFIED_JUNGLE_EDGE`             |         |          |          |             |          |         |         |         |         | **X**    |           |            |         |         |
| `TALL_BIRCH_FOREST`                |         |          |          |             | **X**    |         |         |         |         |          |           |            |         |         |
| `TALL_BIRCH_HILLS`                 |         |          |          |             |          |         |         |         |         |          |           |            | **X**   |         |
| `DARK_FOREST_HILLS`                |         |          |          |             | **X**    |         |         |         |         |          |           |            | **X**   |         |
| `SNOWY_TAIGA_MOUNTAINS`            |         |          |          | **X**       |          | **X**   |         |         |         |          |           |            |         | **X**   |
| `GIANT_SPRUCE_TAIGA`               |         |          |          |             |          | **X**   |         |         |         |          |           |            |         |         |
| `GIANT_SPRUCE_TAIGA_HILLS`         |         |          |          |             |          | **X**   |         |         |         |          |           |            | **X**   |         |
| `MODIFIED_GRAVELLY_MOUNTAINS`      |         |          |          | **X**       |          |         |         |         |         |          |           |            |         |         |
| `SHATTERED_SAVANNA`                |         |          |          |             |          |         |         |         |         |          | **X**     |            |         |         |
| `SHATTERED_SAVANNA_PLATEAU`        |         |          |          |             |          |         |         |         |         |          | **X**     |            |         |         |
| `ERODED_BADLANDS`                  |         |          |          |             |          |         |         |         |         |          |           | **X**      |         |         |
| `MODIFIED_WOODED_BADLANDS_PLATEAU` |         |          |          |             |          |         |         |         |         |          |           | **X**      |         |         |
| `MODIFIED_BADLANDS_PLATEAU`        |         |          |          |             |          |         |         |         |         |          |           | **X**      |         |         |
| `BAMBOO_JUNGLE`                    |         |          |          |             |          |         |         |         |         | **X**    |           |            |         |         |
| `BAMBOO_JUNGLE_HILLS`              |         |          |          |             |          |         |         |         |         | **X**    |           |            | **X**   |         |