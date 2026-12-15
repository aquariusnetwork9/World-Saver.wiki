# Troubleshooting

## The plugin doesn't load

Look in the proxy log at startup.

- `not compatible with current MC version`: the jar is for a different Minecraft version than the proxy. Pick the jar that matches the version in your proxy's release name. See [Installing](Installing).
- `NoClassDefFoundError` mentioning `com/zenith` or `com/aquarius`: you used the ZenithProxy jar on AquariusProxy or the other way around.
- `World Saver could not load its block tables`: the jar is damaged. Download it again.

## Nothing is being saved

- `worldsaver status` says Saving off: run `worldsaver on`.
- The bot is in a queue. Saving starts once it's in the real world.
- The bot isn't connected. Chunks only come in while it's online.
- Chunks written only climbs when the bot moves away from chunks or every interval. Run `worldsaver save` to write everything right now.

## Failed chunks in the status

Status shows a count and the last error. The proxy log has a `Skipping chunk` line for each one.

- `AccessDeniedException` or `Access is denied`: the proxy can't write to the folder. Check permissions, or whether antivirus or a sync tool like OneDrive is locking it.
- `No space left on device` or `There is not enough space`: the disk is full.
- `chunk too large`: one chunk compressed to more than 1 MB. It's skipped. This is very rare.

Fix the cause, then run `worldsaver save`. Nothing already written is lost.

## A container came out empty

- The bot never opened it, or it opened the screen more than 3 seconds after the click. Open it again.
- Container saving is off. Check `worldsaver status`.
- It's an ender chest. Its contents are in `ender_chests/<player>.dat`, not the block.

## The world opens with no terrain

Make sure the folder holding `level.dat` sits directly in `saves`, not one level deeper. Check that you're opening it on the same Minecraft version as the proxy, or newer.

Run `worldsaver status` and check the Folder line. That's the exact folder being written.
