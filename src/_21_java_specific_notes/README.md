# 21. Java-Specific DSA Notes

> You already write Java daily. This section highlights where Java's specifics matter in interviews.

### Collections & Data Structures
| Interface | Implementation | Notes |
|---|---|---|
| `List` | `ArrayList` | Dynamic array; prefer over `LinkedList` for most cases |
| `List` | `LinkedList` | Use as `Deque`, not as general list |
| `Map` | `HashMap` | O(1) avg; unordered |
| `Map` | `LinkedHashMap` | Insertion-order; base of LRU cache |
| `Map` | `TreeMap` | Sorted by key; O(log n); `floorKey`, `ceilingKey` |
| `Set` | `HashSet` | O(1) avg; unordered |
| `Set` | `TreeSet` | Sorted; O(log n); `floor`, `ceiling`, `headSet`, `tailSet` |
| `Queue/Deque` | `ArrayDeque` | Use instead of `Stack`; both stack and queue |
| `Queue` | `PriorityQueue` | Min-heap by default |

### Key Java Gotchas
- `Integer` vs `int`: unboxing in `PriorityQueue.contains()` is O(n); `==` compares references for Integer
- `Arrays.asList()` returns fixed-size list — can't add/remove; use `new ArrayList<>(Arrays.asList(...))`
- `Collections.sort()` vs `Arrays.sort()`: TimSort for objects, Dual-Pivot QS for primitives
- `String` is immutable in Java — concatenating in a loop is O(n²); always use `StringBuilder`
- `char` arithmetic: `'a' + 1 == 'b'` works; `s.charAt(i) - 'a'` gives 0-based index
- `Math.min`, `Math.max`, `Math.abs` — safe; `Integer.MAX_VALUE + 1` overflows to negative
- Autoboxing in streams: `int[]` → `IntStream`, not `Stream<Integer>`

### Useful One-Liners
```java
// Sort array descending
Integer[] arr = ...; Arrays.sort(arr, Collections.reverseOrder());

// Frequency map
Map<Character, Long> freq = s.chars().mapToObj(c -> (char)c)
    .collect(Collectors.groupingBy(c -> c, Collectors.counting()));

// TreeMap floor/ceiling
TreeMap<Integer, String> map = new TreeMap<>();
map.floorKey(x);   // largest key <= x
map.ceilingKey(x); // smallest key >= x

// PriorityQueue with custom comparator (max-heap)
PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> b[1] - a[1]);
```
