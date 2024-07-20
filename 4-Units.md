This page documents all the currently valid units.

Units have a name, a conversion factor, and one or more strings which commands accept.

Every stat has an 'atomic unit', that is the unit which stats are stored in. By default, all commands process in atomic units which cannot be specified. Converting from atomic units to another unit is done by dividing the number of atomic units by the conversion factor and rounding down. Converting from a number of units into atomic units is done by multiplying by the conversion factor (rounding down).

# Block Stats
The atomic unit for is the minecraft block. These apply to the `mined` category of stats.

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Chunk Slice | 16 x 16 = 256 | `chunk_slice`, | 
| Subchunk | 16 x 16 x 16 = 4,096 | `chunk_cube`, `subchunk` |
| Map Layer | 16 x 16 x 8 x 8 = 16,384 | `map`, `maps` |

# Item stats
The atomic unit for item stats is a single item. These apply to stats which deal with items: the `crafted`, `broken`, `used`, `picked_up`, and `dropped`.

Item units are special in that there is one primary unit, which is then treated by other units as a secondary atomic unit

## Stack
Item units start with the stack, which has no fixed conversion factor, as different items have different stack sizes. In place of the fixed conversion factor, an items `max_stack_size` data component is used (mc v1.21+).

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Stack | Varies, typically: 1, 16, or 64 | `stack`, `stacks` |

## Inventory
All units to deal with items deal in stacks of that item. Their conversion factor is further multiplied by the particular item's max_stack_size before being applied. EG, a chest of dirt has a real conversion factor `27 x 64 = 1,728 `.

| Unit Name  | (Stack) Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Hopper | 5 | `hopper`, `hoppers`, `minecart_hopper`, `minecart_hoppers` |
| Dropper | 9 | `dropper`, `dispenser`, `crafter`, `droppers`, `dispensers`, `crafters` |
| Chest | 27 | `chest`, `shulker_box`, `ch`, `sk` |
| Player Inventory | 36 | `player_inventory`, `inventory`, `iv` |
| Double Chest | 54 | `double_chest`, `db_ch` `DbCh` |
| Chest full of Shulker Boxes | 27 x 27 = 729 | `shulker_chest`, `chest_of_shulkers`, `sk_ch`, `SkCh` |
| Double Chest Full of Shulker Boxes | 27 x 54 = 1,458 |  `double_shulker_chest`, `db_shulker_chest`, `double_chest_of_shulkers`, `du_sk_ch`, `DbSkCh` |

# Entities
There are no units relating to either entity stat category: `killed` nor `killed_by`.

# Other Stats
Minecraft calls it's catch-all category for stats, `custom` in which there are several different types of thing being measured. These stats have different atomic units and different units, depending on what the stat measures.

## Cake
The atomic unit of Cake is a cake slice. This unit is used solely for `mc.custom:mc.cake_slices_eaten` stat.

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Cake  | 7 | `cake`, `cakes`|

## Damage
The atomic unit of damage is a point. These units are used for any `mc:custom` stat which relates to do with damage taken, not taken, or dealt. 

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Heart | 2 | `heart`, `hearts`|

## Distance
The atomic unit of distance is a centimeter. These units apply to any `mc:custom` stat to with distance which a player has somehow travelled.

There are two families of distance units: metric and yankee imperial.

### Metric
For all you normal people out there, these are the units for you. Multiplying and dividing by powers of ten sure is nice.

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Meter | 100 | `meter`, `meters`, `m`|
| Kilometer| 100,000| `kilometer`, `kilometers`, `km`|

### Yankee Imperial
And for the rest of us Americans, we have Yankee imperial. Yes, I looked up the conversion factors when I coded them and again while writing this wiki article

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Inch | 2.54 | `inch`, `inches`, `in`|
| Foot | 30.48 | `foot`, `feet`, `ft`|
| Yard | 91.44 | `yard`, `yards`, `yd`|
| Mile | 160,934.40 | `miles`, `mile`, `mi`|

## Time
The atomic unit of time is a minecraft tick, which under ideal conditions happen twenty times a second. These apply to `mc.custom` stats to do with the passage of time.

There are two related families.

### Minecraft Time
A minecraft day is a different amount of time from an actual day. It gets its own unit.

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Minecraft day | 240,000 | `minecraft_day`, `mc_day`, `minecraft_days`, `mc_days`, `mcd`|

### Real Time
And for times involving the rotations and revolutions of celestial bodies in meat space we have the real time units.

| Unit Name  | Conversion Factor | Command Valid |
| ------------- | ------------- | ------------- |
| Second | 20 | `second`, `seconds`, `s` |
| Minute | 1,200 | `minute`, `minutes`, `m`* |
| Hour | 72,000 | `hour`, `hours`, `h` |
| Day | 1,728,000 | `day`, `days`, `D` |
| Week | 12,096,000 | `week`, `weeks`, `wk`|
| Month | 52,594,920 | `month`, `months`, `M`|
| Year | 631,139,040 | `year`, `years`, `yr` |

*Yes, meter and minute share a valid string. The mod choose the correct conversion factor from context (the stat you're opperating on).

# Requests
If you would like a specific Unit not listed above implemented. Create a pull request adding your unit to the util.units package, with details on how it should be implemented, and we'll see when I have time for dealing with it.













