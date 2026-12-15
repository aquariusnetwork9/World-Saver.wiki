# Commands

All commands start with `worldsaver`. The short alias is `wsave`. They work in the proxy terminal, in Discord, and in game through the proxy's command prefix, like any other proxy command.

| Command | What it does |
| --- | --- |
| `worldsaver` | Shows status. Same as `worldsaver status` |
| `worldsaver on` | Starts saving. Everything already loaded is saved first |
| `worldsaver off` | Saves everything loaded, then stops |
| `worldsaver status` | Folder, chunks written, chunks waiting, containers captured, ender chest saves, failures |
| `worldsaver save` | Writes every chunk the bot has loaded right now |
| `worldsaver name <name>` | Sets the world folder name. Takes effect right away |
| `worldsaver name auto` | Goes back to `<server>-<date>` naming |
| `worldsaver interval <seconds>` | How often changed chunks are written. 5 to 600, default 30 |
| `worldsaver containers on/off` | Save container contents the bot opens. Default on |
| `worldsaver skipEmpty on/off` | Skip chunks that are only air. Default off |
| `worldsaver safeRules on/off` | Write safe game rules into new worlds. Default on |

Settings changed with commands are stored in `plugins/config/world-saver.json`. See [Configuration](Configuration).
