To define a quest create a json with the following content in a datapack under /data/\<namespace\>/simplequests:

For an example datapack see [https://github.com/Flemmli97/SimpleQuests/tree/1.19/Example-Datapack](https://github.com/Flemmli97/SimpleQuests/tree/1.19/Example-Datapack)

The id of a quest will be \<namespace\>/filename.

```json 
{
  "task": <name>, //required
  "category": <category_id>, //optional
  "parent_id": <id>,
  "redo_parent": true | false, //default false
  "need_unlock": true | false, //default false
  "unlock_condition": <entity_predicate>, //optional
  "loot_table": <id>, //required
  "command": "", //optional
  "icon": <>, //optional
  "repeat_delay": <int>, //optional
  "repeat_daily": <int>, //optional
  "sorting_id": <int>, //optional
  "daily_quest": true | false, //default false
  "submission_trigger": "" //optional
  "entries": { 
    <unique_name>: {
      //entry
    }
  }
}
```

`task`: A description/name/overview of the quest  
`category`: ID of the associated category
`parent_id`: Ids of parent quests. Parent quests need to be completed first before this one. You can either use a string for single parent or an array for multiple parents.  
e.g. `"parent_id": "quest_id"` or `"parent_id": ["quest_id","other_id"]` are both valid  
`redo_parent`: If true the player needs to redo the parent quest to do this quest again  
`need_unlock`: If true needs a command to be unlocked  
`unlock_condition`: An entity predicate to test the player against and if false the player cannot accept the quest. See the Entries Type page for entity predicates  
`loot_table`: Id of a loot table to give the player upon completion  
`command`: A command to execute upon completing this quest  
`icon`: Specify an icon for the quest. If not specified defaults to paper. Either via a simple string or using following syntax. 
```
{
  "item": <item>
  "count": <count> //default 1
  "tag: <tag> //nbt tag in string form. optional
}
```
`repeat_delay`: Cooldown in ticks before the player can do this quest again. 0 = no cooldown, -1 = only completable once. default 0.  
You can also use the following time format: `"<time><indicator>:<time><indicator>..."` where `<indicator>` is one of `[w,d,h,m,s]`
representing week/day/hours/minutes/seconds and `<time>` a max 2 digit number. But the "bigger" indicator needs to be first.  
<u>Following examples are **valid** times:</u>  
"5w" -> 5 weeks  
"5d:3h" -> 5 days, 3 hours  
"5w:10m:1s" -> 5 weeks, 10 minutes, 1 seconds  
<u>Following are **invalid**:</u>  
"100m" -> max 2 digits  
"10m:5h" -> minutes needs to be after hours  
`repeat_daily`: Max amount of quest of this type a player can do each real life day, 0 = infinite repeatable. default 0  
`sorting_id`: Quest will be sorted according to this. Quests with same sorting_id will be sorted according to their id. default 0  
`daily_quest`: If the quest is a daily quest. Daily quests will automatically be accepted and will reset again with a new real life day. 
They can not be accepted via other means. default false  
`submission_trigger`: If specified quest can only be completed via the command /simplequest submit <submission_trigger> which requires op. 
Useful for e.g. having a sign running this command so the player needs to go there to complete the quest  
`entries`: Things the player need to do to complete the quest. each entry should be given a unique name  