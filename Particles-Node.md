The particles Node is used to distribute leaves or twigs on the tree.

![particles node](https://user-images.githubusercontent.com/15239308/29215046-c767a6aa-7ea9-11e7-8868-dae3802a1af1.PNG)

## Inputs

* **create particle emitter -** when checked, the leaves/twigs particle system is generated from a emitter object that ensure more accurate and believable orientation for the leaves/twigs.
* **object search box -** the object that will be scattered in the tree.
* **number -** the number of particles rendered
* **viewport number -** the number of particles in the viewport.
* **leaf size -** the size of the particles.
* **Tree -** this input must be connected to a [Branches Node](https://github.com/MaximeHerpin/modular_tree/wiki/Branches-Node)

## Outputs

* **Tree output -** That means the next node must be a [Tree Output Node](https://github.com/MaximeHerpin/modular_tree/wiki/Tree-Output-Node)

![particles](https://user-images.githubusercontent.com/15239308/29215839-e182d9f8-7eac-11e7-9150-32e7046626b0.gif)

