## Ambiguities addressed
- Difference between depth and level


***

# Tree Data Structure Terminology

### Node
An individual element in a tree that stores data and links to child nodes.

### Root Node
The topmost node of the tree that has no parent. There is exactly one root node in a tree.

### Edge
A connection (link) between two nodes representing the parent-child relationship.

### Parent Node
A node that has one or more child nodes connected to it.

### Child Node
A node that is a direct descendant of a parent node.

### Siblings
Nodes that share the same parent.

### Leaf Node (External Node)
A node with no children; it is the end point of a branch.

### Internal Node
A node that has at least one child (non-leaf nodes).

### Ancestor
Any node on the path from the root to a given node, excluding the node itself.

### Descendant
A node reachable by moving down from another node in the tree.

### Subtree
A smaller tree consisting of a node and all its descendants.

### Depth (Level)
- Depth of a node is the number of edges from the root node to the node.
- Level is often used interchangeably with depth.
- Sometimes level counts start at 1 for the root, while depth starts at 0.

### Height of a Node
The number of edges on the longest path from that node down to a leaf node.

### Height of Tree
The height of the root node, representing the longest path from root to any leaf.

***

# Difference Between Height and Depth (Level)

| Term      | Definition                                                  | Measurement Direction       | Example (from root to leaf) |
|-----------|-------------------------------------------------------------|-----------------------------|-----------------------------|
| Depth     | Number of edges from the root to a given node               | Top-down                    | Root depth = 0; child depth = #edges from root |
| Level     | Same as depth, often starts counting from 1 instead of 0    | Top-down                    | Root level = 1 (sometimes)   |
| Height    | Number of edges on the longest path from a node to a leaf   | Bottom-up                   | Leaf height = 0; root height = longest downward path |

***

