# Resuming a save

There's no separate resume step. Saving into a world name that already exists adds to it.

- Chunks the bot sees again are overwritten with the newer copy
- Chunks it doesn't revisit stay as they were
- Container contents stay until the bot opens that container again
- `level.dat` and the world settings are never rewritten

So a proxy restart, a disconnect or `worldsaver off` and `on` again all just carry on where they left off, as long as the name is the same.

## Automatic names change every day

With automatic naming, the folder is `<server>-<date>`. A session that starts on a new day goes into a new folder. Set a fixed name with `worldsaver name <name>` to keep one world.

## Don't resume a world you've played in

Opening a save in singleplayer lets Minecraft generate new terrain around it and change what's there. Resuming afterwards mixes that in. Copy the folder to your `saves` folder instead of opening it in place, and keep the original for the bot.

## Version

A world started on one Minecraft version should only be resumed on that version. A ZenithProxy bot moved from 1.21.4 to 26.3 should start a new world name.
