The Pruning Node is used to prevent the tree from being too dense in certain areas. When the density is too high, the split probability will decrease and the break chance will increase.

![pruning node](https://user-images.githubusercontent.com/15239308/29218870-90bce2d4-7eb6-11e7-9b07-561d3dfa8d05.PNG)

## Inputs

* **voxel size -** the size of the 3d grid cells in which the tree averages the density.
**Tree -** this input must be connected to a [Branches Node](https://github.com/MaximeHerpin/modular_tree/wiki/Branches-Node)
* **intensity -** the intensity of the effect.

## Outputs

* **Tree output -** That means the next node must be a [Tree Output Node](https://github.com/MaximeHerpin/modular_tree/wiki/Tree-Output-Node)


![pruning](https://user-images.githubusercontent.com/15239308/29220660-108c7768-7ebc-11e7-89dd-f6eab7d0e311.gif)


