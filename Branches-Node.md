The branches Node creates the branches of the tree.

![branches node](https://user-images.githubusercontent.com/15239308/29168425-19a0dbd4-7dcf-11e7-9bc2-af8c286ad9f6.PNG)

## Inputs

* **iterations -** the number of iterations for which branches will be generated.
* **Branches -** is supposed to be connected to the **Branches** output of the [Trunk Node](https://github.com/MaximeHerpin/modular_tree/wiki/Trunk-Node)
* **length -** the length of the branches for each iteration.
* **variation -** the random variation of the direction of the branches at each iteration.
* **split proba -** the probability for the branches to split after each iteration.
* **split angle -** the angle at which the two resulting branches of a split will be. This is a factor from 0 to 1. 0 means low angle.
* **break chance -** the chance for a branch to end at each iteration.
* **radius decrease -** the factor by which the radius of a branch is multiplied at each iteration. When 1, the branch has a constant radius, and the lesser this value is, the faster the radius decreases.
* **min radius -** the minimum radius for a branch to keep growing. this prevents overly thin branches.
* **branches rotation angle -** the relative angle between two successive splits. A value of 90 is recommended for a better occupation of the space.
* **branches random rotation angle -** The randomness of the previous factor.

## Output

* **Tree output -** That means the next node must be a [Tree Output Node](https://github.com/MaximeHerpin/modular_tree/wiki/Tree-Output-Node)