For this, we need to build an object with the following parameters:

```javascript
const results = aStar({
      start: new Node(start, 0),
      isEnd: actualIsEnd,
      neighbor: getNeighbors,
      distance: distanceFunc,
      heuristic: heuristic,
      timeout: timeout
    })
...
return results
```
First, we need to define a class node, that will be building the path to follow, or in this case, the possible path that will not kill us.

```javascript
function Node (point, water) {
  this.point = point
  this.water = water
  ...
}
Node.prototype.toString = function () {
  ...
  return this.point.toString() + ':' + this.water
}
```

This will take in consideration the point and the places where there is watter, the dangerous blocks such as lava will not ne added to the node. As stated before, this is just the constructor of the class node.
On the other hand, the Node.Prototype.toString, is a needed function to transform the object class node to a string format, since its the input for the A* class. 

The blocks that are added to the node are considered safe. In this case, its better to explain what blocks are NOT safe.

```javascript
...
function isSafe (block) {
    return block.boundingBox === 'empty' &&
      !bot.navigate.blocksToAvoid[block.type]
  }
...
```

This function is the one that defines what a safe block is (or what is NOT a sefe one), first, the blocks to avoid is an array of dangerous blocks to avoid, such as lava. 

```javascript
...
blocksToAvoid = {
    51: true, // fire
    59: true, // crops
    10: true, // lava
    11: true // lava
  }
...
```
In this case, we dont want the bot to even consider walking in this blocks, like fire, lava, lava flow and in our case, we dont want the bot to just walk and destroy our crops, so its considered a block to avoid.

