# 22. Interview Strategy & Patterns Reference

### The 7-Step Interview Process
1. **Clarify** — constraints (n size?), edge cases (empty input? negative values?), expected output format
2. **Examples** — walk through 1-2 examples manually; include edge cases
3. **Approach** — state brute force first, then optimize; explain the pattern you recognize
4. **Complexity** — state O(time) and O(space) *before* coding
5. **Code** — write clean, modular code; name variables clearly
6. **Test** — trace through your example; check edge cases in the code
7. **Optimize** — mention further optimizations even if you don't implement them

### Pattern Recognition Cheat Sheet
| Signal in problem | Pattern to try |
|---|---|
| Subarray/substring with condition | Sliding Window or Prefix Sum |
| Sorted array, find pair/triplet | Two Pointers |
| Min/max of elements at each step | Monotonic Stack |
| "Next greater / smaller" | Monotonic Stack |
| Shortest path, unweighted | BFS |
| Shortest path, weighted | Dijkstra |
| All paths / combinations | DFS / Backtracking |
| Count ways / min cost on sequence | Dynamic Programming |
| Sorted with insert/delete/search | BST / TreeMap |
| Top K / K smallest | Heap |
| Connected components | Union-Find / BFS |
| Dependency order | Topological Sort |
| Prefix queries on strings | Trie |
| Range queries + updates | BIT / Segment Tree |

### Complexity Red Flags
- O(n²) with n > 10⁴ → optimize to O(n log n) or O(n)
- O(2ⁿ) with n > 20 → consider DP or pruning
- Recursive without memo with repeated sub-calls → memoize

### Common Mistakes to Avoid
- Off-by-one in binary search (`lo < hi` vs `lo <= hi`)
- Not handling empty array / null input
- Integer overflow: use `long` when summing large values
- Modifying input array without noting it / asking permission
- Not resetting state in backtracking (`undo` step missing)
- Comparing `Integer` objects with `==` instead of `.equals()`
