## Configuration

```yml
# Config version, used internally for auto-updating the config. Do not edit this.
version: 1
# Configuration for world borders.
border-options:
  # Whether the edges of the world border should "snap" to chunk boundaries (e.g. 512 instead of 500).
  # This can look better on map plugins when there is no padding.
  align-to-chunk: false
  # How often, in ticks, players are checked for being outside of the world border.
  check-interval: 20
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
# Configuration for map integrations, namely BlueMap and Dynmap.
map-options:
  # Whether specific integrations should be loaded.
  enable:
    bluemap: true
    dynmap: true
  # The label displayed in map UIs and when clicking on the border.
  label: "World Border"
  # The hexadecimal color code of the world border shown on the map.
  # For help with this, visit a site like https://www.color-hex.com/
  color: FF0000
  # Whether the border should be shown in the UI by default (Dynmap-only).
  hide-by-default: false
  # The line weight of the border (Dynmap-only).
  weight: 3
  # The line priority of the border (Dynmap-only).
  priority: 0
```