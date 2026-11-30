# Exporting

Press **Export...** on a capture to open the export screen. A live preview shows exactly what will be exported.

## Options

| Option | Description |
|:---|:---|
| Format | Commands, Command Blocks or Paper/Spigot Code |
| Position | **Relative** uses `~ ~ ~` offsets from where the capture started, **Absolute** uses the recorded coordinates, **Same Spot** plays every sound at one position |
| Targets | The selector sounds are played to (default `@a`). Not used for plugin code |
| Delays | Adds a comment with the delay before each command (commands format only) |
| Slash | Adds a leading `/` to each command (commands format only) |

## Buttons

| Button | Action |
|:---|:---|
| Copy | Copy the preview to the clipboard |
| Save to File | Write the preview to `config/soundlogger/exports/` |
| Place In World | Build the command-block sequence (command blocks format only) |
| Back | Return to the capture |

## Commands format

A list of `/playsound` commands, one per sound. Because sounds are played at different times, each command carries its delay as a comment when **Delays** is on. Use it to build your own function or datapack.
