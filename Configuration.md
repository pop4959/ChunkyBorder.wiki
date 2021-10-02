## Configuration

```yml
# Config version, used internally for auto-updating the config. Do not edit this.
version: 1
# Configuration for world borders.
border-options:
  # How often, in ticks, players are checked for being outside of the world border.
  check-interval: 20
  # Whether the edges of the world border should "snap" to chunk boundaries (e.g. 512 blocks instead of 500).
  # This can look better on map plugins when there is no padding.
  align-to-chunk: false
  # The message that is shown to players when they go outside of the world border.
  message: "&cYou have reached the edge of this world."
  # Should the message be displayed in the action bar, or in regular chat?
  use-action-bar: true
  # The effect to display when players go outside of the world border.
  # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Effect.html
  effect: ender_signal
  # The sound to play when players go outside of the world border.
  # https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html
  sound: entity_enderman_teleport
  # Should mob spawning be prevented beyond the world border?
  prevent-mob-spawns: true
  # Should ender pearls work at all past the world border?
  prevent-enderpearl: false
  # Moves the vanilla world border automatically when adding a square border.
  sync-vanilla: false
# Configuration for map integrations, including BlueMap, Dynmap, and Pl3xMap.
map-options:
  # Whether specific integrations should be loaded.
  enable:
    bluemap: true
    dynmap: true
    pl3xmap: true
  # The label displayed in map UIs and when clicking on the border.
  label: "World Border"
  # Whether the border should be shown in the UI by default (Dynmap-only).
  hide-by-default: false
  # The hexadecimal color code of the world border shown on the map.
  # For help with this, visit a site like https://www.color-hex.com/
  color: FF0000
  # The line weight of the border (Dynmap-only).
  weight: 3
  # The line priority of the border (Dynmap-only).
  priority: 0
```