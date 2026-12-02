A text value of the form `$env(NAME)` is replaced with the environment variable `NAME` when the file loads. Secrets such as database passwords can then stay out of the file and out of backups.

```yaml
database:
  host: $env(DB_HOST)
  password: $env(DB_PASSWORD)
  url: "jdbc:mysql://$env(DB_HOST):3306/server"
  port: $env(DB_PORT)
```

- A reference can stand alone or sit inside longer text, as in `url`.
- It works for any type that reads from text: `port` above is an `Int`.
- It works in sections and lists, at any depth.
- `$$env(NAME)` is not replaced and reads as the literal text `$env(NAME)`.

## Saving

A save writes the reference back, not the variable's value, so the secret never lands in the file. This holds even when your code changed that value: the file keeps `$env(NAME)`.

## A variable that is not set

The load fails at the key:

```text
error: environment variable DB_PASSWORD is not set
 --> plugins/MyPlugin/config.yml:3:13
  |
2 |   host: localhost
3 |   password: $env(DB_PASSWORD)
  |             ^^^^^^^^^^^^^^^^^ DB_PASSWORD is not set
  |
  = help: set DB_PASSWORD before the server starts, or write the value itself instead of $env(DB_PASSWORD)
```

## Defaults

Write references in the file, not in a property's default value. A new file is written from the defaults without being read, so a default of `"$env(DB_PASSWORD)"` stays that literal text until the next load.
