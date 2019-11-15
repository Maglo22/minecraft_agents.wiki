The agents' path finding is done by feeding a [generic implementation of A*](https://github.com/andrewrk/node-astar) in JavaScript, made by [Andrew Kelley](https://github.com/andrewrk).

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

The class `Node` is how the path gets constructed for the agent to follow.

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

In the constructor of the `Node` class, its taken in consideration the points and the places where there is water and dangerous blocks, such as lava; these blocks are avoided, they are not added to the node.

`Node.Prototype.toString` transforms the node object to a string format, since its what the A* function expects.

***

Only blocks that are considered __safe__ are added to the path.

```javascript
...
function isSafe (block) {
    return block.boundingBox === 'empty' &&
      !bot.navigate.blocksToAvoid[block.type]
  }
...
```

`isSafe` defines what a safe block is (or what is __not__ a safe block).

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

`blocksToAvoid` is an array of dangerous blocks to avoid, such as lava. We don't want the bot to even consider walking in these blocks. Crops are marked as unsafe to avoid any situation where the bot could destroy them.

_The numbers  (`51, 59, 10, 11`) are ID's that are given by how minecraft organizes their objects. For more information about minecraft ID's, in case you want to add more blocks to avoid, you can click [Here](https://minecraft-ids.grahamedgecombe.com)_

## Graphs

We have defined what a safe block is, but we need to have a structure for us to use in order to fill "something" that has the possible route to follow, and that "something" is called a Graph. 

### What's a Graph? 

To make it simple, is like a map, with all the roads we can take in order to get from point A to point B. This structure will help the bot to decide the best nodes to follow in order to get to the destination with the faster and safest route. A node is a point in this "map" that we are building, here is an example:

![Graph example](https://www.siepman.nl/blogimages/graph.png)

Let's say we want to get from B to H, in this example, there are two ways to get there, following _B -> E -> H_ or _B -> D -> H_. You might have noticed that there are small numbers on the roads that conect the nodes, that is the cost of getting there. In our case, the cost will be evaluated in the danger or "possibility" of getting to that position and the distance, which is calculated using the following function:


```javascript
function distanceFunc (nodeA, nodeB) {
  return nodeA.point.distanceTo(nodeB.point)
}
```

In order to build this Graph, we need to get rid of the blocks that are dangerous, so we don't have a map with good routes and bad routes. To make it as fast as possible, the map is built only with safe blocks.

## The Neighbors

```javascript
function getNeighbors (node) {
    const point = node.point
    const isSafeA = isSafe(bot.blockAt(point.offset(0, 2, 0)))
    const result = []
    ...
```

`point` is where we can walk.

`isSafeA` calls `isSafe` to check that the block at _(x = 0, y = 2, z = 0)_ is safe. Minecraft's player model is 2 blocks tall; if there is a road that is 2 block tall, its impossible for a player to get there, since the maximum jump height is 1 block tall.

`result` is the actual Graph that we will be building along the function.

We will be using three more variables to check if its possible to walk/jump/drop that block.

```javascript
const isSafeA = isSafe(bot.blockAt(point.offset(0, 2, 0)))
const blockB = properties(pointB)
const blockC = properties(pointC)
const blockD = properties(pointD)
```

### BlockB

```javascript
const pointB = pointAt(1, 1)
      const blockB = properties(pointB)
      if (!blockB.safe) {
        // we can do nothing in this direction
        return
      }
```
`blockB` checks if the next block is safe. Remember the `isSafe` function? well, that is the one that changes the attribute safe of each block. 
If the block is not safe, then, it will not be added to the result.

### BlockC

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

The first if is the same as the BlockB, that checks if the block is safe or not, in the second one consists in blocks that are higher to the limit of dropping distance, the bot can only handle a 3 block tall drop without taking damage, anything taller will hurt him, so thats the physical attibute.

After that, `isSafeA` will check if the bot can jump the next block. 

`blockH` is a block that is available but may not allow the bot to stand on it. In other words, if the bot has a 1 block tall with a 1 empty block of air, and on top of it another block, it will trigger the "I can jump the 1 tall block" but will see that there is another block preventing the bot to stand on top of it, since it is 2 blocks tall instead of 1 block. 

If none of those conditions are met, and the blockB was safe and didnt landed on any if, then, the blockB is added to the result.

### BlockD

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

This block of code checks if the bot can drop the "void", and for void I'm talking about a block you are standing that has no block next to it, and has to drop or fall.

First it checks if the next block is flat:

```Javascript
...
if (blockD.physical) {
        // can walk onto d. this is the case of flat ground.
        result.push(pointC)
      ...
```

If thats the case, the block is added to the result.

The next chunk of code, its the three possible ways you can drop, 2 block drop, 3, and 4 block drop:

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

It checks every possible way to drop, and if they are safe, they are added to the result graph.

If you want to change the limit of the bot to drop, or increase it, simply add more lines or reduce them. For example, lets not make it drop 4 blocks, we simply remove this:

```Javascript
...
else if (blockF.safe) {
            // can drop through f
            const blockG = properties(pointAt(1, -4))
...
```
***

There are tons of functions that check if the bot can or cannot do some actions, to make it simple, if the bot can do an action, that node is added to the result, if not, then nothing happens. 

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
## The Heuristic

We finally finished building the graph, whats next? well, I'm glad you asked, its time to define the heuristic. In our case, it will give numbers/values to the roads of the map we have bubilt. The formula is simple: the distance of node to end + 5 times the value of the `isWater` attribute. If the block is water, the value would always be zero, since we kind of want the bot to consider swiming as a last resource. We are taking the biggest value.

This will give us all the values of nodes in relation to the distance:

```Javascript
function createHeuristicFn (end) {
  return function (node) {
    return node.point.distanceTo(end) + 5 * node.water
  }
}
```

***

Now we can build the A* object, since we have the heuristic, the neighbors, the actual state, the end state (the place the bot needs to go), the distance from actual state to end state and a timeout, so the bot wont travel infinite distances without getting to the destination.
 
```Javascript
const timeout = params.timeout == null ? DEFAULT_TIMEOUT : params.timeout
    const endRadius = params.endRadius == null ? DEFAULT_END_RADIUS : params.endRadius
    const tooFarThreshold = params.tooFarThreshold == null ? TOO_FAR_THRESHOLD : params.tooFarThreshold
    let actualIsEnd = params.isEnd || createIsEndWithRadius(end, endRadius)
    const heuristic = createHeuristicFn(end)
```

After that, the best path is selected and as a result, we will have a set of coordenates that the bot will blindly follow to the destination.