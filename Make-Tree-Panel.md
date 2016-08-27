# **Make Tree**
* Builds a new tree using current settings
* Warning! Depending on your settings this may take awhile

# **Update Tree**
* Updates selected object with current settings if it is a tree
* Checks for the custom props 'is_tree' and 'has_armature' on the selected object

### Details 
Currently the object to be *updated* is simply deleted and replaced with a new one. In future releases, actually *updating* the object may be possible (only changing what **must** be changed). This means that, currently, any modifiers, constraints, etc. will be removed as well.

# **Seed**
* Random seed to use when generating or updating tree

### Details
When you are finished with the other settings, it is often useful to try a few different seeds to see if there is a result you would like better. This can also be done with the batch tool to try out many seeds at once!

# **Branch Iterations**
* Number of iterations to go through before tree is considered *finished*

### Details
This value greatly affects how long Modular Tree takes to generate a tree. The iterations are done in order from the trunk and out to the tips of the branches. The trunk has it's *own* iteration setting that is independent (to a degree) of this setting.

![demo of trees with different iterations](https://cloud.githubusercontent.com/assets/20780097/18028328/e7f4da1e-6c49-11e6-8745-7a8fbc0eaaed.png)

From left to right: 2, 5, 10, 15, 20, 25, 30

# **Radius**
* Initial radius of the trunk and branches

### Details
Another setting that goes right along with the radius is the radius decrease found in the branches panel. Here is an example of changing radius values.

![demo of trees with different radii](https://cloud.githubusercontent.com/assets/20780097/18028359/b28114c8-6c4a-11e6-97e8-650306fcd087.png)

From left to right: 0.1, 0.25, 0.5, 0.75, 1, 1.25, 1.5

# **Create UV Seams**
* Create default uv seams when generating or updating tree

# **Unwrap**
* Unwrap using created seams when generating or updating tree

### Details
Unwrapping greatly affects how long Modular Tree takes to generate a tree. It is best to leave this disabled (or leave *Create UV Seams* disabled until you are happy with the overall shape of the tree.

# **Last Unwrapped Iteration**
* The last branch iteration to unwrap

### Details
Because the unwrapping process takes so long with so many polygons, this helps to speed things up by keeping the unwrapped portion to just the trunk and bases of large branches. Every branch iteration beyond this count will not be unwrapped and can then use generated or object coordinates in the final material. If you are planning on exporting a tree to a game engine, generated coordinates will often not be available so you will need to unwrap *every* branch iteration (at least for the final tree).