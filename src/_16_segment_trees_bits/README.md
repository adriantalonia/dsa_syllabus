# 16. Segment Trees & Binary Indexed Trees (Fenwick Trees)

### Theory

#### Segment Tree
- Binary tree where each node stores aggregate (sum, min, max) over a range of the array
- Build: O(n); query [l,r]: O(log n); point update: O(log n)
- Lazy propagation: defer range updates — range update + range query in O(log n)
- Used when you need both *range queries* and *point/range updates*

#### Binary Indexed Tree (BIT / Fenwick Tree)
- Implicit tree stored in array using bit manipulation on indices
- Simpler code than segment tree; supports prefix sum queries and point updates in O(log n)
- Key operation: `i & (-i)` isolates the lowest set bit — drives the traversal

#### Key Points
- BIT handles: prefix sum / range sum + point update
- Segment Tree handles: any associative function, range update with lazy propagation
- For interviews: BIT for sum queries; Segment Tree for more complex range operations
- Neither is commonly asked at entry-level, but expected knowledge for senior/staff roles and competitive-level interviews (Google L5+, Meta E5+)

### Examples

```java
// Binary Indexed Tree — 1-indexed
class BIT {
    int[] tree;
    int n;
    BIT(int n) { this.n = n; tree = new int[n+1]; }

    void update(int i, int delta) {
        for (; i <= n; i += i & (-i)) tree[i] += delta;
    }

    int query(int i) { // prefix sum [1..i]
        int sum = 0;
        for (; i > 0; i -= i & (-i)) sum += tree[i];
        return sum;
    }

    int rangeQuery(int l, int r) { return query(r) - query(l-1); }
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 307 | Range Sum Query — Mutable | BIT / Segment Tree |
| LC 315 | Count of Smaller Numbers After Self | BIT + coordinate compression |
| LC 493 | Reverse Pairs | Merge Sort or BIT |
| LC 699 | Falling Squares | Segment Tree with lazy propagation |
