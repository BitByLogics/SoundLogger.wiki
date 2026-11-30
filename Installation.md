# Installation

SoundLogger is client-side only. Install it on your own client, not on a server.

## Requirements

* [Fabric Loader](https://fabricmc.net/use/)
* [Fabric API](https://modrinth.com/mod/fabric-api)

## Choosing a jar

Minecraft 1.21.11 is the last obfuscated release and 26.x is unobfuscated, so one jar cannot cover both. Download the jar that matches your game version from the [releases page](https://github.com/BitByLogics/SoundLogger/releases).

| Jar | Minecraft | Java |
|:---|:---|:---|
| `soundlogger-<version>+1.21.11.jar` | 1.21.11 | 21 |
| `soundlogger-<version>+26.3.jar` | 26.3 | 25 |

Put the jar in your `mods` folder next to Fabric API and start the game.

## Keybinds

| Key | Action |
|:---|:---|
| R | Start / stop recording |
| Y | Open the capture menu |

Both can be rebound under Options > Controls > Key Binds > SoundLogger.

## Files

Everything is stored in `config/soundlogger/`:

| Path | Contents |
|:---|:---|
| `captures.json` | Capture history |
| `exports/` | Files written by **Save to File** |
