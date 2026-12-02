When a new version of your plugin renames or moves keys, a migration brings old files up to date instead of dropping the admin's values.

```kotlin
configs.register<PluginConfig>("config.yml") {
    version = ConfigVersion(3)
    migrations {
        from(1) to 2 migrate {
            rename(from = "server-name", to = "name")
        }
        from(2) to 3 migrate {
            rename(from = "net.port", to = "port")
            remove("legacy")
            this["maxHomes"] = 3
        }
    }
}
```

- `version` is stored in the file as `schema-version`, the first key. Without `version`, nothing is migrated.
- A file without `schema-version` counts as version 1.
- The steps run in order, from the file's version up to `version`, on the raw contents before they are read into the class.
- The old file is kept as `config.yml.v1.bak`, named after the version it had, and the file is rewritten in the new shape.

## Editing the raw contents

| Call | Does |
|---|---|
| `this["path"]` | reads a value |
| `this["path"] = value` | writes a value, creating sections on the way |
| `remove("path")` | removes a key |
| `rename(from, to)` | moves a value; does nothing when `from` is missing |

A dot in a path goes one section down: `"database.host"`.

## When it cannot migrate

- A file with a newer `schema-version` than the plugin knows fails to load and is left alone. The report tells the admin to update the plugin or restore an older copy.
- A missing step, for example no `from(2)`, fails the load the same way. That is a bug in the plugin, and the report says so.
