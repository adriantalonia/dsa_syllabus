# 20. Advanced Topics & System Design Overlap

### Theory

#### 20.1 String Algorithms
- KMP (Knuth-Morris-Pratt): O(n+m) substring search using failure function
- Rabin-Karp: rolling hash for multi-pattern search
- Z-algorithm: Z-array for pattern matching in O(n)
- Manacher's algorithm: O(n) longest palindromic substring
- Boyer-Moore: practical substring search with bad-character and good-suffix heuristics

#### 20.2 Number Theory (for interview completeness)
- GCD (Euclid's algorithm), LCM
- Sieve of Eratosthenes: O(n log log n) prime generation
- Modular arithmetic, fast exponentiation (binary exponentiation)
- Combinatorics: nCr with Pascal's triangle or modular inverse

#### 20.3 Geometry (rare in interviews, common at quant firms)
- Convex hull (Graham scan O(n log n))
- Line intersection, point-in-polygon
- Rotating calipers for closest pair

#### 20.4 Data Structure Design (common at senior level)
- Skip list: O(log n) expected ops, simpler to implement than balanced BST
- Bloom filter: probabilistic set membership, O(1) insert/query
- Consistent hashing: distributed load balancing
- Count-Min Sketch: approximate frequency counting
- LFU / LRU cache implementation from scratch

### Key Points
- At senior/staff level, interviewers expect you to *design* data structures, not just use them
- "Design a cache with O(1) LRU operations" → HashMap + Doubly Linked List (LC 146)
- Bloom filters are frequently asked in system design — know false positive rate formula
- String algorithms rarely appear verbatim but the concepts (rolling hash, KMP failure function) appear in harder LC problems

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 28 | Find Index of First Occurrence in String | KMP |
| LC 5 | Longest Palindromic Substring | Manacher / Expand center |
| LC 214 | Shortest Palindrome | KMP |
| LC 460 | LFU Cache | HashMap + Doubly Linked List |
| LC 432 | All O(1) Data Structure | Doubly LL + HashMap |
