To define a quest create a json with the following content in a datapack under /data/\<namespace\>/simplequests:

For an example datapack see [https://github.com/Flemmli97/SimpleQuests/tree/1.19/Example-Datapack](https://github.com/Flemmli97/SimpleQuests/tree/1.19/Example-Datapack)

The id of a quest will be \<namespace\>/filename.

```json 
{
  "task": <name>, //required
  "parent_id": <id>,
  "redo_parent": true | false,
  "icon": <>,
  "loot_table": <id>, //required
  "repeat_delay": <int>,
  "repeat_daily": <int>,
  "need_unlock": true | false,
  "sorting_id": <int>,
  "daily_quest": true | false,
  "entries": { //required
    <unique_name>: {
      //entry
    }
  }
}
```

`task`: A description/name/overview of the quest  
`parent_id`: Ids of parent quests. Parent quests need to be completed first before this one. You can either use a string for single parent or an array for multiple parents. optional  
e.g. `"parent_id": "quest_id"` or `"parent_id": ["quest_id","other_id"]` are both valid  
`redo_parent`: If true the player needs to redo the parent quest to do this quest again.  optional. default false  
`icon`: Specify an icon for the quest. If not specified defaults to paper. Either via a simple string or using recipe output syntax. See the example datapack  
`loot_table`: Id of a loot table to give the player upon completion  
`repeat_delay`: Cooldown in ticks before the player can do this quest again. 0 = no cooldown, -1 = only completable once. optional. default 0.  
You can also use the following time format: `"<time><indicator>:<time><indicator>..."` where `<indicator>` is one of `[w,d,h,m,s]`
representing week/day/hours/minutes/seconds and `<time>` a max 2 digit number. But the "bigger" indicator needs to be first.  
<u>Following examples are **valid** times:</u>  
"5w" -> 5 weeks  
"5d:3h" -> 5 days, 3 hours  
"5w:10m:1s" -> 5 weeks, 10 minutes, 1 seconds  
<u>Following are **invalid**:</u>  
"100m" -> max 2 digits  
"10m:5h" -> minutes needs to be after hours  
`repeat_daily`: Max amount of quest of this type a player can do each real life day, 0 = infinite repeatable. optional. default 0  
`sorting_id`: Quest will be sorted according to this. Quests with same sorting_id will be sorted according to their id. optional. default 0  
`daily_quest`: If the quest is a daily quest. Daily quests will automatically be accepted and will reset again with a new real life day. 
They can not be accepted via other means. default false
`entries`: Things the player need to do to complete the quest. each entry should be given a unique name  