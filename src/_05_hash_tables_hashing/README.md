# 5. Hash Tables & Hashing

### Theory
- Hash function: maps key → index in backing array
- Collision resolution: chaining (linked lists/trees) vs. open addressing (linear probing, quadratic, double hashing)
- Load factor α = n/m; resize at threshold (typically 0.75)
- Expected O(1) insert/search/delete; O(n) worst case (adversarial input / poor hash)
- Java's `HashMap`: chaining with tree-ification at chain length 8 (red-black tree in bins)
- `HashSet` is backed by `HashMap`; `LinkedHashMap` maintains insertion order; `TreeMap` maintains sorted order (O(log n))

### Key Points
- Hash tables trade space for time — they are often the "obvious optimization" in an interview
- A two-sum problem is almost always solved with a hash map
- Java's `hashCode()` contract: equal objects must have equal hash codes — critical when using custom objects as keys
- Distributed systems use consistent hashing (avoid this term in DSA but understand it for system design rounds)
- `ConcurrentHashMap` in Java uses segment locking / CAS — relevant for multi-threaded problems

### Explanation

**Chaining:**
Each bucket holds a list. Insert always O(1); lookup/delete O(1) average, O(n) worst. Java 8+ converts chains of length ≥ 8 to red-black trees → O(log n) worst case.

**Open Addressing (Linear Probing):**
On collision, probe `h(k), h(k)+1, h(k)+2, ...`. Requires careful deletion (use tombstone markers). Better cache performance than chaining.

**Rolling Hash (Rabin-Karp):**
Used for substring search and sliding window with hash comparison. Compute hash in O(1) by updating: `newHash = (oldHash * base - leftChar * base^len + rightChar) % mod`.

### Examples

```java
// Frequency map pattern — base of many interview problems
Map<Integer, Integer> freq = new HashMap<>();
for (int x : nums) freq.merge(x, 1, Integer::sum);

// Anagram grouping — canonical form as key
Map<String, List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> map = new HashMap<>();
    for (String s : strs) {
        char[] ca = s.toCharArray();
        Arrays.sort(ca);
        String key = new String(ca);
        map.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(map.values());
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 1 | Two Sum | HashMap complement |
| LC 49 | Group Anagrams | Sorted key or frequency key |
| LC 128 | Longest Consecutive Sequence | HashSet, O(n) |
| LC 146 | LRU Cache | LinkedHashMap or custom |
| LC 290 | Word Pattern | Bijective mapping |
| LC 380 | Insert Delete GetRandom O(1) | HashMap + ArrayList |
| LC 41 | First Missing Positive | Array-as-hash-table |

### References
- CLRS Chapter 11
- Java `HashMap` source code (OpenJDK) — worth reading once
