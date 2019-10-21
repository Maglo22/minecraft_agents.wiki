# Agent setup
First we need to import the API. Any other plugin also needs to be imported to allow its use.
```javascript
const  mineflayer  =  require('mineflayer');
```
The bot is created using the _createBot_ method. Here you define some properties:
- `Host` - the server that the agent is going to connect to.
- `Port` - port of the server.
- `Username` - username of the account the bot is going to be using.
- `Password` -   password of the account.
- `Version` - the version of the server you are connecting to.

_Username and password can be optional if you connect to a server with **online-mode** set to **false**._

In this case, the properties are passed as parameters from the console line. 
```javascript
const  bot  =  mineflayer.createBot({
	host:  process.argv[2],
	port:  parseInt(process.argv[3]),
	username:  process.argv[4]  ?  process.argv[4]  :  'Agent',
	password:  process.argv[5],
	version:  false  // false -> auto detection of server version
});
```
# Programming the agent
Once an instance of a bot exist, it begins to **listen** to the many **events** that can happen on the game world of the server it connected to. As an example:
```javascript
bot.on('rain',  ()  =>  {
	let  r  =  Math.floor(Math.random()  *  5);
	dialogOptions(bot.isRaining,  r);
});
```
This is telling the bot to do something (write on chat a message, thats what happens on `dialogOptions`) once it detects that its raining in game.

This is the main _sensor_ of the bot, and how we can tell him to do something. Listening for the `'chat'` event, we cane make the bot follow commands:
```javascript
bot.on('chat',  (username,  message)  =>  {
	if  (username  ===  bot.username)  return;

	const  command  =  message.split(' ');
	const  player  =  bot.players[username].entity;  // player chatting

	switch  (true)  {
		case /^keyword$/.test(message):
			doSomething();
			bot.chat('I did this thing.');
			break;
		case /^anotherKeyword param1 param2$/.test(message):
			doAnotherThing(command[1], command[2]);
			bot.chat('I did this other thing.');
			break;
	}
});
```
As you can see in the second case, the `command` constant is used to split a message so we can have functions that receive parameters directly from the chat in-game.
`if  (username  ===  bot.username)  return;` is here so the bot ignores its own messages in chat.

