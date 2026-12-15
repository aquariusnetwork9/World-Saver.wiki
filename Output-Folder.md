# The output folder

Worlds go in `world-saver/` next to the proxy, one folder per world name. Change the location with `outputFolder` in [Configuration](Configuration).

## Minecraft 1.21.4

```
world-saver/
  <world name>/
    level.dat
    region/          Overworld
    DIM-1/region/    Nether
    DIM1/region/     End
    dimensions/<namespace>/<name>/region/   custom dimensions
    ender_chests/<player>.dat   ender chest contents
```

## Minecraft 26.3

```
world-saver/
  <world name>/
    level.dat
    data/minecraft/world_gen_settings.dat
    data/minecraft/game_rules.dat
    dimensions/minecraft/overworld/region/
    dimensions/minecraft/the_nether/region/
    dimensions/minecraft/the_end/region/
    dimensions/<namespace>/<name>/region/
    ender_chests/<player>.dat
```

The region files are standard Anvil `.mca` files, the same format Minecraft writes. Any world tool that reads Minecraft saves can read them.

`level.dat` and the files in `data/` are only written when the folder is first created. Delete them and the next save writes fresh ones.

## Size

A save takes about as much disk as a singleplayer world over the same area. World Saver doesn't check free space first.

## Sharing a save

The world folder holds no account details. It doesn't contain the bot's name, UUID, inventory or the server address. The folder name might hold the server address if you used automatic naming.
