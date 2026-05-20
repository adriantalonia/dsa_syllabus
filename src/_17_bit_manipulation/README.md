# 17. Bit Manipulation

### Theory
- Bitwise operators: AND (`&`), OR (`|`), XOR (`^`), NOT (`~`), left shift (`<<`), right/unsigned right shift (`>>`, `>>>`)
- Two's complement representation; sign bit; Java's `int` is 32-bit signed
- XOR properties: `x ^ x = 0`, `x ^ 0 = x`, commutativity, associativity
- Bit tricks: check kth bit `(n >> k) & 1`; set kth bit `n | (1 << k)`; clear kth bit `n & ~(1 << k)`; lowest set bit `n & (-n)`
- Bitmask DP: represent subsets as integers (n ≤ 20–22 practical limit)
- Brian Kernighan's trick: `n & (n-1)` clears the lowest set bit — use to count set bits in O(#bits)

### Key Points
- XOR finds the unique element in "every element appears twice except one"
- `n & (n-1) == 0` checks if n is a power of 2 (or zero)
- Java: `Integer.bitCount(n)`, `Integer.numberOfLeadingZeros(n)`, `Integer.highestOneBit(n)`
- Negative right shift: `>>` preserves sign bit (arithmetic); `>>>` fills with 0 (logical)
- Sum of two integers without `+`: use XOR for bits and AND+shift for carry

### Examples

```java
// Single Number — XOR all elements
int singleNumber(int[] nums) {
    int result = 0;
    for (int n : nums) result ^= n;
    return result;
}

// Count set bits — Brian Kernighan
int countBits(int n) {
    int count = 0;
    while (n != 0) { n &= (n - 1); count++; }
    return count;
}

// Bitmask DP — assign tasks to workers (n <= 20)
int minCost(int[][] cost) {
    int n = cost.length;
    int[] dp = new int[1 << n];
    Arrays.fill(dp, Integer.MAX_VALUE);
    dp[0] = 0;
    for (int mask = 0; mask < (1 << n); mask++) {
        if (dp[mask] == Integer.MAX_VALUE) continue;
        int worker = Integer.bitCount(mask); // which worker's turn
        for (int task = 0; task < n; task++) {
            if ((mask & (1 << task)) == 0) { // task not yet assigned
                dp[mask | (1 << task)] = Math.min(dp[mask | (1 << task)],
                    dp[mask] + cost[worker][task]);
            }
        }
    }
    return dp[(1 << n) - 1];
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 136 | Single Number | XOR |
| LC 191 | Number of 1 Bits | Kernighan's trick |
| LC 338 | Counting Bits | DP + bit trick |
| LC 371 | Sum of Two Integers | Bit simulation |
| LC 268 | Missing Number | XOR / math |
| LC 287 | Find the Duplicate Number | Bit / Floyd's |
| LC 318 | Maximum Product of Word Lengths | Bitmask |
