# 2. Arrays & Strings

### Theory
- Contiguous memory layout; random access O(1)
- Dynamic arrays (resizable): amortized O(1) append
- In-place mutation vs. extra space trade-offs
- Two-pointer technique; prefix sums; difference arrays
- String immutability (critical in Java — `String` vs `StringBuilder`)
- Character encoding: ASCII, Unicode, UTF-8 implications for string problems

### Key Points
- Most array problems reduce to: sorting + binary search, two pointers, or prefix sums
- In Java, `Arrays.sort()` uses dual-pivot quicksort for primitives (O(n log n) avg) and TimSort for objects
- `String.charAt(i)` is O(1); `String.substring()` creates a new object — watch for O(n²) loops
- When an interviewer says "no extra space," they typically allow O(1) auxiliary (not counting input/output)
- Index out-of-bounds and empty array are the most common edge cases — always check them first

### Explanation

**Prefix Sum Array:**
Precompute `prefix[i] = prefix[i-1] + arr[i]`. Range sum query `[l, r]` becomes O(1): `prefix[r] - prefix[l-1]`.

**Two Pointer Pattern:**
Used when the array is sorted or you can converge from both ends. Avoids nested loops — reduces O(n²) to O(n).

**Sliding Window (see §18 for depth):**
Used for subarray/substring problems with a contiguous constraint.

**Key invariants to maintain:**
- What does the left pointer represent?
- What does the right pointer represent?
- When do you advance each?

### Examples

```java
// Prefix sum — range sum query
int[] buildPrefix(int[] arr) {
    int[] prefix = new int[arr.length + 1];
    for (int i = 0; i < arr.length; i++)
        prefix[i + 1] = prefix[i] + arr[i];
    return prefix;
}
int rangeSum(int[] prefix, int l, int r) {
    return prefix[r + 1] - prefix[l]; // O(1)
}

// Two-pointer: two sum in sorted array
int[] twoSum(int[] nums, int target) {
    int l = 0, r = nums.length - 1;
    while (l < r) {
        int sum = nums[l] + nums[r];
        if (sum == target) return new int[]{l, r};
        else if (sum < target) l++;
        else r--;
    }
    return new int[]{};
}
```

### Coding Problems
| # | Problem | Pattern | Difficulty |
|---|---------|---------|-----------|
| LC 1 | Two Sum | HashMap | Easy |
| LC 11 | Container With Most Water | Two Pointers | Medium |
| LC 15 | 3Sum | Sort + Two Pointers | Medium |
| LC 42 | Trapping Rain Water | Two Pointers / Monotonic Stack | Hard |
| LC 53 | Maximum Subarray | Kadane's Algorithm | Medium |
| LC 238 | Product of Array Except Self | Prefix/Suffix | Medium |
| LC 560 | Subarray Sum Equals K | Prefix Sum + HashMap | Medium |
| LC 76 | Minimum Window Substring | Sliding Window | Hard |

### References
- CLRS Chapter 2
- *Elements of Programming Interviews in Java* — Arrays chapter
