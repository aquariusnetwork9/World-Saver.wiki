# Why machines and redstone load stopped

A running redstone machine has scheduled ticks: a repeater about to switch, a torch about to flip, an observer about to pulse. These live only on the server. The client is never told about them, so the bot never has them to save.

Minecraft doesn't re-check redstone when a chunk loads. A saved machine keeps the exact state it had at the moment it was saved and waits. A clock has no resting state, so it always loads frozen partway through a cycle.

Some block state is server-only too:

- A comparator's stored signal strength reads 0 in the save
- Hopper transfer cooldowns aren't saved; hoppers pick up once they run
- Crafter progress, sculk sensor vibrations and sculk shrieker warning levels aren't sent to clients

A comparator reading a chest the bot never opened sees an empty chest, because that's what was saved.

## Getting a machine going

Give it one block update. Flip a lever, press a button, or break and replace one piece of redstone dust, a repeater or a torch in the line. One update per machine is enough.

Pistons caught mid-move finish moving right after the chunk loads.
