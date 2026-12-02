Rules are checked on every load and every save. A value that breaks one fails the load or the save; the config and the file stay as they were.

## @Range and @Pattern

```kotlin
class PluginConfig : InkConfig() {
    @Range(min = 1, max = 500)
    var maxHomes: Int = 3

    @Range(min = 0)
    var startingBalance: Double = 100.0

    @Pattern("[a-z0-9_]{3,16}")
    var defaultRank: String = "member"
}
```

- `@Range` fits numbers. `min` and `max` are included; leave one out for no limit on that side. Decimals are compared as decimals.
- `@Pattern` fits `String`, and the whole text must match.
- Either one on a property of another type is an error.
- They work in nested data classes too.

A value out of range is reported at its line:

```text
error: 1000 is out of range
 --> plugins/MyPlugin/config.yml:3:11
  |
2 | teleportDelay: 3s
3 | maxHomes: 1000
  |           ^^^^ must be from 1 to 500
  |
```

## The validate block

Rules that need code go in `validate`:

```kotlin
configs.register<PluginConfig>("config.yml") {
    validate {
        PluginConfig::maxHomes mustBeIn 1..500
        PluginConfig::motd.mustNotBeBlank()
        PluginConfig::spawnWorld.rule { if (it in listOf("world", "lobby")) null else "must be world or lobby, not $it" }
    }
}
```

| Rule | Fails when |
|---|---|
| `mustBeIn(range)` | the value is outside the range |
| `mustNotBeBlank()` | the text is empty or only spaces |
| `rule { value -> problem or null }` | your function returns a problem |

These rules work on the properties of the root config. Every broken rule is reported at once, and the exception is a `ConfigValidationException` whose `problems` lists them, such as `maxHomes must be in 1..500 but was 0`.
