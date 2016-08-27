# Make Tree 
* Builds a new tree using current settings.
* Warning! Depending on your settings this may take awhile.

# Update Tree
* Updates selected object with current settings if it is a tree
* Checks for the custom props 'is_tree' and 'has_armature' on the selected object

### Known Limitations 
Currently the object to be *updated* is simply deleted and replaced with a new one. In future releases, actually *updating* the object may be possible (only changing what **must** be changed). This means that, currently, any modifiers, constraints, etc. will be removed as well.

# Seed
* Random seed to use when generating or updating tree

# Branch Iterations
* todo
* Warning! This value greatly increases how long Modular Tree takes to generate tree

# Radius
* Initial radius of the trunk and branches

# Create UV Seams
* Create default uv seams when generating or updating tree

# Last Unwrapped Iteration
* todo