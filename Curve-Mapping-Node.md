The Curve Mapping Node is used to change the parameters of the tree while it is being generated, for example making gravity stronger at each iteration, making splitting less likely for thin branches.

![curve mapping node](https://user-images.githubusercontent.com/15239308/29171064-7505b588-7ddb-11e7-8081-55fe89026cd8.PNG)


# Inputs

* **y max -** the maximum value for the output.
* **y min -** the minimum value for the output
* **x max -** the maximum value for the input.
* **x min -** the minimum value for the input.

## Input choice

* ### Iteration
![input iteration](https://user-images.githubusercontent.com/15239308/29171298-58e637b4-7ddc-11e7-848c-157e6670ea62.PNG)

The horizontal axis of the curve represents the iteration of the trunk and branches, and the curve maps each iteration with a value between **y min** and **y max**.

* ### Radius
![input radius](https://user-images.githubusercontent.com/15239308/29171477-002dc42e-7ddd-11e7-91b5-d3730a70a7a0.PNG)

The horizontal axis of the curve represents the Radius of the trunk and branches, and the curve maps every radius from **x min** to **x max** with a value between **y min** and **y max**.

* ### Height
![input height](https://user-images.githubusercontent.com/15239308/29171648-82a63e5e-7ddd-11e7-8a79-eb2c7aafa6d4.PNG)


The horizontal axis of the curve represents the height of the trunk and branches, and the curve maps every height from **x min** to **x max** with a value between **y min** and **y max**.

# Output

* **value -**the output value, it can be connected to the input value of any node.

***

# Example of use

## Control the global shape of the Tree

In order to control the shape of the tree (conical, cylindrical), check the **finish trunk** option in the [Trunk Node](https://github.com/MaximeHerpin/modular_tree/wiki/Trunk-Node)

![finish trunk](https://user-images.githubusercontent.com/15239308/29173950-200ccc42-7de5-11e7-9b78-32e390742997.gif)

This will make the tree more cylindrical, which is easier to work with.

The idea is to use the curve mapping set on **height** to drive the branches length.  
Add a curve mapping node, plug it into the length property of the branches node, put it on height mode, adjust the min and max values to match the tree height, and play with the curve.

![tree shape](https://user-images.githubusercontent.com/15239308/29173895-f2ef53e2-7de4-11e7-9495-fee9f3f9b20d.gif)