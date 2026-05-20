# 8. Graphs

### Theory

#### 8.1 Representations
- Adjacency matrix: O(V²) space, O(1) edge lookup
- Adjacency list: O(V+E) space, O(degree) neighbor iteration — preferred in most interview scenarios
- Edge list; implicit graphs (grids, states)

#### 8.2 Traversals
- BFS: shortest path in unweighted graph, level-by-level exploration
- DFS: topological sort, connected components, cycle detection, articulation points

#### 8.3 Shortest Paths
- BFS: unweighted or unit-weight graphs — O(V+E)
- Dijkstra's: non-negative weights — O((V+E) log V) with binary heap
- Bellman-Ford: negative weights, detects negative cycles — O(VE)
- Floyd-Warshall: all-pairs shortest path — O(V³)
- A*: heuristic-guided; used in pathfinding, not typically in interviews but relevant for senior roles

#### 8.4 Minimum Spanning Tree
- Kruskal's: sort edges, Union-Find — O(E log E)
- Prim's: greedy, grow MST from source — O(E log V) with heap

#### 8.5 Advanced Graph Problems
- Topological sort: DFS-based (reverse post-order) or Kahn's (BFS + in-degree)
- Strongly Connected Components (SCC): Kosaraju's, Tarjan's
- Bipartite check: 2-coloring via BFS/DFS
- Articulation points & bridges: Tarjan's low-link algorithm
- Maximum flow: Ford-Fulkerson, Edmonds-Karp

### Key Points
- Always clarify: directed or undirected? Weighted? Can there be cycles? Self-loops? Disconnected?
- Grid problems are implicit graphs: each cell is a node, 4 or 8 neighbors are edges — treat identically to explicit graphs
- BFS guarantees shortest path only in unweighted graphs
- Negative edge weights break Dijkstra — use Bellman-Ford
- Topological sort only exists for DAGs (Directed Acyclic Graphs)
- For connected components: Union-Find is often simpler than DFS for static graphs

### Examples

```java
// BFS shortest path — unweighted
int bfs(int[][] grid, int[] start, int[] end) {
    int rows = grid.length, cols = grid[0].length;
    boolean[][] visited = new boolean[rows][cols];
    Queue<int[]> queue = new ArrayDeque<>();
    queue.offer(start);
    visited[start[0]][start[1]] = true;
    int steps = 0;
    int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
    while (!queue.isEmpty()) {
        for (int size = queue.size(); size > 0; size--) {
            int[] cur = queue.poll();
            if (cur[0] == end[0] && cur[1] == end[1]) return steps;
            for (int[] d : dirs) {
                int nr = cur[0]+d[0], nc = cur[1]+d[1];
                if (nr>=0 && nr<rows && nc>=0 && nc<cols
                    && !visited[nr][nc] && grid[nr][nc] != 1) {
                    visited[nr][nc] = true;
                    queue.offer(new int[]{nr, nc});
                }
            }
        }
        steps++;
    }
    return -1;
}

// Topological sort — Kahn's algorithm
List<Integer> topoSort(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] inDegree = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); inDegree[e[1]]++; }
    Queue<Integer> q = new ArrayDeque<>();
    for (int i = 0; i < n; i++) if (inDegree[i] == 0) q.offer(i);
    List<Integer> order = new ArrayList<>();
    while (!q.isEmpty()) {
        int node = q.poll();
        order.add(node);
        for (int nb : adj.get(node)) if (--inDegree[nb] == 0) q.offer(nb);
    }
    return order.size() == n ? order : Collections.emptyList(); // empty = cycle
}

// Dijkstra's shortest path
int[] dijkstra(List<int[]>[] adj, int src, int n) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    PriorityQueue<int[]> pq = new PriorityQueue<>(Comparator.comparingInt(a -> a[1]));
    pq.offer(new int[]{src, 0});
    while (!pq.isEmpty()) {
        int[] cur = pq.poll();
        int u = cur[0], d = cur[1];
        if (d > dist[u]) continue; // stale entry
        for (int[] edge : adj[u]) {
            int v = edge[0], w = edge[1];
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.offer(new int[]{v, dist[v]});
            }
        }
    }
    return dist;
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 200 | Number of Islands | DFS/BFS/Union-Find |
| LC 207 | Course Schedule | Topo Sort / Cycle Detection |
| LC 210 | Course Schedule II | Kahn's |
| LC 417 | Pacific Atlantic Water Flow | Multi-source BFS |
| LC 127 | Word Ladder | BFS |
| LC 743 | Network Delay Time | Dijkstra |
| LC 1584 | Min Cost to Connect Points | Prim / Kruskal |
| LC 787 | Cheapest Flights K Stops | Bellman-Ford variant |
| LC 269 | Alien Dictionary | Topo Sort on chars |
| LC 332 | Reconstruct Itinerary | Eulerian path (Hierholzer's) |

### References
- CLRS Chapters 22–26
- *Competitive Programmer's Handbook* — Chapters 11–14
- Stanford CS161 (YouTube)
