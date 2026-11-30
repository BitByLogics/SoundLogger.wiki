# Plugin Code

The Paper/Spigot code format generates a Java class that plays the capture with the right timing using the Bukkit scheduler.

## Using it

1. Set **Format** to Paper/Spigot Code in the export screen.
2. Copy the code or save it to a file.
3. Add the class to your plugin and call its `play(...)` method.

The generated class contains an array of steps (delay, sound, category, volume, pitch and offset) and a `play(...)` method that schedules each one with `Bukkit.getScheduler().runTaskLater`.

The **Position** option controls how locations are built:

| Position | Result |
|:---|:---|
| Relative | `play(Plugin, Location)` plays sounds at offsets from the location you pass in |
| Absolute | `play(Plugin, World)` plays sounds at the recorded coordinates in the world you pass in |
| Same Spot | `play(Plugin, Location)` plays every sound at the location you pass in |
