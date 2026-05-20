# 1. Foundations & Complexity Analysis

### Theory
- What is an algorithm; properties (correctness, efficiency, finiteness, generality)
- Mathematical induction and loop invariants as proof tools
- Asymptotic notation: Big-O, Big-Ω, Big-Θ
- Best, average, worst case analysis
- Amortized analysis (aggregate, accounting, potential methods)
- Space complexity vs. time complexity trade-offs
- The Master Theorem for divide-and-conquer recurrences

### Key Points
- Big-O describes an *upper bound*, not the exact cost — never conflate O(n) with "always fast"
- O(1) amortized ≠ O(1) per operation (e.g., `ArrayList.add()`)
- Ignoring constants matters for asymptotic analysis but *not* for real-world performance at scale
- A lower time complexity does not always mean better code: cache locality, branch prediction, and allocation costs matter in practice
- Interviewers expect you to state complexity *and justify it* — not just recite it

### Explanation
Complexity analysis answers: "how does the resource usage grow as input size n grows?" The key classes to internalize (fastest to slowest):

```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

**Amortized example — Dynamic Array:**
A `resizing array` copies all elements when full (O(n) copy), but over a sequence of n push operations the total cost is O(2n), so *amortized* O(1) per push.

**Master Theorem:**
For T(n) = aT(n/b) + f(n):
- If f(n) = O(n^(log_b(a) − ε)) → T(n) = Θ(n^log_b(a))
- If f(n) = Θ(n^log_b(a)) → T(n) = Θ(n^log_b(a) · log n)
- If f(n) = Ω(n^(log_b(a) + ε)) → T(n) = Θ(f(n))

### Examples
| Algorithm | Time | Space |
|---|---|---|
| Binary Search | O(log n) | O(1) |
| Merge Sort | O(n log n) | O(n) |
| Fibonacci (naive) | O(2ⁿ) | O(n) |
| Fibonacci (memoized) | O(n) | O(n) |
| BFS/DFS | O(V + E) | O(V) |

### Coding Problems
- LeetCode 2. Add Two Numbers — reason about time/space from first principles
- Analyze your own solutions for every problem you solve: always state O(T) and O(S)

### References
- *Introduction to Algorithms (CLRS)* — Chapters 2–4
- *Grokking Algorithms* — Chapter 1
- MIT 6.006 Lecture 1–3 (YouTube, free)
