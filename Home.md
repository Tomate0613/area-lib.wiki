> [!IMPORTANT]
> Docs for >=0.8.0 version is currently [here](https://github.com/Tomate0613/area-lib/tree/26.1/docs)

## Getting Started

To get started use the [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) to add this mod as a dependency

```gradle
repositories {
   /* ... */

    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    /* ... */

    modImplementation "maven.modrinth:area_lib:${project.area_lib_version}"
}
```

## AreaLib Entrypoint
You can retrieve the `AreaSavedData` using:

```java
AreaLib.getSavedData(Level)
```

Additionally, you can directly access an area using:
```java
getServerArea(MinecraftServer, ResourceLocation)
```
and
```java
getClientArea(ResourceLocation)
```

## AreaSavedData
The `AreaSavedData` stores all areas and is automatically synchronized with all clients.

To get a specific area you can use the `AreaSavedData#get(ResourceLocation)` method

## Area
To check if a position is inside an area use
`Area#contains(Level, Vec3)`

Additionally
`Area#contains(Entity)`
can be used as a shortcut