The Build Tree node is the equivalent of the material output node in cycles. It take the resulting tree of all the nodes before, and creates a representation of it in the 3d view.

# Parameters

* ## visualisation



There are two possible values: **Preview** and **Final**.

### Preview

![preview](https://user-images.githubusercontent.com/15239308/38163738-34e4c446-34f9-11e8-986d-a0d11cf96fa3.PNG)

The **preview** mode builds the tree using curves, like the sapling addon.

**pros**:
* It is **fast**, So it is better to use the preview mode when tweaking the parameters of the tree.
* The resolution can be changed after the tree is generated, inside the curve data panel of the properties window.

**cons**:
* The branches are not really connected, so the tree doesn't look good when it is near the camera.
* The Tree is not unwrapped, and the auto-UV option inside the properties windows isn't so great.
* The tree is not an object, so you can't edit the vertices, add a displace modifier, and there is no vertex data.
* The resolution is the same for all branches, which is a waste of resources since the smaller branches don't need a high resolution.

### Final

![Final](https://user-images.githubusercontent.com/15239308/38163872-5d20a6ee-34fb-11e8-9a96-f76c23e55d27.png)