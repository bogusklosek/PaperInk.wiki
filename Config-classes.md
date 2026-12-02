## The root class

A config extends `InkConfig` and has a constructor that takes no arguments.

```kotlin
@Header("MyPlugin settings")
class PluginConfig : InkConfig() {
    @Comment("Shown in the server list")
    var motd: String = "Welcome!"

    var spawn: Spawn = Spawn()

    var kits: List<Kit> = listOf(Kit(name = "starter", cooldown = 1.hours))

    @Transient
    var lastReload: Long = 0
}
```

- Each public `var` is a key, named exactly as the property. Keys appear in the order the properties are declared.
- A public `val` is an error: make it a `var`, or make it private or `@Transient`.
- Private and `@Transient` properties stay out of the file.
- A key missing from the file gets its default value.
- A key the class does not know is reported as a warning (see [Error reports](Error-reports)) and removed by the next save.

## Sections

A property of a class type is a section. Two kinds of class work:

- **A data class**, or any class with constructor parameters: one key per constructor property. A missing key falls back to the parameter's default, then to `null` for a nullable type. A `@Transient` parameter needs a default value.
- **A class with a constructor that takes no arguments**: one key per public `var`, like the root.

```kotlin
data class Spawn(val world: String = "world", val x: Double = 0.0, val y: Double = 64.0, val z: Double = 0.0)

data class Kit(val name: String, val cooldown: Duration, val items: List<String> = emptyList())
```

Sections nest to any depth, and a class may contain itself. A list of sections is a list of maps in YAML and JSON, and an array of tables in TOML.

## Comments

`@Comment` writes `#` lines above a key; `\n` starts another line. `@Header` on a class writes `#` lines at the top of the file, or at the top of the section's block for a nested class.

```kotlin
@Comment("Listen port\nin 1..65535")
var port: Int = 25565
```

```yaml
# Listen port
# in 1..65535
port: 25565
```

YAML and TOML get comments; JSON has none.

## Loading and saving

| Call | What it does |
|---|---|
| `loadOrCreate()` | writes the file from the current values when it does not exist, otherwise `load()` |
| `load()` | reads the file into this object; call it again to reload |
| `save()` | writes the whole file from this object |

- `load()` changes the object in place, property by property. If anything fails, the object stays as it was, the report is logged, and the exception is thrown.
- `save()` writes every key, defaults included. Comments a person added by hand and keys the class does not know are not kept.
- `save()` writes a temporary file next to the config and moves it over the old one, so a crash never leaves a half-written file.
- Both `load()` and `save()` check the [validation](Validation) rules.

## The settings block

`register` and `InkConfig.of` take a block that sets up one config:

```kotlin
configs.register<PluginConfig>("config.yml") {
    format = Toml                      // instead of following the extension
    version = ConfigVersion(2)         // see Migrations
    migrations { from(1) to 2 migrate { rename(from = "spawn-point", to = "spawn") } }
    validate { PluginConfig::motd.mustNotBeBlank() }
    onReload { previous, current -> logger.info("motd is now ${current.motd}") }
}
```

`onReload` runs after each successful reload, not after the first load. `previous` is a copy of the config from before the reload.

## Threads

`load()` is safe to call from any thread. Reading one property is always safe. Reading several properties that must come from the same version of the file, for example in an async task while a reload may run, goes in `read { }`:

```kotlin
val (motd, maxHomes) = settings.read { settings.motd to settings.maxHomes }
```

Do not call `load()` inside `read { }`. A reload replaces a section object as a whole, so read a section through the config each time instead of keeping it in a field.
