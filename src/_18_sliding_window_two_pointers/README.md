# 18. Sliding Window & Two Pointers

### Theory
- Sliding window: maintain a window `[left, right]` over a sequence; expand right, shrink left
- Fixed window: size k; variable window: expand until constraint violated, then shrink
- Two pointers: one array (opposite ends or same direction) or two arrays
- Key insight: avoids recomputation by maintaining window invariant incrementally — O(n) vs O(n²)

### Key Points
- Every subarray sum problem with a positive-only constraint can use sliding window
- When the array contains negatives: use prefix sum + sorted structure (not plain sliding window)
- Identify the *invariant*: what condition does the window maintain? What triggers shrinking?
- For strings: use a character frequency array (size 26) as the window state
- Two-pointer on a single sorted array: convergence (left→, ←right); useful for pair/triplet problems

### Examples

```java
// Longest substring without repeating characters
int lengthOfLongestSubstring(String s) {
    int[] count = new int[128];
    int left = 0, max = 0;
    for (int right = 0; right < s.length(); right++) {
        count[s.charAt(right)]++;
        while (count[s.charAt(right)] > 1) count[s.charAt(left++)]--;
        max = Math.max(max, right - left + 1);
    }
    return max;
}

// Minimum window substring — variable window with target frequency
String minWindow(String s, String t) {
    int[] need = new int[128]; int formed = 0, required = 0;
    for (char c : t.toCharArray()) { if (need[c]++ == 0) required++; }
    int[] count = new int[128];
    int l = 0, minLen = Integer.MAX_VALUE, minL = 0;
    for (int r = 0; r < s.length(); r++) {
        char rc = s.charAt(r);
        if (need[rc] > 0 && ++count[rc] == need[rc]) formed++;
        while (formed == required) {
            if (r - l + 1 < minLen) { minLen = r - l + 1; minL = l; }
            char lc = s.charAt(l++);
            if (need[lc] > 0 && count[lc]-- == need[lc]) formed--;
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(minL, minL + minLen);
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 3 | Longest Substring Without Repeating | Variable window |
| LC 76 | Minimum Window Substring | Variable window + freq |
| LC 239 | Sliding Window Maximum | Monotonic deque |
| LC 567 | Permutation in String | Fixed window |
| LC 1004 | Max Consecutive Ones III | Variable window |
| LC 424 | Longest Repeating Character Replacement | Variable window |
