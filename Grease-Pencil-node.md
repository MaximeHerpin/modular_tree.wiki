Creates a trunk and branches following grease pencil strokes.

![grease_pencil_stroke](https://user-images.githubusercontent.com/15239308/38163041-9e7e8db2-34ed-11e8-9bfa-b6aefbf44275.JPG)

# Parameters
* **smooth_iterations**: How many smooth passes to apply the strokes before using them.
* **radius**: The width of the trunk
* **radius_decrease**: Relative size of each loop with the previous one. Lower value makes the trunk shrink faster.
* **branch_length**: Distance between each edge loop of the trunk.

# Update Strokes Operator
This operator moves and smooth the strokes so that they follow a tree-like structure.
 