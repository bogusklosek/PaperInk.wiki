The format follows the file extension: `.json` is JSON, `.toml` is TOML, anything else is YAML. To choose one yourself, set `format` in the settings block:

```kotlin
configs.register<PluginConfig>("config.conf") {
    format = Toml
}
```

| | YAML | JSON | TOML |
|---|:---:|:---:|:---:|
| Chosen for | `.yml`, `.yaml`, any other | `.json` | `.toml` |
| `@Comment` / `@Header` written | ✅ | ❌ | ✅ |
| `null` | `null` | `null` | left out |
| Error position (line, column) | ✅ | ✅ | ✅ |

## YAML

- Plain data is read by PaperInk's own loader. Anchors, aliases, merge keys, tags, duplicate keys and complex keys go to SnakeYAML, which reads them the same way.
- One document per file: a second `---` document is an error.
- Text that YAML could read as another type, such as `"123"`, is written in quotes, so it reads back as text.
- Dates are read as text.

## JSON

- Pretty-printed with two spaces. Comments are not written.
- Numbers of any size are read; one beyond `Long` becomes a `BigInteger`.
- `NaN` and infinities cannot be written.

## TOML

- TOML 1.0. Plain keys come first, then tables, then arrays of tables.
- A `null` is left out. A nullable property with a non-null default therefore reads back as the default.
- A `null` inside a list and an integer beyond 64 bits cannot be written.
- Dates and times are read as text; integers are read as `Long`.
- `NaN` and infinities are written as `nan` and `inf`.

## Your own format

Implement `ConfigFormat`:

```kotlin
interface ConfigFormat {
    /** Throws SerializationException on malformed text. */
    fun parse(text: String): Any?

    fun write(root: Map<String, Any?>): String
}
```

`parse` returns maps, lists, strings, numbers, booleans and nulls. `write` gets the same kinds of values. A map that is a `Section` carries the `header` and the `comments` by key, for formats that can write them. Give a `SerializationException` a `line` and `column` so the report can point at the error.
