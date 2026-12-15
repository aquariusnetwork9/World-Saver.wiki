# Opening a saved world

1. Copy the world folder out of `world-saver/` on the proxy machine.
2. Put it in your Minecraft `saves` folder. The world folder itself must sit directly in `saves`, with `level.dat` inside it.
3. Start Minecraft on the same version the proxy runs, or newer, and open it from Singleplayer.

You'll be in creative mode with cheats on, at the spot the bot was standing when the world was first created. Use `/tp` to go where you want.

Copy the folder rather than opening the proxy's copy directly. Minecraft changes a world when you play in it, and those changes would mix into the bot's next save. See [Resuming a save](Resuming).

## What you'll notice

- Everything outside the saved area is void. Walk past the edge and you fall.
- The first time each area loads, Minecraft rebuilds its lighting, so it's slower than usual.
- Chests the bot never opened are empty. See [Containers](Containers).
- No mobs or item frames. See [What gets saved](What-Gets-Saved).
- Redstone sits still until something touches it. See [Why machines and redstone load stopped](Why-Machines-Load-Stopped).

## Running it on a server

The folder works as a server world too. Name it `world` (or whatever `level-name` is in `server.properties`) and start the server.
