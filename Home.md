PaperInk is a Kotlin-first config library for Paper plugins: your config is a Kotlin class, written as YAML, JSON or TOML with comments, and read back with type checks and compiler-style error reports.

| Page | What it covers |
|---|---|
| [Getting started](Getting-started) | installing, the first config, reloading, use outside Paper |
| [Config classes](Config-classes) | keys, sections, comments, load and save, reload listeners, threads |
| [Formats](Formats) | YAML, JSON and TOML in detail, your own format |
| [Types and serializers](Types-and-serializers) | built-in types, `Duration`, value classes, collections, custom serializers |
| [Bukkit serializers](Bukkit-serializers) | `Location`, `Vector`, `Color`, `ItemStack` |
| [Validation](Validation) | `@Range`, `@Pattern`, `validate { }` |
| [Environment variables](Environment-variables) | `$env(NAME)` references |
| [Migrations](Migrations) | `schema-version`, migration steps, backups |
| [Error reports](Error-reports) | what the admin sees, and the exceptions your code gets |

Benchmarks, a quick start and how to contribute are in the [README](https://github.com/bogusklosek/PaperInk#readme).
