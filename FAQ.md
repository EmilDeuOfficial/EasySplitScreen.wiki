# FAQ

### Do I need a second Minecraft account?

No. Player 2 picks a free name. The second game joins your own world over `127.0.0.1` with a one-time ticket, and your access token is not given to it.

### Can I use it on a server?

No. Split screen works only in your own singleplayer world.

### Pressing Options (Start) on my controller opens the pause menu

- Make sure the controller is on and awake. Wireless controllers fall asleep, move a stick first
- Check that `playerOne` is `KEYBOARD`, or that the controller is not the one player 1 plays with
- Controlify and YACL must be installed, the mod does not start without them

The mod turns the pause menu opened by a controller into the name picker. If it still shows the pause menu, send the `latest.log` of your game, it contains the line `Controller ... asks to join` when the press was noticed.

### Player 2's controller does nothing

Switch the controller on before you start split screen. When player 1 plays with keyboard and mouse, player 2 takes whichever controller Controlify finds, also one that shows up a little later. Controlify must support your controller.

### The second window is behind the task bar

The windows cover the task bar only while one of the two games is in front. If you switch to another program they go behind it, so that program stays usable. Click one of the games and both come back to the front.

### Both players hear each other through the microphone (Simple Voice Chat)

Both games use the same microphone by default and pick it up twice, which causes an echo. Choose a different audio device for player 2 in their own Simple Voice Chat settings, or use one headset per player.

### The frame rate is low

- Lower the render distance of player 2 and the `fpsLimit`
- Install Sodium, Lithium and FerriteCore, they help both games
- Shaders are the most demanding setting: use a light shader pack for player 2 or none

### How much memory does it need?

Each game needs its own memory. Player 2 gets an automatic amount, or set `guestMemoryMb`. With `prepare=AUTO` a waiting player 2 uses roughly 1.5 GB even before anyone joins, set `prepare=OFF` to avoid that.

### Where are the settings of player 2?

In `easysplitscreen/guests/<name>/` inside your game folder. It is a normal game folder with its own `options.txt`, `config` and `shaderpacks`.

### What happens when player 2's game crashes?

Your game keeps running and shows a message. Start split screen again to bring player 2 back.

### Which mods have no build for every version?

Xaero's Minimap, Xaero's World Map and FerriteCore have no build for 1.21.2. Zoomify has none for 26.4.1. Sodium, Iris, Mod Menu, Jade, Simple Voice Chat and Lithium exist for every supported version.
