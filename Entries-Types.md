A lot of entries use either item predicates or other predicates. You can use this site to generate them: [https://misode.github.io/predicate/](https://misode.github.io/predicate/)  
For **item predicates** select "Match tool" and copy the "predicate" field
For **entity predicates** select "Entity properties" and copy the "predicate" field

The following entry-types are supported:

# **Item Type**:
Detects items in players inventory upon submitting the quest
```json
{
  "predicate": <>, //An item predicate
  "amount": <>, //Amount of items to hand in.
  "consumeItem": true | false, //optional. default true. If false items will not be consumed when submitting
  "description": <>, //Optional. Useful for tag ingredient if the tag has a lot of items to shorten the default description.
  "id": "simplequests:item"
}

```

# **Kill Entity Type**:
Detects if players kill the matching entity
```json
{
  "predicate": <>, //An entity predicate
  "amount": <>, //Amount of entities to kill
  "description": <>, //Optional
  "id": "simplequests:entity"
}
```

# **XP Type**:
Player needs to hand in x amount of xp levels
```json
{
  "amount": <>, //Xp levels
  "id": "simplequests:xp"
}

```

# **Advancement Type**:
Player needs to have the advancement when submitting the quest
```json
{
  "advancement": <>, //Id of the advancement
  "reset": true | false //Optional. default false. If true will revoke the advancement for the player upon completion
  "id": "simplequests:advancement"
}
```

# **Position Type**:
Player needs to go to the position
```json
{
  "x": <int>, 
  "y": <int>, 
  "z": <int>, 
  "minDist": <int>, //Min distance to the given position
  "description": <>, //Optional
  "id": "simplequests:position"
}
```

# **Location Type**:
More specifig than the position type. Allows for checks of dimensions, structures etc.
```json
{
  "predicate": <>, //A location predicate
  "description": <>, //A description of what the player must do
  "id": "simplequests:location"
}
```

# **Entity Interaction Type**:
Triggered when the player interacts (right click) with the given entity while holding a matching item
```json
{
  "item": <>, //Optional. An item predicate. If not specified matches every item (empty hand too)
  "predicate": <>, //An entity predicate
  "amount": <int>, //Amount of times this has to be done. Doing it on the same entity will not work
  "consume": true | false, //Optional. default false. If true item will be consumed. Note that if an item normally gets consumed already (e.g. name tags) this should be false or else it will consume 2 items
  "description": <>, //A description of what the player must do
  "id": "simplequests:entity_interact"
}
```

# **Block Interaction Type**:
Triggered when the player interacts (right click) with the given entity while holding a matching item
```json
{
  "item": <>, //Optional. An item predicate. If not specified matches every item (empty hand too)
  "predicate": <>, //An entity predicate
  "amount": <int>, //Amount of times this has to be done. Doing it on the same entity will not work
  "use": true | false, //Set to true for using on a block (right click). Set to false for break the block
  "consume": true | false, //Optional. default false. If true item will be consumed. Note that if an item normally gets consumed already (e.g. name tags) this should be false or else it will consume 2 items. Also if you e.g. have it as "mine a block" the item used to mine it will get consumed
  "description": <>, //A description of what the player must do
  "id": "simplequests:block_interact"
}
```

# **Crafting Type**:
Triggered when the player crafts an item
```json
{
  "item": <>, //Optional. An item predicate. If not specified matches every item (empty hand too)
  "playerPredicate": <>, //An entity predicate. Note if you specify an entity type that's anything but a player this will always fail
  "amount": <int>, //Amount of items needed to be crafted
  "description": <>, //A description of what the player must do
  "id": "simplequests:crafting"
}
```

# Example: 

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

