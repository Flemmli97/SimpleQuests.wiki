Starting with 1.3.0+ you can define quest categories to group quests together.

To define a quest create a json with the following content in a datapack under /data/\<namespace\>/simplequests_category:

The id of a quest category will be <namespace>/filename.

```json
{
  "name": <>, //Name of the category
  "description": <>, //A list of description for this category. optional
  "icon": <>, //Icon used in the gui. See Main wiki page for icon syntax
  "only_same_category": true | false, //default false. If true only counts quests in the same category towards the max concurrent quest limit
  "max_concurrent_quests": <>, //default -1. Max amount of quests the player can have at once for this category. If only_same_category is true only counts quests for this category. Else counts all active quests. -1 = the config value. 0 = no limit
  "sorting_id": <>, //default 0. Lower value = Displayed first in the gui
  "selectable": true | false //default true. If false cannot be selected by normal means. Requires /simplequests show <category> which requires op
  "is_visible": true | false //default true. If false quest will not show up when doing /simplequests current
}
```