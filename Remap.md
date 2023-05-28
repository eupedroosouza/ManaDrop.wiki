As of version 0.4.4, ManaDrop has been merged with mojang-spigot-remapper by @patrick-choe (https://github.com/patrick-choe/mojang-spigot-remapper) 

## How to use remapping?
```gradle
import fr.il_totore.manadrop.MinecraftDependencyHelper

repositores {
    mavenLocal()
}

dependencies {
    //needs local maven repository and BuildTools to run.
    compileOnly MinecraftDependencyHelper.remappedSpigot('1.19.2')
}

remapJar {
    version.set("1.19.2")
}
```



## Attributes

| Name              | Description                                                            | Type                                                                                                                                              |
|-------------------|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| version           | Minecraft (spigot) version. Required.                                  | String                                                                                                                                            |
| action            | Remapping action. Default: MOJANG_TO_SPIGOT.                           | [Action](https://github.com/eupedroosouza/ManaDrop/tree/master/mainPlugin/src/main/java/io/github/patrick/gradle/remapper/tasks/util/Action.java) |
| skip              | Skip the task. Optional. Default: false                                | Boolean                                                                                                                                           |
| inputTask         | Task on which the task **remapJar** is to be run. Opitional, Default: jar. | String                                                                                                                                            |
| archiveClassifier | Final file classifier. Optional. Default: null. | String                                                                                                                                            |
| archiveName | If not null, sets the final filename. Default: null. | String                                                                                                                                            |
| archiveDirectory | If not null, sets the final file directory.. Default: null. | String                                                                                                                                            |