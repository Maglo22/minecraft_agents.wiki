Welcome to the Minecraft Agents Wiki!

## How does it work?
The agents are programmed in JavaScript using the [Mineflayer](https://github.com/PrismarineJS/mineflayer "Mineflayer") API by [PrismarineJS](https://github.com/PrismarineJS "PrismarineJS"). With it, you can simulate a player entity in any multiplayer server.

## What you need
- A Mojang account.
- A copy of [Minecraft Java Edition](https://www.minecraft.net/en-us/ "Minecraft").
- A multiplayer server. You can create a local server to test your bot, follow [this tutorial](https://minecraft.gamepedia.com/Tutorials/Setting_up_a_server "Set up a local server") to set up one.

_Sidenote: If you own [Minecraft Bedrock Edition](https://www.microsoft.com/es-mx/p/minecraft-for-windows-10/9nblggh2jhxj?activetab=pivot:overviewtab "Minecraft for Windows 10") (Windows 10) you can program the [Agent mob](https://minecraft.gamepedia.com/Agent "Agent") and make him follow instructions using [MakeCode](https://minecraft.makecode.com/about "MakeCode")._

## Installation
If you don't have [Node.js](https://nodejs.org/en/ "Node.js"), install it. We need it to get the [npm](https://www.npmjs.com "npm") packet manager.

Use `npm install mineflayer` to get the API.

You can create a _package.json_ file for easy installation of all the dependencies of a project across devices. Use `npm init -y` to generate one.

## Features
Mineflayer provides a rich feature list to create a Minecraft bot:
- Entity knowledge and tracking.
- Block knowledge.
- Basic physics and movement.
- Attacking entities and using vehicles.
- Inventory management.
- Crafting, chest, dispensers, enchantment tables.
- Digging and building.
- Activating blocks and using items.
- Chat.
- Misc stuff (know health, know whether it is raining).

There are third party plugins that add other features on top of these ones. Essentially other libraries that you can also install with _npm_.

**Important:** _As of October 2019, the Mineflayer API supports Minecraft Java Edition up to version 1.12._

## Documentation
You can access the documentation for the API [here](https://github.com/PrismarineJS/mineflayer/blob/master/docs/api.md "Documentation").

## The Agents
Click [here](https://github.com/Maglo22/minecraft_agents/wiki/Agents "Agents") to see the basics of how a bot can be created with the API and how its able to _sense_ the game world. Also, checkout how the agents in this repository operate, with the help of diagrams.

### Path Finding
For more information about teh A* mineflayer implementation click [here](https://github.com/Maglo22/minecraft_agents/wiki/A*-Path-Finding)

### Videos
Click the name to see the agent in action:
- [Follower](https://youtu.be/bMazv463tZI).
- [Lumberjack](https://youtu.be/r4Qd74xZtn0).
