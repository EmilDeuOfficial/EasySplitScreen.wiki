# Commands

Main command: `/splitscreen`
Alias: `/ess`

These are client commands. They work only in your own singleplayer world and need no permission.

---

## Overview

| Command | Description |
|---|---|
| `/splitscreen on` | Open the name picker |
| `/splitscreen off` | Stop split screen |
| `/splitscreen status` | Show whether it is running and the current settings |
| `/splitscreen reload` | Read the settings file again |

---

## `/splitscreen on`

Opens the name picker. After you pick a name, the second game starts (or, if it already waits in the background, joins at once) and both windows arrange themselves.

---

## `/splitscreen off`

Stops split screen. Player 2 leaves and their game closes. Your window goes back to fullscreen.

---

## `/splitscreen status`

Shows whether split screen is running, then the name of player 2, the layout and the frame rate limit.

---

## `/splitscreen reload`

Reads `config/easysplitscreen.properties` again. Use it after editing the file by hand. Changed settings apply the next time split screen starts.
