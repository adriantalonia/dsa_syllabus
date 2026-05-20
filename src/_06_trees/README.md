# 6. Trees

### Theory

#### 6.1 Binary Trees
- Node: value, left child, right child
- Height h: longest root-to-leaf path; balanced tree h = O(log n)
- Full, complete, perfect, balanced binary trees — definitions and properties
- Traversals: pre-order (NLR), in-order (LNR), post-order (LRN), level-order (BFS)
- Recursive vs. iterative traversal (Morris traversal for O(1) space)

#### 6.2 Binary Search Trees (BST)
- BST property: left subtree keys < root < right subtree keys
- Search, insert, delete: O(h) — O(log n) for balanced, O(n) for degenerate
- Predecessor/successor in BST
- Validating a BST: pass min/max bounds recursively — do NOT just check parent

#### 6.3 Self-Balancing BSTs
- AVL trees: height-balanced, rotations (LL, RR, LR, RL)
- Red-Black trees: color property, looser balance, O(log n) ops — used in Java's `TreeMap`
- B-Trees: multi-way, used in databases and filesystems
- In interviews: know they exist and their guarantees; rarely implement from scratch

#### 6.4 Tree DP & Path Problems
- Path sum problems: max path sum, diameter
- LCA (Lowest Common Ancestor): binary lifting, Euler tour + RMQ

### Key Points
- In-order traversal of BST produces sorted output — use this property constantly
- DFS on trees = recursion with base case of null node
- "Serialize and deserialize" problems test your understanding of traversal uniqueness
- Level-order traversal (BFS) uses a queue; always think about which level a node is on
- For diameter/max-path: the optimal path may not pass through the root — you need post-order to propagate results upward

### Explanation

**Recursive tree problem template:**
```
solve(node):
    if node is null: return base_case
    leftResult  = solve(node.left)
    rightResult = solve(node.right)
    update global answer using leftResult, rightResult, node.val
    return value_to_propagate_to_parent
```

**LCA (without parent pointers):**
At each node, check: if both targets exist in different subtrees (or current node is one target), this node is the LCA.

### Examples

```java
// Validate BST — pass bounds, not just parent check
boolean isValidBST(TreeNode node, long min, long max) {
    if (node == null) return true;
    if (node.val <= min || node.val >= max) return false;
    return isValidBST(node.left, min, node.val)
        && isValidBST(node.right, node.val, max);
}

// Diameter of Binary Tree — O(n)
int diameter = 0;
int height(TreeNode node) {
    if (node == null) return 0;
    int l = height(node.left);
    int r = height(node.right);
    diameter = Math.max(diameter, l + r); // update global
    return 1 + Math.max(l, r);
}

// Lowest Common Ancestor
TreeNode lca(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    TreeNode left  = lca(root.left, p, q);
    TreeNode right = lca(root.right, p, q);
    if (left != null && right != null) return root;
    return (left != null) ? left : right;
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 104 | Maximum Depth of Binary Tree | DFS |
| LC 102 | Binary Tree Level Order Traversal | BFS |
| LC 226 | Invert Binary Tree | DFS |
| LC 98 | Validate Binary Search Tree | Bounds propagation |
| LC 236 | Lowest Common Ancestor | Post-order |
| LC 124 | Binary Tree Maximum Path Sum | Post-order DP |
| LC 543 | Diameter of Binary Tree | Post-order DP |
| LC 297 | Serialize and Deserialize Binary Tree | BFS / DFS + string encoding |
| LC 105 | Construct Tree from Preorder & Inorder | Divide & Conquer |

### References
- CLRS Chapters 12–13
- *Elements of Programming Interviews* — Trees chapter