# The Agents
There are two agents in this repository:
- [Follower](#Follower).
- [Lumberjack](#Lumberjack).

Each has its own goal and functions programmed to achieve it. The follower, as the name implies, follows a player once it detects the command to do so; it can also craft items. The lumberjack was programmed to find and collect wood, chopping nearby trees.

Checkout their diagrams to see how they operate:

## Follower

### Primary loop

![Primary agent loop diagram](https://github.com/Maglo22/minecraft_agents/blob/master/docs/diagrams/agent_general.png)

On code:
```javascript
bot.once('login',  ()  =>  {
	console.log('\n--- Agent joined the server ---\n');
	bot.chat('Hello there');
});

bot.on('rain',  ()  =>  {
	let  r  =  Math.floor(Math.random()  *  5);
	dialogOptions(bot.isRaining,  r);
});

bot.on('health',  ()  =>  {
	let  health  =  bot.health/2;
	bot.chat('<Agent health: '  +  health.toFixed(1)  +  ' hearts>');
});

bot.on('chat',  (username,  message)  =>  {
	if  (username  ===  bot.username)  return;

	const  command  =  message.split(' ');
	const  player  =  bot.players[username].entity;  // player chatting
	playerEntity  =  player;

	switch  (true)  {
		case /^command1$/.test(message):
			doSomething();
			break;
		case /^command2$/.test(message):
			doSomethingElse();
			break;
			
		...
		
	}
});

bot.on('end',  ()  =>  {
	console.log('\n--- Agent quit the server ---\n');
	process.exit(1);
});
```

### Responding to chat commands

![onchat diagram](https://github.com/Maglo22/minecraft_agents/blob/master/docs/diagrams/agent_onchat.png)

On code:
```javascript
bot.on('chat',  (username,  message)  =>  {
	if  (username  ===  bot.username)  return;

	const  command  =  message.split(' ');
	const  player  =  bot.players[username].entity;  // player chatting
	playerEntity  =  player;

	switch  (true)  {
		// follow player
		case /^follow$/.test(message):
		bot.chat('Following '  +  player.username);
		followEntity(player);
		break;
		// stop following
		case /^stop$/.test(message):
		stopFollow();
		bot.chat('No longer following.');
		break;
		// list agent inventory
		case /^list$/.test(message):
		sayItems();
		break;
		// craft and item
		case /^craft [0-9]+ \w+$/.test(message):
		// craft amount item -> craft 64 stick
		findCraftingTable(command[2],  command[1]);
		break;
		// list commands
		case /^commands$/.test(message):
		listCommands();
		break;
		// leave the server
		case /^leave$/.test(message):
		bot.chat('See ya');
		bot.end();
		break;
	}
});
```

### Following player

![Agent following diagram](https://github.com/Maglo22/minecraft_agents/blob/master/docs/diagrams/agent_following.png)

On code:
```javascript
function checkNearestEntity()  {
	nearEntity  = nearestEntity();
	// Sheep
	if  (nearEntity.entityType  ===  91)  {
		if  (!visitedEntities.includes(nearEntity.id))  {
			targetEntity  =  nearEntity;
			  
			bot.chat('Maybe I can shear this sheep...');
			intervalAction  = setInterval(agentAction,  1  *  1000,  'shears',  'hand',  targetEntity);
			visitedEntities.push(targetEntity.id);
			  
			timeoutReFollow  = setTimeout(followEntity,  4  *  1000,  playerEntity);
		}
	}
	// Cow
	else  if  (nearEntity.entityType  ===  92)  {
		if(!visitedEntities.includes(nearEntity.id))  {
			targetEntity  =  nearEntity;

			bot.chat('This cow looks hungry');
			intervalAction  = setInterval(agentAction,  1  *  1000,  'wheat',  'hand',  targetEntity);
			visitedEntities.push(targetEntity.id);

			timeoutReFollow  = setTimeout(followEntity,  4  *  1000,  playerEntity);
		}
	}
	// Chicken
	else  if  (nearEntity.entityType  ===  93)  {
		if  (!visitedEntities.includes(nearEntity.id))  {
			targetEntity  =  nearEntity;
			  
			bot.chat('I have some seeds for this chicken');
			intervalAction  = setInterval(agentAction,  1  *  1000,  'wheat_seeds',  'hand',  targetEntity);
			visitedEntities.push(targetEntity.id);
			  
			timeoutReFollow  = setTimeout(followEntity,  4  *  1000,  playerEntity);
		}
	}
}
```

## Lumberjack

### Lumberjack Primary loop

![Lumberjack loop diagram](https://github.com/Maglo22/minecraft_agents/blob/master/docs/diagrams/Lumber_true.png)

```Javascript
bot.once('login', () => {
    console.log('\n--- Agent joined the server ---\n');
});

bot.on('end', () => {
    console.log('\n--- Agent quit the server ---\n');
    process.exit(1);
});

bot.on('chat', function(username, message) {
    console.log('\n--- Agent is doing something ---\n');
});

```

### Lumberjack chat

![Lumberjack chat commands](https://github.com/Maglo22/minecraft_agents/blob/master/docs/diagrams/Lumber_chat.png)

On code:
```Javascript
//The bot is waiting for commands that arw written in the chat
bot.on('chat', function (username, message) {
    if (username === bot.username)
        return;
    switch (message) {
        //If the user writes chop in the chat the chop() function will be excecuted
    case 'chop':
        chop();
        break
        //If the user writes stop in the chat the bot will stop what he is currently doing, since the chop command will make him work until he dies
    case 'stop':
        bot.chat('stopping');
        stop();
        break;
        //The come command is a simple A* excecution function that sets the current position of the player as a target and uses it as the end of the path to follow
    case 'come':
        const target = bot.players[username].entity
            bot.navigate.to(target.position)
            break;
        //The leave command will make him leave the server after he finishes killing the process.
    case 'leave':
        bot.end();
        break;
    }
});
```

### Lumberjack chop

![Lumberjack chopping trees](https://github.com/Maglo22/minecraft_agents/blob/master/docs/diagrams/Lumber_chop.png)


```Javascript
//This is the most important function of the program, the chop function
function chop() {
    //First it finds a block and gets its position
    bot.findBlock({
        point: bot.entity.position,
        //The block it finds matches the id in this case 17, which means it finds all the wood types of blocks
        matching: 17,
        //How far you want the agent to see, take in consideration that its the updated distance, meaning, if he chops down a tree and finds a new one and goes to chop it, his distance will be 50 blocks from the new tree.
        //This kind of makes it an infinite loop since it would be weird to not see a tree within 50 blocks away.
        maxDistance: 50,
        count: 1,
    }, function (err, blocks) {
        if (err) {
            //If the agent cant find a block, then it will send an error
            bot.chat('Error trying to find Wood: ' + err);
            return;
        }
        if (blocks.length) {
            //Here the agent calls the A* function and sets the path to the block sending the final position, a timeout and an end radius.
            var path = bot.navigate.findPathSync(blocks[0].position, {
                    timeout: 1 * 1000,
                    endRadius: 1
                });
            //once it gets the path it will walk to it, this ensures that, he will start walking once he finds a safe path first
            bot.navigate.walk(path.path, function () {
                if (blocks.length) {
                    //This will lock the agents eyes to the wooden block so he will select it with the tool
                    bot.lookAt(blocks[0].position.plus(vec3(0, 0, 0)));
                    //The dig function is called once you are sure the agent is looking at the wooden block
                    dig_front(blocks);
                }
            });
            //You can show a message once the agent has arrived, since this is called every time it chops ONE log then, it will look weir seen the agent telling you he arrived every time he chops down a tree. So its commented in this case
            bot.navigate.on('arrived', function () {
                //bot.chat("I have arrived");
            });
            return;
        } else {
            //If the agent cant find a block, then it will send an error
            bot.chat("I couldn't find any Wood within 50.");
            return;
        }
    });
}
```

### Lumberjack come

![Lumberjack come](https://github.com/Maglo22/minecraft_agents/blob/master/docs/diagrams/Lumber_come.png)

```Javascript
...
case 'stop':
        bot.chat('stopping');
        stop();
        break;
        //The come command is a simple A* excecution function that sets the current position of the player as a target and uses it as the end of the path to follow
    case 'come':
        const target = bot.players[username].entity
        bot.navigate.to(target.position)
        break;
...
```