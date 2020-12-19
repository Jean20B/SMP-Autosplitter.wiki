# Super Mario: Mushroom Chaos- LiveSplit Autosplitter
This LiveSplit autosplitter for Super Mario: Mushroom Chaos has 3 features:
* Starts automatically the timer when you press "Start Game"
* Splits when a new level is loaded (and when you hit the final interrogation block to complete the game)
* Resets when the game restarts

Note: levels in settings can't be disabled

## Links

* [Super Mario: Mushroom Chaos](https://mfgg.net/index.php?act=resdb&param=02&c=2&id=548)
* [LiveSplit](https://livesplit.org/)
* [Speedrun.com - SMMC](https://www.speedrun.com/smmc)

## How to activate the autosplitter
Open **LiveSplit** -> **Edit Splits...** -> Set the **game name** (Super Mario: Mushroom Chaos) -> Press **Activate**

## How does the script work?
There is an address in the game (`0x2801E`) where a text (a `string`) is located, and this text gives the title of the level or menu that is currently loaded.

So I use this text to know when a new level is loaded.

However there are loading times (~ 1-3 seconds), and the timer can start or split before it's done loading, so I use the camera position to know when it's done loading.

Addresses:
* Horizontal position: `0x27828` (`ushort`) (starts at 0 for each level)
* Vertical position: `0x2782A` (`ushort`) (starts at 800 for each level)


For the end of the game, I use the thing that prevents Mario to move when the level is finished.

It's a `byte` in (`0x2787C`). I call this byte `freezemario`. Mario can move when freezemario = 255, and he can't when freezemario = 0.