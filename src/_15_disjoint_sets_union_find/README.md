# 15. Disjoint Sets (Union-Find)

### Theory
- Maintains partition of elements into disjoint sets
- Operations: `find(x)` → representative of x's set; `union(x, y)` → merge sets
- Optimizations: path compression (flatten tree on `find`) + union by rank/size
- With both optimizations: nearly O(1) amortized per operation — O(α(n)) where α is inverse Ackermann
- Applications: connected components, cycle detection (undirected), Kruskal's MST, offline LCA

### Key Points
- Path compression: on `find`, set every node's parent directly to root
- Union by rank: attach smaller tree under larger tree's root
- Do NOT use for directed graphs — only undirected
- DSU is simpler than DFS for "are these two nodes connected?" queries after static graph construction

### Examples

```java
class UnionFind {
    int[] parent, rank;

    UnionFind(int n) {
        parent = new int[n]; rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]); // path compression
        return parent[x];
    }

    boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false; // already connected
        if (rank[px] < rank[py]) { int t = px; px = py; py = t; }
        parent[py] = px;
        if (rank[px] == rank[py]) rank[px]++;
        return true;
    }

    boolean connected(int x, int y) { return find(x) == find(y); }
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 547 | Number of Provinces | Union-Find |
| LC 684 | Redundant Connection | Cycle detection with DSU |
| LC 1584 | Min Cost to Connect Points | Kruskal with DSU |
| LC 399 | Evaluate Division | Weighted Union-Find |
| LC 1061 | Lexicographically Smallest Equivalent String | DSU |
