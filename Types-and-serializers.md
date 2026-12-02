## Built-in types

| Kotlin type | In the file | Notes |
|---|---|---|
| `String` | text | |
| `Char` | one character of text | |
| `Boolean` | `true` / `false` | the text `"true"` and `"false"` is accepted too |
| `Byte`, `Short`, `Int`, `Long` | whole number | a value too big for the type is an error; digits in text are accepted |
| `Float`, `Double` | number | |
| `UUID` | text | |
| `Duration` | text: `30s`, `5m`, `1h 30m` | ISO-8601 text such as `PT1M30S` is read too; a bare number is an error |
| enum | the constant's name | exact case; a typo gets a *did you mean* |
| `List`, `Set`, `Collection`, `Iterable` | list | a `Set` keeps the order of the file |
| `SortedSet`, `TreeSet`, `EnumSet` | list | |
| `Map`, `SortedMap`, `ConcurrentMap`, `EnumMap` | section | keys must be written as text, a number or a boolean |
| value class | the value it wraps | its `init` checks run on every load |
| data class, class with `var` properties | section | see [Config classes](Config-classes) |
| `Any` | the value as read | |
| any nullable type | `null` | TOML leaves the key out |

Other collection classes, such as `ArrayDeque`, need a serializer of their own.

## Duration

`kotlin.time.Duration` is written the way Kotlin prints it:

```kotlin
var teleportDelay: Duration = 3.seconds
var restartEvery: Duration = 6.hours
```

```yaml
teleportDelay: "3s"
restartEvery: "6h"
```

A number without a unit is an error with a hint: *write a number and a unit, such as 30s, 5m or 1h 30m*.

## Value classes

A value class is written as the value it wraps, and read back through its `init` block, so a check you wrote once guards the file too:

```kotlin
@JvmInline
value class Port(val number: Int) {
    init {
        require(number in 1..65535) { "a port is from 1 to 65535, not $number" }
    }
}

class NetworkConfig : InkConfig() {
    var port: Port = Port(25565)
}
```

```yaml
port: 25565
```

`port: 0` fails the load at `port` with the message from `require`.

Not supported yet: a value class whose wrapped value is null, and generic value classes.

## Your own serializer

A `TypeSerializer` converts one type to and from what a file holds: a `String`, a `Number`, a `Boolean`, or a `List` or `Map` of those.

```kotlin
data class Version(val major: Int, val minor: Int)

object VersionSerializer : TypeSerializer<Version> {
    override fun serialize(value: Version): Any = "${value.major}.${value.minor}"

    override fun deserialize(raw: Any): Version {
        val parts = raw.toString().split('.')
        require(parts.size == 2) { "expected major.minor, such as 1.21, not $raw" }
        return Version(major = parts[0].toInt(), minor = parts[1].toInt())
    }
}
```

Register it before you create the configs that use it:

```kotlin
val serializers = SerializerRegistry().apply { register(VersionSerializer) }
val configs = ConfigManager(folder = dataFolder, serializers = serializers)
```

- `deserialize` must give back an equal value for what `serialize` wrote.
- Throw `IllegalArgumentException` (`require` does) for a value that does not fit. PaperInk reports it at the key, with your message.
- A map key arrives as a `String`, so a serializer used for keys should accept text.
- A registered serializer is used for exactly that class, not its subclasses, and replaces a built-in one.

`SerializerRegistry.serializerFor(MyType::class)` gives you the serializer PaperInk uses for a type, built-in or your own.

For Bukkit types, see [Bukkit serializers](Bukkit-serializers).