**Another thing, the numbers in `51: true,` are ID's that are given by how minecraft organizes their objects. For more information about minecraft ID's in case you cant to add more objectso to avoid, you can click [Here](https://minecraft-ids.grahamedgecombe.com)

Lets continue...

We have defined what a safe block is, but we need to have a structure for us to use in order to fill "something" that has the possible route to follow, and that "something" is called a Graph. 
First, Whats a Graph? 

To make it simple, is like a map, with all the roads we can take in order to get from point A to point B. This structure will help the bot to decide the best nodes to follow in order to get to the destination faster and the safest. A node is a point in this "map" that we are building, here is an example:

![Graph example](https://www.siepman.nl/blogimages/graph.png)

Lets say we want to get from B to H, in this example, there are two ways to get there, following B -> E -> H or B -> D -> H. You might have noticed that there are small numbers on the roads that conects the nodes, that is the cost of getting there. In our case, the cost will be evaluated in the danger or "possibility" of getting to that position and the distance.

The distance is calculated using the following function:

```javascript
function distanceFunc (nodeA, nodeB) {
  return nodeA.point.distanceTo(nodeB.point)
}
```
In order to build this Graph, we need to get rid of the blocks that are dangerous, so we dont have a map with good routes and bad routes. To make it as fast as possible, we build the map only with safe blocks. So, now that we are here, its time to explain in detail the following function:

```javascript
```

```javascript
function getNeighbors (node) {
    const point = node.point
    const isSafeA = isSafe(bot.blockAt(point.offset(0, 2, 0)))
    const result = []
    ...
```
The point is where we can walk, the isSafeA, calls a function that checks if the block at x=0, y=2 and z=0 is safe. The minecraft player is 2 blocks tall, so if there is a road that is 2 block tall, he will not be able to go there since he can jump 1 block tall, thats why it checks that block.
The result is the actual Graph that we will be building along the function.

We will be using three more variables to check if its possible to walk/jump/drop that block.

```javascript
const isSafeA = isSafe(bot.blockAt(point.offset(0, 2, 0)))
const blockB = properties(pointB)
const blockC = properties(pointC)
const blockD = properties(pointD)
```

Lets start with blockB.
```javascript
const pointB = pointAt(1, 1)
      const blockB = properties(pointB)
      if (!blockB.safe) {
        // we can do nothing in this direction
        return
      }
```
This point checks if the next block is safe, remember the isSafe function? well, that is the one that changes the attribute safe of each block. 
If the block is not safe, then, it will not add it to the result[].

BlockC:
```javascript
const pointC = pointAt(1, 0)
      const blockC = properties(pointC)
      if (!blockC.safe) {
        // can't walk forward
        if (!blockC.physical) {
          // too dangerous
          return
        }
        if (!isSafeA) {
          // can't jump
          return
        }
        blockH = properties(pointAt(1, 2))
        if (!blockH.safe) {
          // no head room to stand on c
          return
        }
        // can jump up onto c
        result.push(pointB)
        return
}
```
The first if is the same as the BlockB, that checks if the block is safe or not, in the second one consists in blocks that are higher to the limit of dropping distance, the bot can only handle a 3 block tall drop without damage, anything taller will hurt him, so thats the physical attibute.
After that the isSafeA will check if the bot can jump the next block, meaning that its 1 block tall, 2 or more is a false result. 

The blockH is a block that is available but might not allow the bot to stand. In other words, if the bot has a 1 block tall with a 1 empty block of air and on top of it another block, it will trigger the "i can jump the 1 tall block" but will see that there is another block preventing the bot to be able to stand, since it is 2 blocks tall instead of 1 block. 

After all those "ifs" if none of them are triggered and the blockB was safe and didnt landed on any if, then, the blockB is added to the result[].

Lets go to blockD.
```javascript
const pointD = pointAt(1, -1)
      const blockD = properties(pointD)
      if (blockD.physical) {
        // can walk onto d. this is the case of flat ground.
        result.push(pointC)
        return
      }
      if (blockD.safe) {
        // safe to drop through d
        const pointE = pointAt(1, -2)
        blockE = properties(pointE)
        if (blockE.physical) {
          // can drop onto e
          result.push(pointD)
        } else if (blockE.safe) {
          // can drop through e
          const pointF = pointAt(1, -3)
          const blockF = properties(pointF)
          if (blockF.physical) {
            // can drop onto f
            result.push(pointE)
          } else if (blockF.safe) {
            // can drop through f
            const blockG = properties(pointAt(1, -4))
            if (blockG.physical) {
              result.push(pointF)
            }
          }
}
```
To make it simple, this block of code, will check if the player can drop the "void" and for void am talking about a block you are standing that has no block next to it, and has to drop or fall. First it checks if the next block is flat:
```Javascript
...
if (blockD.physical) {
        // can walk onto d. this is the case of flat ground.
        result.push(pointC)
      ...
```
If thats the case, it will add that block to the result[].
The next chunk of code, its the three possible ways you can drop, 2 block drop, 3, and 4 block drop
```Javascript
...
if (blockD.safe) {
        // safe to drop through d
        const pointE = pointAt(1, -2)
        blockE = properties(pointE)
        if (blockE.physical) {
          // can drop onto e
          result.push(pointD)
        } else if (blockE.safe) {
          // can drop through e
          const pointF = pointAt(1, -3)
          const blockF = properties(pointF)
          if (blockF.physical) {
            // can drop onto f
            result.push(pointE)
          } else if (blockF.safe) {
            // can drop through f
            const blockG = properties(pointAt(1, -4))
            if (blockG.physical) {
              result.push(pointF)
            }
...
```
It checks every possible way to drop, and if they are safe, they are added to the result[] graph.

If you want to change the limit of the bot to drop, or increase it (you monster >:l) simply add more lines or reduce them. For example, lets not make it drop 4 blocks, we simply remove this:
```Javascript
...
else if (blockF.safe) {
            // can drop through f
            const blockG = properties(pointAt(1, -4))
...
```
Now, there are tons of functions that check if the bot can or cannot do actions, to make it simple, if the bot can do an action, that node is added to the result[], if not, then nothing happens. 
Functions that will not be explained because they are super similar to the last ones are like:
```Javascript
if (canJumpForward && blockI.safe && blockJ.physical) {
        // can jump over and up onto j
        result.push(pointI)
      }
```
This checks if you can jump to another block if there is a gap between them.
Other functions are if the bot can jump and then drop, walk and then drop, etc. like this one:
```Javascript
...
      const pointL = pointAt(2, -2)
      const blockL = properties(pointL)
      let canLandOnL = false
      if (blockI.safe && blockJ.safe && blockK.safe && blockL.physical) {
        // can walk and drop onto l
        canLandOnL = true
        result.push(pointK)
      }
...
```

We finally finished building the graph, whats next? well, am glad you asked, its time to define the heuristic. In our case, it will give numbers/values to the roads of the map we have bubilt. The formula is simple, the distance of node to end + 5 times the value of the "isWatter" attribute. If the block is watter, the value would always be cero, since we kind of want the bot to consider swiming as a last resource. We are taking the bigges value.

This will give us all the values of nodes in relation to the distance:
```Javascript
function createHeuristicFn (end) {
  return function (node) {
    return node.point.distanceTo(end) + 5 * node.water
  }
}
```
Now we can build the A* object, since we have the heuristic, the neighbors, the actual state, the end state (the place the bot needs to go), the distance from actual state to end state and a timeout, so the bot wont travel infinite distances without getting to the destination. 
```Javascript
const timeout = params.timeout == null ? DEFAULT_TIMEOUT : params.timeout
    const endRadius = params.endRadius == null ? DEFAULT_END_RADIUS : params.endRadius
    const tooFarThreshold = params.tooFarThreshold == null ? TOO_FAR_THRESHOLD : params.tooFarThreshold
    let actualIsEnd = params.isEnd || createIsEndWithRadius(end, endRadius)
    const heuristic = createHeuristicFn(end)
```
After that, the best path is selected and as a result, we will have a set of coordenates that the bot will blindly follow to the destination, dont worry, it wont die, since all the multiple paths were "safe" already and he only used the closests one. 