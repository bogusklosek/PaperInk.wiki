## Install

PaperInk is published through [JitPack](https://jitpack.io/#bogusklosek/PaperInk) and needs Java 25.

```kotlin
repositories {
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:26.3.build.273-stable")
    implementation("com.github.bogusklosek.PaperInk:paperink-bukkit:<version>")
}
```

`<version>` is a release tag, or `master-SNAPSHOT` for the latest commit. `paperink-bukkit` brings `paperink-core` with it. Code that runs without a server, such as a proxy plugin or a tool, only needs `paperink-core`.

Shade PaperInk into your plugin jar, for example with the Shadow plugin.

## The first config

A config is a class that extends `InkConfig`. Each public `var` is a key in the file, and its initial value is the default.

```kotlin
class PluginConfig : InkConfig() {
    @Comment("Shown in the server list")
    var motd: String = "Welcome!"
    var maxHomes: Int = 3
}
```

Register it when the plugin starts:

```kotlin
class MyPlugin : JavaPlugin() {
    lateinit var settings: PluginConfig

    override fun onEnable() {
        val configs = ConfigManager(folder = dataFolder, logger = slF4JLogger)
        settings = configs.register<PluginConfig>("config.yml")
    }
}
```

`register` writes `plugins/MyPlugin/config.yml` with every default value when the file does not exist, and loads it when it does. When the file is broken, `register` logs a report and throws, so the plugin does not start with values nobody wrote.

Reports go to the logger you pass. Without one they go to the SLF4J logger named `PaperInk`.

## Reloading

`load()` reads the file again into the same object, so every part of the plugin that holds `settings` sees the new values.

```kotlin
fun reload(sender: CommandSender) {
    val reloaded = runCatching { settings.load() }.isSuccess
    sender.sendMessage(if (reloaded) "Reloaded." else "config.yml has errors and the old values stay; see the console.")
}
```

A failed reload changes nothing: the config keeps its old values and the file stays as it was.

## Several files

One `ConfigManager` serves one folder. Its configs share a `SerializerRegistry`, so register your own serializers before the configs:

```kotlin
val serializers = SerializerRegistry().apply {
    register(LocationSerializer)
}
val configs = ConfigManager(folder = dataFolder, serializers = serializers, logger = slF4JLogger)
val settings = configs.register<PluginConfig>("config.yml")
val spawns = configs.register<SpawnConfig>("spawns.toml")
```

## Without Paper

`InkConfig.of` ties a config to any file:

```kotlin
val config = InkConfig.of<PluginConfig>(File("config.yml"))
config.loadOrCreate()
```

It reads nothing by itself: call `loadOrCreate()` or `load()`.

Next: [Config classes](Config-classes)
