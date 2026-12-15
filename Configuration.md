# Configuration

Settings live in `plugins/config/world-saver.json`, next to the proxy. The commands change this file for you. If you edit it by hand, stop the proxy first.

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `false` | Saving on or off |
| `worldName` | `""` | Folder name. Empty means `<server address>-<date>` |
| `outputFolder` | `"world-saver"` | Where world folders go. Relative paths start at the proxy folder |
| `saveIntervalSeconds` | `30` | How often changed chunks are written |
| `saveContainers` | `true` | Save the contents of containers the bot opens |
| `skipEmptyChunks` | `false` | Don't write chunks that hold only air |
| `safeGameRules` | `true` | Write the safe game rules below into a new world |
| `saveInQueue` | `false` | Save while the bot sits in a queue server |

## When chunks are written

- A chunk is written when the server unloads it from the bot, which happens when the bot moves away
- Chunks that changed are written every `saveIntervalSeconds`
- Everything loaded is written when the bot changes dimension, switches server, relogs, or disconnects cleanly, and on `worldsaver save` and `worldsaver off`

A crash or a hard kill loses at most the changes since the last interval.

## The new world's settings

These are written once, when the world folder is created. An existing world keeps whatever it has.

- Creative mode, cheats on, peaceful
- Time stopped at noon
- Everything outside the saved area is empty void, in all three dimensions
- The Ender Dragon counts as already killed, so the End doesn't start a fight

With `safeGameRules` on, the world also gets: keep inventory on, mob spawning off, daylight cycle off, weather cycle off, mob griefing off, fire spread off, vine spread off, and no wandering traders, patrols or wardens. This stops the copy from changing on its own when you open it.
