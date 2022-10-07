To define a quest create a json with the following content in a datapack under /data/\<namespace\>/simplequests:

For an example datapack see [https://github.com/Flemmli97/SimpleQuests/tree/ExampleDataPack](https://github.com/Flemmli97/SimpleQuests/tree/ExampleDataPack)

The id of a quest will be \<namespace\>/filename.

```json 
{
  "task": <name>,
  "parent_id": <id>,
  "redo_parent": true | false,
  "icon": <>,
  "loot_table": <id>,
  "repeat_delay": <int>,
  "repeat_daily": <int>,
  "sorting_id": <int>,
  "entries": {
    <unique_name>: {
      //entry
    }
  }
}
```

`task`: A description/name/overview of the quest  
`parent_id`: Id of a parent quest. parent quest need to be completed first before this one. optional  
`redo_parent`: If true the player needs to redo the parent quest to do this quest again.  optional. default false  
`loot_table`: Id of a loot table to give the player upon completion  
`repeat_delay`: Cooldown in ticks before the player can do this quest again. 0 = no cooldown, -1 = only completable once. optional. default 0  
`repeat_daily`: Max amount of quest of this type a player can do each real life day, 0 = infinite repeatable. optional. default 0  
`sorting_id`: Quest will be sorted according to this. Quests with same sorting_id will be sorted according to their id. optional. default 0  
`entries`: Things the player need to do to complete the quest. each entry should be given a unique name  
`icon`: Specify an icon for the quest. If not specified defaults to paper. Either via a simple string or using recipe output syntax. See the example datapack

Following entry-types are supported:

**ingredient** in form:
```json
{
  "ingredient": {
    "item": <> //Like vanilla recipes etc.
  },
  "amount": <>,
  "id": "simplequests:ingredient",
  "description": <> //Optional. Useful for tag ingredient if the tag has a lot of items to shorten the default description.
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
```json
{
  "loot_table": "minecraft:chests/jungle_temple",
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
    "rottenflesh": {
      "ingredient": {
          "item": "minecraft:rotten_flesh"
      },
      "amount": 8,
      "id": "simplequests:ingredient"
    },
    "xp": {
      "amount": 5,
      "id": "simplequests:xp"
    }
  }
}
```
Player need to kill 12 zombies, 10 skeletons and provide 8 rotten flesh and 8 xp levels to complete the quest.  
As completion reward the player gets the content of a jungle temple chest.    
This quest is redoable every 30 min (36000 ticks)  

