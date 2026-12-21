# Installation

## Requirements

| Requirement | Version |
|---|---|
| Minecraft | **1.21 to 1.21.11** or **26.1 to 26.4.1** |
| Fabric Loader | **0.18.0 or higher** on 1.21.x, **0.20.1 or higher** on 26.x |
| Fabric API | **Latest for your version** |
| Controlify | **Required** |
| YACL (Yet Another Config Lib) | **Required** |
| Java | **21 or higher** on 1.21.x, **25 or higher** on 26.x |
| Mod Menu | Optional, for the settings screen |

On Minecraft 1.21.0 use Fabric API 0.104.0+1.21.1 or newer, it also runs on 1.21.0.

Forge, NeoForge and Quilt are **not** supported.

---

## Step-by-step

### 1. Install Fabric Loader

Download and run the [Fabric Installer](https://fabricmc.net/use/) for your Minecraft version, or create a Fabric instance in your launcher.

### 2. Download the required mods

Put these in your `mods/` folder, built for your Minecraft version:

- [Fabric API](https://modrinth.com/mod/fabric-api)
- [Controlify](https://modrinth.com/mod/controlify)
- [YACL](https://modrinth.com/mod/yacl)

Controlify and YACL have no build of their own for 26.4.1, the 26.4 builds accept it and work.

### 3. Download EasySplitScreen

Download the jar for your Minecraft version from the [Releases page](https://github.com/EmilDeuOfficial/EasySplitScreen/releases):

- `EasySplitScreen_1.0_1.21.x.jar` for 1.21 to 1.21.11
- `EasySplitScreen_1.0_26.x.jar` for 26.1 to 26.4.1

Put it into the same `mods/` folder.

### 4. Start the game and open a world

Open a singleplayer world. Split screen works only in your own world, never on a server.

---

## First use

Press Options (Start) on a controller, or open the pause menu and click **Splitscreen**. Pick a name for player 2. The second game starts, joins your world and both windows arrange themselves.

---

## Updating

1. Close the game
2. Replace the old EasySplitScreen jar with the new one
3. Start the game

Settings and the folders of player 2 are kept.

---

## Uninstalling

1. Run `/splitscreen off` or close the second window
2. Close the game
3. Delete the EasySplitScreen jar from `mods/`

The folder `easysplitscreen/` in your game folder holds the settings of player 2 and can be deleted as well.
