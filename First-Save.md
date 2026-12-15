# Your first save

## 1. Name the world

```
worldsaver name 2b2t spawn
```

Skip this and the folder is named after the server and today's date, like `connect.2b2t.org-2026-12-14`. That makes a new folder every day. Pick a name if you want one world that keeps growing.

## 2. Turn it on

```
worldsaver on
```

Everything the bot has loaded right now gets saved, and from here on every chunk it loads is saved too. You don't need to stay logged in to the proxy.

## 3. Move the bot around

Walk, fly or pathfind the bot through the area you want. Chunks are written when the bot moves away from them, and changed chunks are written every 30 seconds.

Open every container you want saved. Right-click it with the bot, or log into the proxy and open it yourself. A container the bot never opened is saved empty. See [Containers](Containers).

## 4. Check on it

```
worldsaver status
```

This shows the folder, how many chunks are written, how many are waiting, and how many containers were captured.

## 5. Finish

```
worldsaver save
worldsaver off
```

`save` writes everything the bot has loaded right now. `off` does the same and stops saving. You don't have to turn it off: a save is usable at any moment.

## 6. Open it

Copy the world folder from `world-saver/` next to the proxy into your Minecraft `saves` folder. See [Opening a saved world](Opening-A-Saved-World).
