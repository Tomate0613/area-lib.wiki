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