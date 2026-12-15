# When a save can hold the wrong thing

## A server screen that isn't the container

The bot only knows which block it clicked and which screen opened next. Some servers answer a click with their own screen: a shop, a menu, a claim preview, a lock prompt. If that screen opens within 3 seconds of clicking a container, its items are saved as that container's contents.

Vanilla-style servers like 2b2t don't do this. On servers with menu plugins, turn container saving off (`worldsaver containers off`) or don't click containers that open custom screens.

## Two worlds of the same kind

Saves are split by dimension name. A server network that sends you to several worlds that all call themselves `minecraft:overworld`, like a hub, a resource world and a plot world, puts all of them into the same folder. Their terrain overlaps, and containers at the same coordinates can get each other's items.

Use a different world name for each one. Change it with `worldsaver name <name>` before the bot goes there.

## Things that changed after the bot left

A save shows each chunk as the bot last saw it. Water that flowed, crops that grew, leaves that decayed or blocks players changed after the bot left aren't in it. Send the bot back to refresh an area.
