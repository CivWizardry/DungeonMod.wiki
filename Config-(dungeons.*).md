| Path | Explanation | Default | Example | 
| --- | --- | --- | --- |
| `dungeons.*.type` | What kind of dungeon this is. A `PersistentDungeon` has no other features other than being in its own dimension, while blocks placed and broken in a `DecayDungeon` will return to their natural state. | `DecayDungeon` | `PersistentDungeon` |
| `dungeons.*.spawnX`, `.spawnY`, `.spawnZ` | Where you spawn into the dungeon when no other location is set. This area should be kept clear of any blocks and other obstructions. It is also reccomended to keep it safe from monsters, as players with lesser computers may lag upon entering the dungeon. | X: 2, Y: 2, Z: 2 | [gist](https://gist.github.com/Ameliorate/cfc6250778df34f3eaf049d583505c6a) |
| `dungeons.*.exitX`, `.exitY`, `.exitZ` `.exitWorld` | Where you will appear upon exiting the dungeon, when no other location is set. `.exitWorld` is the world's name. To exit into another dungeon, you can use `world_[DUNGEON'S NAME]`. | X: 0, Y: 128, Z: 0, World: `world` | `world_the_end`, `world_nether` |
| `dungeons.*.maxX`, `.maxY`, `.maxZ` | Defines the size of the dungeon. The internal size of the dungeon will be smaller by 2 blocks, as by default a 1 block thick bedrock wall is added to the sides, top, and bottom. | N/A | [gist](https://gist.github.com/Ameliorate/216cd289b2a2ca29b6915daec4c76d73) |
| `dungeons.*.generateBedrockBox` | By default, DungeonMod will create a box around the buildable area of dungeons. This will disable that fact and only create a single bedrock block under the spawn point of the dungeon. | `true` | `false` |

# `type: DecayDungeon` Only
| Path | Explanation | Default | Example | 
| --- | --- | --- | --- |
| `dungeons.*.breakAvgTimeSeconds` | The average ammount of time, in seconds, that each block will take to be restored to it's natural state by the DecayDungeon. For example, if this were `15`, then on average the block would be restored to its natural state after 15 seconds. | `10` | `100` |
| `dungeons.*.breakTimeVarianceSeconds` | To what degree the amount of time it will take before a block placed or broken by a player will be broken. To calculate how long each block will take before it is restored, DungeonMod picks a random number between 0 and `breakTimeVarianceSeconds`, and either subtracts or adds it from `breakAvgTimeSeconds`. In math, where `a=breakAvgTimeSeconds`, `v=breakTimeVarianceSeconds`, and `t` is the time it will take to restore a specific block, `t=a +- rand(0, v)` | `10` | `5` |

![Graph explaining the two variables seen above](https://i.imgur.com/QVqAi93.png)
