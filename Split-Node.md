A split is when a branch separates itself into two branches.

![branch_split_comparaison](https://user-images.githubusercontent.com/15239308/38163284-f6ae3bb4-34f1-11e8-869a-41ed677e98d6.jpg)

The split node takes a tree, and replaces each segment of branch by a split with a certain probability. The splits are extremities that can then be grown using the grow node.

![split node](https://user-images.githubusercontent.com/15239308/38163324-705647ae-34f2-11e8-9e42-86b65a27ec6d.png)

# Parameters
* **proba**: Probability of replacing a branch by a split.
* **split_angle**: Angle between the branch branch direction and the secondary split direction.
* **spin**: Rotation between each split.
* **head_size**: Size of the secondary branch compared to the main one.
* **offset**: Number of branches that wont be split before the first split occurs.