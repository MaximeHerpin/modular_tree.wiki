Creates a trunk and branches following grease pencil strokes.

![grease_pencil_stroke](https://user-images.githubusercontent.com/15239308/38163041-9e7e8db2-34ed-11e8-9bfa-b6aefbf44275.JPG)

# Parameters
* **smooth_iterations**: How many smooth passes to apply the strokes before using them.
* **radius**: The width of the trunk
* **radius_decrease**: Relative size of each loop with the previous one. Lower value makes the trunk shrink faster.
* **branch_length**: Distance between each edge loop of the trunk.

# Update Strokes Operator
This operator moves and smooth the strokes so that they follow a tree-like structure.

**Before:**

![before](https://user-images.githubusercontent.com/15239308/38163179-dd17a25a-34ef-11e8-89bc-8581ddddfdc3.JPG)

**After:**

![after](https://user-images.githubusercontent.com/15239308/38163180-e014e9d6-34ef-11e8-80c9-f16e82a3bf6b.JPG)
 