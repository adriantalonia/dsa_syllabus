# 7. Heaps & Priority Queues

### Theory
- Binary heap: complete binary tree stored in array; parent at `(i-1)/2`, children at `2i+1` and `2i+2`
- Min-heap: parent ≤ children; max-heap: parent ≥ children
- Operations: insert O(log n) via sift-up; extract-min/max O(log n) via sift-down; peek O(1); heapify array O(n)
- `PriorityQueue<T>` in Java: min-heap by default; use `Collections.reverseOrder()` for max-heap
- k-way merge, top-K, median of stream — canonical heap use cases
- Indexed heap (supports decrease-key): used in Dijkstra's

### Key Points
- `heapify` is O(n), not O(n log n) — this matters for building a heap from an array
- Two-heap pattern for median: max-heap for lower half, min-heap for upper half; balance them
- "Top K" problems: if K ≪ n, use a min-heap of size K — O(n log K) instead of O(n log n) sort
- Java's `PriorityQueue` does NOT support O(log n) arbitrary element removal; workaround: lazy deletion

### Examples

```java
// Top K frequent elements — min-heap of size K
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);

    PriorityQueue<int[]> heap = new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));
    for (var entry : freq.entrySet()) {
        heap.offer(new int[]{entry.getKey(), entry.getValue()});
        if (heap.size() > k) heap.poll();
    }
    return heap.stream().mapToInt(a -> a[0]).toArray();
}

// Median from data stream
PriorityQueue<Integer> small = new PriorityQueue<>(Collections.reverseOrder()); // max-heap
PriorityQueue<Integer> large = new PriorityQueue<>(); // min-heap

void addNum(int num) {
    small.offer(num);
    large.offer(small.poll());
    if (small.size() < large.size()) small.offer(large.poll());
}
double findMedian() {
    return small.size() > large.size()
        ? small.peek()
        : (small.peek() + large.peek()) / 2.0;
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 215 | Kth Largest Element | Min-heap of size K / Quickselect |
| LC 347 | Top K Frequent Elements | Min-heap |
| LC 295 | Find Median from Data Stream | Two heaps |
| LC 23 | Merge K Sorted Lists | Min-heap |
| LC 632 | Smallest Range Covering Elements | Heap + sliding window |
| LC 407 | Trapping Rain Water II | Min-heap BFS |
