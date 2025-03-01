This is for devs who want to add integration to simplequests.

Simplequests has been split into an API library part and the serverside gui part.  
It is recommended to use the API part.

First add this snippet to your build.gradle
```groovy
repositories {
    maven {
        name = "Flemmli97"
        url "https://gitlab.com/api/v4/projects/21830712/packages/maven"
    }
}

dependencies {    
    //Fabric/Loom==========    
    modImplementation("io.github.flemmli97:simplequests_api:${minecraft_version}-${mod_version}-${mod_loader}")
    
    //Forge==========    
    compile fg.deobf("io.github.flemmli97:simplequests_api:${minecraft_version}-${mod_version}-${mod_loader}")
}
```

# Quests

If you want to add another quest type implement `QuestBase` and register it under `QuestBaseRegistry#registerSerializer`

# Tasks

If you want to add another task implement `QuestTask` and register it under `QuestEntryRegistry#registerSerializer`

# ProgressionTracker

Some tasks require tracking additional data. E.g. a block interact task needs to track the amount of interacted blocks. If you do not want to track that yourself you simplequests provides a builtin way.

Implement `ProgressionTracker` and register it under `ProgressionTrackerRegistry#registerSerializer`

You can progress tasks by using `PlayerQuestDataRegistry.applyAll(player, d -> d.trigger(<key>, <value>, <trigger>));`

