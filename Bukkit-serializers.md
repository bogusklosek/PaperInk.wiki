`paperink-bukkit` has serializers for four Bukkit types. They are not registered by default:

```kotlin
val serializers = SerializerRegistry().apply {
    register(LocationSerializer)
    register(VectorSerializer)
    register(ColorSerializer)
    register(ItemStackSerializer)
}
val configs = ConfigManager(folder = dataFolder, serializers = serializers, logger = slF4JLogger)
```

## Location

```yaml
spawn:
  world: world
  x: 0.5
  y: 64.0
  z: 0.5
  pitch: 10.0
  yaw: 90.0
```

`pitch` and `yaw` are left out when they are 0. A world that is not loaded reads as a location without a world.

## Vector

```yaml
knockback:
  x: 0.0
  y: 0.4
  z: 1.0
```

## Color

Written as `#RRGGBB`. A section with `red`, `green` and `blue` is read too.

```yaml
glow: "#FF8800"
```

## ItemStack

```yaml
reward:
  type: DIAMOND_SWORD
  displayName: "<gold>Champion's blade"
  lore:
    - "<gray>Given to the winner"
  enchantments:
    sharpness: 5
  itemFlags:
    - HIDE_ENCHANTS
  unbreakable: true
  damage: 10
  customModelData: 1001
```

| Key | Value |
|---|---|
| `type` | a material name; the only required key |
| `amount` | left out when it is 1 |
| `displayName`, `lore` | [MiniMessage](https://docs.advntr.dev/minimessage/format.html) text |
| `enchantments` | enchantment key to level; `minecraft:` may be left out |
| `itemFlags` | `ItemFlag` names |
| `unbreakable`, `damage` | |
| `customModelData` | one number, or a section with `floats`, `flags`, `strings` and `colors` |
| `leatherColor` | a color for leather armor; read, but not written yet |

Unknown enchantments and item flags are skipped. ItemStacks need a running server, so load such configs in `onEnable`, not earlier.
