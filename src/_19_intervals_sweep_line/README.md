# 19. Intervals & Sweep Line

### Theory
- Interval: `[start, end]` — may overlap, be nested, or be disjoint
- Merge overlapping intervals: sort by start, merge greedily
- Sweep line: simulate a horizontal line moving top-to-bottom (or left-to-right); process events at endpoints
- Difference array: for range update + point query in O(1)
- Meeting rooms problem family: count concurrent intervals

### Key Points
- Sort intervals by start time unless noted otherwise
- When merging: `newEnd = max(curEnd, next.end)` — don't forget to update the end
- Sweep line for "maximum overlap at any point": events `(time, +1/-1)`, sort, scan
- Interval trees: O(log n) search for overlapping intervals — theoretical, rarely coded in interviews

### Examples

```java
// Merge intervals
int[][] merge(int[][] intervals) {
    Arrays.sort(intervals, Comparator.comparingInt(a -> a[0]));
    List<int[]> res = new ArrayList<>();
    int[] cur = intervals[0];
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] <= cur[1]) cur[1] = Math.max(cur[1], intervals[i][1]);
        else { res.add(cur); cur = intervals[i]; }
    }
    res.add(cur);
    return res.toArray(new int[0][]);
}

// Meeting rooms II — minimum rooms needed
int minMeetingRooms(int[][] intervals) {
    int n = intervals.length;
    int[] starts = new int[n], ends = new int[n];
    for (int i = 0; i < n; i++) { starts[i] = intervals[i][0]; ends[i] = intervals[i][1]; }
    Arrays.sort(starts); Arrays.sort(ends);
    int rooms = 0, ep = 0;
    for (int i = 0; i < n; i++) {
        if (starts[i] < ends[ep]) rooms++;
        else ep++;
    }
    return rooms;
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 56 | Merge Intervals | Sort + merge |
| LC 57 | Insert Interval | Binary search + merge |
| LC 252 | Meeting Rooms | Sort + check |
| LC 253 | Meeting Rooms II | Sweep / min-heap |
| LC 435 | Non-overlapping Intervals | Greedy |
| LC 1851 | Minimum Interval to Include Each Query | Sort + heap |
