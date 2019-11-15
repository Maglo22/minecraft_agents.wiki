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
This point is ...

