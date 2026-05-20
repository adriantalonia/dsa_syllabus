# 11. Divide & Conquer

### Theory
- Split problem into sub-problems of similar structure, solve recursively, combine
- Recurrence: T(n) = aT(n/b) + f(n) — apply Master Theorem
- Classical algorithms: Merge Sort, Quick Sort, Binary Search, Strassen's matrix multiplication, Karatsuba multiplication
- Closest pair of points: O(n log n) — combines divide, conquer, and careful cross-strip merge

### Key Points
- Divide & Conquer often requires careful "combine" step — merge sort's merge is the key operation
- Recognized by: "split in half," "left half + right half + cross-boundary"
- Differs from DP: sub-problems are *independent* (no overlapping); if overlapping → DP
- Useful when the combining step can exploit structure (e.g., sorted halves in merge sort)

### Examples

```java
// Merge Sort — canonical D&C
void mergeSort(int[] arr, int lo, int hi) {
    if (lo >= hi) return;
    int mid = lo + (hi - lo) / 2;
    mergeSort(arr, lo, mid);
    mergeSort(arr, mid+1, hi);
    merge(arr, lo, mid, hi); // O(n) combine step
}

// Count inversions (pairs where i<j but arr[i]>arr[j]) — D&C in merge
long mergeCount(int[] arr, int lo, int hi) {
    if (lo >= hi) return 0;
    int mid = lo + (hi - lo) / 2;
    long count = mergeCount(arr, lo, mid) + mergeCount(arr, mid+1, hi);
    // during merge, if arr[left] > arr[right]: all remaining left elements form inversions
    count += mergeAndCount(arr, lo, mid, hi);
    return count;
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 4 | Median of Two Sorted Arrays | D&C / Binary Search |
| LC 315 | Count of Smaller Numbers After Self | Merge Sort / BIT |
| LC 240 | Search a 2D Matrix II | D&C on quadrants |
| LC 932 | Beautiful Array | D&C construction |
