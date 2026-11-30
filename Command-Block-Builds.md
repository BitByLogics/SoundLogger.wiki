# Command Block Builds

The command blocks format builds a working sequence in the world so sounds play at the correct time.

## Placing

1. Open a capture and press **Export...**.
2. Set **Format** to Command Blocks and press **Place In World**.
3. Stand where you want the build. It is placed in front of you.
4. When placing finishes, press the stone button to play the sequence.

You need operator permissions, and the build uses the commands sent by your own client.

## How it works

* A scoreboard objective named `soundlogger` holds a timer and a playing flag as fake players (`#t<id>` and `#p<id>`).
* A repeating command block increments the timer every tick while the playing flag is 1.
* Each sound is a chain command block that runs `playsound` when the timer reaches that sound's delay.
* A final block resets the playing flag to 0.
* The stone button resets the timer and starts the sequence.

## Limits

* Builds are capped at 600 blocks. Longer captures are trimmed, and the export screen tells you when this happens.
* Blocks are laid out in rows of 24 in a serpentine pattern.
* Commands are sent two per tick so servers do not kick you for spam. Operators are exempt from the limit, so the build is faster for them.
