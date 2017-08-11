The Obstacle Node makes the tree avoid an obstacle, or cut the branches colliding with it.

![obstacle node](https://user-images.githubusercontent.com/15239308/29212891-1d57ec90-7ea1-11e7-8f31-a37633d2c240.PNG)


## Inputs

* **object search box -** the object the tree will avoid.
* **mode -** when set on **avoid** the tree will avoid the obstacle, when set to **cut** the branches will be cut by the obstacle.
* **flip normals -** when the mode is set on avoid, the normals of the object are use to determine where to go, and sometimes they have to be flipped. If the avoidance doesn't seem to work properly, check this option.
* **Tree -** this input must be connected to a [Branches Node](https://github.com/MaximeHerpin/modular_tree/wiki/Branches-Node)
* **avoidance strength -** the strength of the avoidance effect.

## Output

* **Tree output -** That means the next node must be a [Tree Output Node](https://github.com/MaximeHerpin/modular_tree/wiki/Tree-Output-Node)

![obstacle](https://user-images.githubusercontent.com/15239308/29213514-dc536712-7ea3-11e7-86ea-8e63a85c0cc7.gif)