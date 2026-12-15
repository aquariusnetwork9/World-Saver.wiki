# What gets saved

A save is a copy of what the bot was sent, written as it moves. World Saver never asks the server for anything extra. It only writes what the bot already received.

## Saved

- **Terrain and biomes** for every chunk the bot loads, at the moment it was last seen. Blocks that change while the bot is nearby are saved in their new state.
- **Block entities** as the server sends them: sign text, banner patterns, skulls, beds, spawners, lecterns, decorated pots and the rest. What a server sends here varies; whatever arrives is kept.
- **Containers the bot opens**, with their items. See [Containers](Containers).
- **Every dimension.** Overworld, Nether, End and custom dimensions each go in their own folder inside the same world.

## Not saved

- **Containers the bot never opened.** The server only sends a container's items when a player opens it. An unopened chest is saved as an empty chest.
- **Ender chest contents inside the world.** They hold the opener's own items, so they go to a separate `ender_chests/<player>.dat` file instead. See [Containers](Containers#ender-chests).
- **Entities.** Mobs, animals, villagers, item frames, paintings, armor stands, minecarts and boats are not saved. Neither are other players.
- **Your bot's inventory, XP and position.** Opening the save puts you in creative at the spot where the bot was when the world was first created.
- **Filled maps.**
- **Pending redstone ticks and other server-only state.** See [Why machines and redstone load stopped](Why-Machines-Load-Stopped).

## Item details

Saved items keep their id, count, custom name, enchantments, stored enchantments (books), damage, and the contents of shulker boxes and other container items. Other item data such as potion effects, book text, dyed colours, armor trims and firework settings is dropped, so those items come out as plain versions of themselves.

## Lighting

Light isn't copied. Minecraft recalculates it the first time each chunk loads, so the first visit to an area is a little slower.

## Queue servers

Nothing is saved while the bot sits in a queue, like the 2b2t queue. Saving starts once the bot is in the real world. Turn on `saveInQueue` in [Configuration](Configuration) if you want the queue world too.
