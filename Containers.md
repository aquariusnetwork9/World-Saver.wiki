# Containers

## How a container is saved

When the bot right-clicks a block and the server opens a screen within 3 seconds, World Saver links that screen to the block. The items shown on the screen become the block's contents in the save, and they update live while the screen stays open.

It doesn't matter who does the clicking. A container you open while logged into the proxy counts, and so does one the bot opens through a proxy command or a module.

Saved: chests, trapped chests, double chests, barrels, shulker boxes, hoppers, droppers, dispensers, furnaces, blast furnaces, smokers, brewing stands, crafters, and any other block whose screen shows its own slots.

## Double chests

A double chest opens as one 54-slot screen. World Saver splits it back into its two halves, the same way Minecraft does, so each half gets the right 27 items.

## Opening it again

A newer look always wins. Open a chest again later and the save holds what's in it now, empty slots included.

If the bot never reopens a chest, its last saved contents stay, even across restarts and later sessions in the same world.

## Not saved

- **Unopened containers.** The server sends nothing about them, so they're saved empty.
- **Ender chests.** They show the opener's items, not the block's.
- **Entity containers.** Minecarts with chests, chest boats, donkeys and llamas aren't saved at all, because entities aren't saved.
- **A screen that opens more than 3 seconds after the click.** On a very laggy server a slow container might be missed. Open it again.

## Turning it off

```
worldsaver containers off
```

Containers are then saved as empty blocks. Contents already in the save stay.
