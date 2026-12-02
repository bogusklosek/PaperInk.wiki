Server admins edit config files by hand. When they get something wrong, PaperInk logs one report in the style of a compiler error: what is wrong, the file and line, the line itself with a caret under the problem, and what to do.

## What the admin sees

A wrong type:

```text
config.yml was not loaded: wrong value at teleportDelay
error: expected a duration, found 30
 --> plugins/MyPlugin/config.yml:2:16
  |
1 | motd: Hi
2 | teleportDelay: 30
  |                ^^ not a duration
3 | maxHomes: 3
  |
  = help: write a number and a unit, such as 30s, 5m or 1h 30m
  = note: the file was not changed
```

Typos in keys are warnings, with a guess at what was meant:

```text
config.yml: unknown keys teleportDealy, database.prot were ignored
warning: unknown key teleportDealy
 --> plugins/MyPlugin/config.yml:2:1
  |
1 | motd: Hi
2 | teleportDealy: 5s
  | ^^^^^^^^^^^^^ not a setting of this config
3 | database:
  |
  = help: did you mean teleportDelay?
warning: unknown key database.prot
 --> plugins/MyPlugin/config.yml:5:3
  |
4 |   host: db
5 |   prot: 3307
  |   ^^^^ not a setting of this config
  |
  = help: did you mean port?
  = note: the next save removes this key and everything under it
```

A syntax error in JSON, during a reload:

```text
ranks.json was not reloaded: invalid JSON on line 2
error: missing comma
 --> plugins/MyPlugin/ranks.json:2:21
  |
1 | {
2 |   "mode": "CREATIVE"
  |                     ^ a comma goes here
3 |   "database": {}
  |
  = help: end the line with a comma
  = note: kept the values from before the reload; the file was not changed
```

A misspelled enum constant:

```text
error: SURVIVLE is not a valid Mode
 --> plugins/MyPlugin/modes.yml:1:7
  |
1 | mode: SURVIVLE
  |       ^^^^^^^^ did you mean SURVIVAL?
  |
  = help: one of: SURVIVAL, CREATIVE
```

PaperInk also reports values out of [range](Validation), text that does not match a pattern, broken `validate` rules, [environment variables](Environment-variables) that are not set, files newer than the plugin's [schema version](Migrations), and files it cannot read or write, with a hint about permissions.

## Logging

| Event | Level |
|---|---|
| a file was created or migrated | INFO |
| unknown keys | WARN |
| a load or a save failed | ERROR |
| the exception behind a failure | DEBUG |

A broken file is not a bug, so the report has no stack trace; it is logged at DEBUG. The report is colored with ANSI codes, unless the `NO_COLOR` variable is set or `TERM` is `dumb`.

Reports go to the logger given to `ConfigManager` or `InkConfig.of`. On Paper, pass `slF4JLogger` so they carry your plugin's name.

## What your code gets

`load()` and `save()` throw after logging, and leave the config and the file as they were.

| Exception | When | Useful members |
|---|---|---|
| `SerializationException` | a wrong value or a syntax error | `path` (keys and list indexes to the value), `reason`, `line`, `column`, `source` |
| `ConfigValidationException` | `validate` rules are broken | `problems` |
| `IOException` | the file cannot be read or written | |
| `IllegalStateException` | the config was made with its constructor, not with `register` or `InkConfig.of` | |

`SerializationException.message` is meant for developers: `plugins/MyPlugin/config.yml: database: port: expected Int but was String`.
