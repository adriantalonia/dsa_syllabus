# 12. Dynamic Programming

### Theory
- Optimal substructure: optimal solution contains optimal solutions to subproblems
- Overlapping subproblems: same subproblems recur — memoize or tabulate
- Two approaches: top-down (memoization) and bottom-up (tabulation)
- Identifying DP: "count ways," "min/max cost," "is it possible," over a sequence/grid/string/subset
- Dimensions of DP state: 1D, 2D, bitmask, interval, tree DP
- Space optimization: rolling array when only previous row(s) needed

### Key Points
- Always define the state clearly *first* — what does `dp[i]` or `dp[i][j]` represent?
- State transition (recurrence) follows directly from the definition
- Bitmask DP: use when n ≤ 20 and you need to track subsets of elements
- Interval DP (e.g., Matrix Chain Multiplication, Burst Balloons): O(n³), iterate by length
- DP on trees: post-order traversal, propagate values from children to parent

### Explanation

**DP Problem Categories:**

| Category | Classic Problem | State | Transition |
|---|---|---|---|
| 1D sequence | House Robber | dp[i] = max loot ending at i | dp[i] = max(dp[i-1], dp[i-2]+val[i]) |
| 2D grid | Unique Paths | dp[i][j] = paths to (i,j) | dp[i][j] = dp[i-1][j] + dp[i][j-1] |
| Subsequence | LCS | dp[i][j] = LCS of s[0..i], t[0..j] | match/no match |
| Knapsack | 0/1 Knapsack | dp[i][w] = max value | take/leave item i |
| Interval | Burst Balloons | dp[l][r] = max coins | try each last balloon |
| Bitmask | TSP | dp[mask][v] = min dist | add next city |
| Tree | Binary Tree Max Path | value from each subtree | combine children |

### Examples

```java
// Longest Common Subsequence — canonical 2D DP
int lcs(String s, String t) {
    int m = s.length(), n = t.length();
    int[][] dp = new int[m+1][n+1];
    for (int i = 1; i <= m; i++)
        for (int j = 1; j <= n; j++)
            if (s.charAt(i-1) == t.charAt(j-1))
                dp[i][j] = dp[i-1][j-1] + 1;
            else
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
    return dp[m][n];
}

// 0/1 Knapsack — tabulation
int knapsack(int[] weights, int[] values, int W) {
    int n = weights.length;
    int[] dp = new int[W+1]; // space-optimized
    for (int i = 0; i < n; i++)
        for (int w = W; w >= weights[i]; w--) // reverse to avoid reuse
            dp[w] = Math.max(dp[w], dp[w - weights[i]] + values[i]);
    return dp[W];
}

// Coin Change — unbounded knapsack
int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount+1];
    Arrays.fill(dp, amount+1); // sentinel "infinity"
    dp[0] = 0;
    for (int i = 1; i <= amount; i++)
        for (int coin : coins)
            if (coin <= i) dp[i] = Math.min(dp[i], dp[i-coin]+1);
    return dp[amount] > amount ? -1 : dp[amount];
}
```

### Coding Problems
| # | Problem | Category | Difficulty |
|---|---------|---------|-----------|
| LC 70 | Climbing Stairs | 1D | Easy |
| LC 198 | House Robber | 1D | Medium |
| LC 300 | Longest Increasing Subsequence | 1D | Medium |
| LC 1143 | Longest Common Subsequence | 2D | Medium |
| LC 322 | Coin Change | Unbounded Knapsack | Medium |
| LC 416 | Partition Equal Subset Sum | 0/1 Knapsack | Medium |
| LC 72 | Edit Distance | 2D | Hard |
| LC 312 | Burst Balloons | Interval DP | Hard |
| LC 44 | Wildcard Matching | 2D | Hard |
| LC 10 | Regular Expression Matching | 2D | Hard |
| LC 115 | Distinct Subsequences | 2D | Hard |
| LC 97 | Interleaving String | 2D | Hard |

### References
- *Dynamic Programming for Coding Interviews* — Meenakshi, Kamal Rawat
- MIT 6.006 Lectures 19–22
- LeetCode DP study plan
