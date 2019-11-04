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