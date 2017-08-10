This node applies gravity and force fields to the tree.

![forces node](https://user-images.githubusercontent.com/15239308/29180787-2a01dc74-7df9-11e7-964f-16197491954e.PNG)

## Inputs

* **use force fields -** when toogled, point force and wind fields will apply on the tree.
* **Tree -** This input must be connected to a [Branches Node](https://github.com/MaximeHerpin/modular_tree/wiki/Branches-Node)
* **gravity strength -** the strength of gravity.
* **point force strength -** the strength of point force fields.
* **wind strength -** the strength of wind force fields.
* **strength limit -** a limit to the force that can be applied to the tree. Useful for the point force fields since their intensity approaches infinity when the distance approaches 0.

## Outputs

* **Tree output -** That means the next node must be a [Tree Output Node](https://github.com/MaximeHerpin/modular_tree/wiki/Tree-Output-Node)

![force](https://user-images.githubusercontent.com/15239308/29181851-f9b84680-7dfc-11e7-85ce-c70de536535d.gif)