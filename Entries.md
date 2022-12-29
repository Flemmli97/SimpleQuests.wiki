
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

