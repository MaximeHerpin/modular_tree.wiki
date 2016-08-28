# **Break Chance**
* The chance that a branch will break (stop getting extended in all future iterations)

### Details

![demo trees](https://cloud.githubusercontent.com/assets/20780097/18028915/81d380ec-6c57-11e6-92ab-04b7fb02d9a2.png)

From left to right: 0.02, 0.05, 0.08, 0.12, 0.15, 0.2, 0.25

# **Branch Length**
* The overall length of the branches

### Details

![demo trees](https://cloud.githubusercontent.com/assets/20780097/18028992/75c0a0f8-6c59-11e6-9749-701a05e00a28.png)

From left to right: 0.05, 0.1, 0.15, 0.25, 0.45, 0.65, 1

# **Branch Variations**
* Roughness of branch shape

### Details
![demo trees](https://cloud.githubusercontent.com/assets/20780097/18029012/1ee01650-6c5a-11e6-93f0-fd981769d32b.png)

From left to right: 0, 0.2, 0.4, 0.6, 0.8, 1, 1.2

# **Split Probability**
* The chance that a branch will fork

### Details

Be careful, this is very sensitive, and as you can see from the demo, the polygon count can go up fast. Note that this is only for branches as the number of branches that split off of the trunk remain the same. The *trunk split probability* controls branches splitting from the trunk.

![demo trees](https://cloud.githubusercontent.com/assets/20780097/18029029/d4c47c54-6c5a-11e6-810f-d38fd1d461af.png)

From left to right: 0.1, 0.15, 0.2, 0.25, 0.3, 0.35, 0.4

# **Split Angle**
* The width of the angle in a split

### Details

![demo trees](https://cloud.githubusercontent.com/assets/20780097/18030546/d93bbf5a-6c86-11e6-83c3-41e33f62693d.png)

From left to right: 0, 0.15, 0.3, 0.45, 0.6, 0.75, 1

# **Radius Decrease**
* The percentage of the current radius to carry over to the rest of the branch (the taper)

### Details
Right now the value goes from 0-1, but anything below 0.8 seems pretty much the same. Note that this is only for the *branches* and not the trunk. In the future, it may be possible to control this with a curve (which would allow for much more realism).

![demo trees](https://cloud.githubusercontent.com/assets/20780097/18030486/667d0b8c-6c85-11e6-9d57-3bbe5bbe384c.png)

From left to right: 0.5, 0.6, 0.7, 0.8, 0.9, 0.95, 1

# **Branches Rotation Angle**
* This controls the difference between the angle of each successive (main) branching off of the trunk

### Details
This is best explained through a demo. Each successive branch is offset in a clockwise (if positive) rotation around the trunk equivalent to this angle. The random angle explained below is also added to this one. The values in the demo are intentionally kept low to help you understand what's really happening.

![tree animation](https://cloud.githubusercontent.com/assets/20780097/18030611/18c89a1e-6c8a-11e6-8bbe-e61e2c2299ad.gif)

# **Branches Random Rotation Angle**
* This controls the difference between the angle of each successive (main) branching off of the trunk in a random way

### Details
This is best explained through a demo. Each successive branch is offset in a clockwise (if positive) rotation around the trunk equivalent to this angle. The branches rotation angle explained above is also added to this one. The values in the demo are intentionally kept low to help you understand what's really happening.

![demo animation](https://cloud.githubusercontent.com/assets/20780097/18030631/e1dbb30a-6c8a-11e6-845b-376d1f79880a.gif)

# **Gravity Strength**
* The strength of the gravity effect

### Details
This is used in conjunction with the start and end iteration settings to control the effect of gravity on the tree. Keep in mind that the values for this are sort of backwards: (-) values will push the branches up towards the sky, while (+) values pull the branches to the ground. A value of 0 essentially disables the effect, but setting the start and end iterations (explained below) to 0 is a slightly faster way to disable gravity altogether.

![tree demo](https://cloud.githubusercontent.com/assets/20780097/18030653/f590e572-6c8b-11e6-9ab6-55e764124a78.png)

From left to right: -10, -5, -2, 0, 2, 5, 10

# **Gravity Start Iteration**
* The first branch iteration on which to apply the gravity effect

# **Gravity End Iteration**
* The first branch iteration on which to apply the gravity effect

# **Obstacle**
todo

# **Obstacle Strength**
todo