To define a quest create a json with the following content in a datapack under /data/\<namespace\>/simplequests:

The id of a quest will be \<namespace\>/filename.

```json 
{
  "parent_id": <id>,
  "redo_parent": true | false,
  "loot_table": <id>,
  "repeat_delay": <int>,
  "repeat_daily": <int>,
  "task": <name>,
  "entries": {
    <unique_name>: {
      //entry
    }
  }
}
```

`parent_id`: id of a parent quest. parent quest need to be completed first before this one. optional  
`redo_parent`: if true the player needs to redo the parent quest to do this quest again.  
`loot_table`: id of a loot table to give the player upon completion  
`repeat_delay`: a cooldown in ticks before the player can do this quest again. 0 = no cooldown, -1 = only completable once. optional. fallsback to 0  
`repeat_daily`: max amount of quest of this type a player can do each real life day, 0 = infinite repeatable. optional. fallsback to 0  
`task`: a description/name/overview of the quest  
`entries`: things the player need to do to complete the quest  

Following entry-types are supported:

**ingredient** in form:
```json
{
  "ingredient": {
    "item": <> //Like vanilla recipes etc.
  },
  "amount": <>,
  "id": "simplequests:ingredient"
}
```
**kill-entry** in form:
```json
{
  "entity": <>,
  "amount": <>,
  "id": "simplequests:entity"
}
```
**xp** in form:
```json
{
  "amount": <>,
  "id": "simplequests:xp"
}
```
**advancement** in form:
```json
{
  "advancement": <>,
  "id": "simplequests:advancement"
}
```

Example: 
Player need to kill 12 zombies, 10 skeletons, 8 spiders and provide 8 xp levels to complete the quest.
```json
{
  "loot_table": "simplequests:coin_3x5",
  "repeat_delay": 36000,
  "task": "Slay mobs",
  "entries": {
    "zombies": {
      "entity": "minecraft:zombie",
      "amount": 12,
      "id": "simplequests:entity"
    },
    "skeleton": {
      "entity": "minecraft:skeleton",
      "amount": 10,
      "id": "simplequests:entity"
    },
    "spiders": {
      "entity": "minecraft:spider",
      "amount": 8,
      "id": "simplequests:entity"
    },
    "xp": {
      "amount": 5,
      "id": "simplequests:xp"
    }
  }
}
```


