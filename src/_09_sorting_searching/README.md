# 9. Sorting & Searching

### Theory
- Comparison-based sorting lower bound: Ω(n log n)
- **Merge Sort:** divide, conquer, merge — O(n log n) stable, O(n) space
- **Quick Sort:** partition around pivot — O(n log n) avg, O(n²) worst; in-place; not stable
- **Heap Sort:** extract-max repeatedly — O(n log n), O(1) space, not stable, poor cache
- **Counting Sort:** O(n + k), non-comparison, requires bounded integer keys
- **Radix Sort:** O(d(n + k)), stable, non-comparison
- **Tim Sort:** Merge + Insertion hybrid — Java/Python default for objects
- **Binary Search:** O(log n) on sorted input; many subtle variants

### Key Points
- Java sorts primitives with dual-pivot quicksort, objects with TimSort — know why (stability for objects)
- Quick Sort's worst case is already-sorted input with naive pivot — randomize or use median-of-three
- Binary search bugs: off-by-one in `mid` calculation — use `lo + (hi - lo) / 2` to avoid integer overflow
- Binary search applies far beyond sorted arrays: "find the answer in a range" pattern — binary search on the answer space
- Stable sort preserves original order of equal elements — important for multi-key sorting

### Explanation

**Binary Search Variants — the real interview content:**
1. Find exact target: standard
2. Find leftmost position (`lower_bound`): keep searching left after finding target
3. Find rightmost position (`upper_bound`): keep searching right after finding target
4. Find minimum satisfying condition (`monotonic predicate`): binary search on answer

**Partition (Quicksort / Quickselect):**
Lomuto partition: simpler, O(n) average; Hoare partition: faster in practice.

### Examples

```java
// Binary search — leftmost occurrence
int lowerBound(int[] arr, int target) {
    int lo = 0, hi = arr.length;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return lo; // lo == hi: first index >= target
}

// Binary search on answer — "minimum capacity to ship packages in D days"
boolean canShip(int[] weights, int D, int capacity) {
    int days = 1, load = 0;
    for (int w : weights) {
        if (load + w > capacity) { days++; load = 0; }
        load += w;
    }
    return days <= D;
}
int shipWithinDays(int[] weights, int D) {
    int lo = Arrays.stream(weights).max().getAsInt();
    int hi = Arrays.stream(weights).sum();
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (canShip(weights, D, mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

// Quickselect — Kth largest in O(n) average
int quickselect(int[] nums, int lo, int hi, int k) {
    int pivot = partition(nums, lo, hi);
    if (pivot == k) return nums[pivot];
    return pivot < k ? quickselect(nums, pivot+1, hi, k)
                     : quickselect(nums, lo, pivot-1, k);
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 704 | Binary Search | Standard |
| LC 35 | Search Insert Position | Lower bound |
| LC 33 | Search in Rotated Sorted Array | Binary search with pivot |
| LC 153 | Find Minimum in Rotated Array | Binary search |
| LC 162 | Find Peak Element | Binary search |
| LC 1011 | Capacity to Ship Packages | Binary search on answer |
| LC 4 | Median of Two Sorted Arrays | Hard — binary search |
| LC 215 | Kth Largest Element | Quickselect |
