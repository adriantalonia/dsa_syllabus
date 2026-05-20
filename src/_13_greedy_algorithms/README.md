# 13. Greedy Algorithms

### Theory
- Make locally optimal choice at each step hoping to reach global optimum
- Requires proof of correctness: exchange argument or greedy stays ahead
- Matroids: abstract structure guaranteeing greedy optimality
- Classic greedy: Activity Selection, Fractional Knapsack, Huffman Coding, Prim's, Kruskal's, Dijkstra's

### Key Points
- Greedy is *not always correct* — the hard part is proving it works; in interviews, justify your greedy choice
- When greedy fails: Coin Change (non-standard denominations), 0/1 Knapsack
- Greedy often pairs with sorting: sort by a criterion, then greedily pick
- Exchange argument proof: assume a non-greedy solution exists → show you can swap to greedy choice without making it worse

### Examples

```java
// Interval scheduling — maximize non-overlapping intervals
int eraseOverlapIntervals(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(a -> a[1])); // sort by end time
    int count = 0, end = Integer.MIN_VALUE;
    for (int[] iv : intervals) {
        if (iv[0] >= end) { end = iv[1]; } // keep this interval
        else count++; // remove (overlap)
    }
    return count;
}

// Jump Game II — minimum jumps
int jump(int[] nums) {
    int jumps = 0, curEnd = 0, farthest = 0;
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        if (i == curEnd) { jumps++; curEnd = farthest; }
    }
    return jumps;
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 55 | Jump Game | Greedy |
| LC 45 | Jump Game II | Greedy |
| LC 435 | Non-overlapping Intervals | Sort by end + greedy |
| LC 452 | Minimum Arrows to Burst Balloons | Sort + greedy |
| LC 134 | Gas Station | Greedy + observation |
| LC 406 | Queue Reconstruction by Height | Sort + greedy insert |
| LC 630 | Course Schedule III | Greedy + max-heap |
