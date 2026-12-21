# Configuration

Change the settings with Mod Menu, or edit `config/easysplitscreen.properties` and run `/splitscreen reload`. Changed settings apply the next time split screen starts.

---

## Default config

```properties
layout=STACKED
guestName=Player2
guestMemoryMb=0
fpsLimit=60
prepare=AUTO
profiles=Player2
playerOne=KEYBOARD
```

---

## `layout`

`STACKED` puts player 1 on top and player 2 below, like on consoles. `SIDE_BY_SIDE` puts them next to each other.

## `guestName`

The name player 2 uses. It is set to the name you picked last. A name has 3 to 16 characters: letters, digits and `_`.

## `guestMemoryMb`

Memory for the second game in megabytes. `0` picks the amount automatically from the memory your computer has.

## `fpsLimit`

Frame rate limit for both windows. Limiting both keeps one game from taking the graphics card away from the other. Player 2 and player 1 each keep their own render distance and video settings.

## `prepare`

- `AUTO` loads player 2 in the background when a controller is free, so joining takes a few seconds
- `ALWAYS` always loads player 2 in the background
- `OFF` starts player 2 only when someone joins

A waiting player 2 uses roughly 1.5 GB of memory.

## `profiles`

Comma separated names offered in the name picker. New names are added when someone joins with them.

## `playerOne`

What player 1 plays with:

- `KEYBOARD`: every controller belongs to player 2
- `CONTROLLER`: player 1 keeps the controller they use, the next controller joins as player 2

---

## Player 2's own settings

Player 2 has a game folder of their own at `easysplitscreen/guests/<name>/`. On the first start it receives a copy of your `options.txt`, `config`, `resourcepacks` and `shaderpacks`. After that the two are independent, so player 2 can choose their own shader pack, graphics and mod settings.
