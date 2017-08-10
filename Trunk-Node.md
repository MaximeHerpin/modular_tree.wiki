The Trunk node creates the trunk of the tree.

![trunk node](https://user-images.githubusercontent.com/15239308/29167801-331cf474-7dcc-11e7-852a-f937e15d04e2.PNG)

## Inputs

* **preserve trunk -** allows the trunk to continue to grow after the **trunk iteration** while generating branches, and until the **trunk end**.
* **finish trunk -** makes all the branches from the trunk start growing at the same iteration, resulting in a more conical shaped tree.
* **use grease pencil -** allows the trunk to follow the first stroke of the current grease pencil layer.
* **radius -** is the radius of the beginning of the trunk.
* **trunk iterations -** is the number of iterations for which the trunk will grow.
* **trunk end -** is the last iteration for which the **preserve trunk** option will have an effect.
* **Trunk -** is supposed to be connected to the **Trunk** output of the [Roots Node](https://github.com/MaximeHerpin/modular_tree/wiki/Roots-Node).
* **Trunk length -** the length of the trunk at each iteration.
* **randomness -** the variations in the directions of the trunk.
* **radius decrease -** the factor by which the radius of the trunk is multiplied at each iteration. When 1, the trunk has a constant radius, and the lesser this value is, the faster the radius decreases.

## Output

* **Branches output -** That means the next node must be a [ Branches Node](https://github.com/MaximeHerpin/modular_tree/wiki/Branches-Node).