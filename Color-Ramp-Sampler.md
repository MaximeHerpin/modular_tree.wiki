The color ramp sampler is a tool that helps fill a color ramp node with colors from an image. This is useful when coloring a black and white texture, usually when creating procedural materials.

Lets consider this very simple material:

![sampler1](https://user-images.githubusercontent.com/15239308/38432396-9d844e5e-39c7-11e8-9de5-321709929965.PNG)

We want to colorize the noise texture to give some life to our material. First lets plug a color ramp node between the noise and the emission node, and select it.
Then open an image with the Image editor, and go to the tree category in the tool panel where you can find the color ramp sampler operator.

![sampler2](https://user-images.githubusercontent.com/15239308/38432393-9c0302e6-39c7-11e8-8f78-16fa8f19e2a9.PNG)

Click on the operator button, then move the cursor to where you want to start sampling colors. Then, hold the left mouse button, and start moving the mouse over the image. A path is traced, and at some point it may stop, this is because the max number of points has been added. Release the left mouse button, and the selected color ranp node should now have the colors you moved over.

![sampler3](https://user-images.githubusercontent.com/15239308/38432394-9c5fa942-39c7-11e8-99e5-aff043800d3a.PNG)

And here is the result on the material:

![sampler4](https://user-images.githubusercontent.com/15239308/38432395-9d229aba-39c7-11e8-8788-00900be6436f.PNG)