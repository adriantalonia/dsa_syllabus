# 10. Recursion & Backtracking

### Theory
- Recursion: function calls itself on a sub-problem; base case + recursive case
- Call stack depth and stack overflow risks
- Memoization: top-down DP via recursion + cache
- Backtracking: exhaustive search with pruning; explore → recurse → undo
- State space tree: visualize backtracking as a tree of choices
- Constraint propagation: prune branches that violate constraints early

### Key Points
- Every recursive solution has an iterative equivalent — know how to convert (explicit stack)
- Backtracking template: `choose → explore → unchoose`
- Time complexity of backtracking: usually O(b^d) where b = branching factor, d = depth
- Pruning can reduce exponential search space dramatically — always think "when can I stop early?"
- In Java, deep recursion → `StackOverflowError`; convert to iterative if n > ~10,000

### Explanation

**Backtracking Template:**
```
backtrack(state, choices):
    if is_solution(state):
        add_to_results(state)
        return
    for each choice in choices:
        if is_valid(choice, state):
            apply(choice, state)
            backtrack(state, remaining_choices)
            undo(choice, state)   ← CRITICAL: restore state
```

**Subsets / Permutations / Combinations — the three canonical backtracking problems:**
- Subsets: at each position, include or exclude
- Permutations: swap positions, unswap after recursion
- Combinations: start from index i, never go back

### Examples

```java
// Subsets — include/exclude each element
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> res = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), res);
    return res;
}
void backtrack(int[] nums, int start, List<Integer> cur, List<List<Integer>> res) {
    res.add(new ArrayList<>(cur));
    for (int i = start; i < nums.length; i++) {
        cur.add(nums[i]);
        backtrack(nums, i + 1, cur, res);
        cur.remove(cur.size() - 1); // undo
    }
}

// N-Queens — constraint pruning
boolean[] cols, diag1, diag2;
void solveNQueens(int row, int n, List<Integer> placement, List<List<String>> res) {
    if (row == n) { res.add(buildBoard(placement, n)); return; }
    for (int col = 0; col < n; col++) {
        if (!cols[col] && !diag1[row-col+n] && !diag2[row+col]) {
            cols[col] = diag1[row-col+n] = diag2[row+col] = true;
            placement.add(col);
            solveNQueens(row+1, n, placement, res);
            placement.remove(placement.size()-1);
            cols[col] = diag1[row-col+n] = diag2[row+col] = false;
        }
    }
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 78 | Subsets | Backtracking |
| LC 46 | Permutations | Backtracking + swap |
| LC 77 | Combinations | Backtracking |
| LC 39 | Combination Sum | Backtracking + reuse |
| LC 51 | N-Queens | Backtracking + constraint |
| LC 37 | Sudoku Solver | Backtracking + propagation |
| LC 131 | Palindrome Partitioning | Backtracking + precompute |
| LC 301 | Remove Invalid Parentheses | BFS / Backtracking |
