# 1. Foundations & Complexity Analysis — Theory (Full Development)

---

<!-- TOC -->

* [1. Foundations & Complexity Analysis — Theory (Full Development)](#1-foundations--complexity-analysis--theory-full-development)
    * [T1. What Is an Algorithm — Properties: Correctness, Efficiency, Finiteness, Generality](#t1-what-is-an-algorithm--properties-correctness-efficiency-finiteness-generality)
        * [Definition](#definition)
        * [Property 1 — Correctness](#property-1--correctness)
        * [Property 2 — Efficiency](#property-2--efficiency)
        * [Property 3 — Finiteness](#property-3--finiteness)
        * [Property 4 — Generality](#property-4--generality)
        * [Summary Table](#summary-table)
    * [T2. Mathematical Induction and Loop Invariants as Proof Tools](#t2-mathematical-induction-and-loop-invariants-as-proof-tools)
        * [Why Proofs Matter in Algorithms](#why-proofs-matter-in-algorithms)
        * [Mathematical Induction](#mathematical-induction)
        * [Induction Applied to Algorithm Analysis](#induction-applied-to-algorithm-analysis)
        * [Loop Invariants](#loop-invariants)
        * [Loop Invariant: Insertion Sort](#loop-invariant-insertion-sort)
        * [Loop Invariant: Binary Search](#loop-invariant-binary-search)
        * [Connecting Induction to Invariants](#connecting-induction-to-invariants)
        * [Practical Use: Writing Correct Code from Invariants](#practical-use-writing-correct-code-from-invariants)
    * [T3. Asymptotic Notation: Big-O, Big-Ω, Big-Θ](#t3-asymptotic-notation-big-o-big-ω-big-θ)
        * [Why Asymptotic Notation Exists](#why-asymptotic-notation-exists)
        * [Big-O: Upper Bound](#big-o-upper-bound)
        * [Big-Ω: Lower Bound](#big-ω-lower-bound)
        * [Big-Θ: Tight Bound](#big-θ-tight-bound)
        * [Little-o and Little-ω (Strict Bounds)](#little-o-and-little-ω-strict-bounds)
        * [The Relationships Between Notations](#the-relationships-between-notations)
        * [Rules for Computing Big-O](#rules-for-computing-big-o)
        * [The Complexity Hierarchy](#the-complexity-hierarchy)
    * [T4. Best, Average, and Worst Case Analysis](#t4-best-average-and-worst-case-analysis)
        * [The Three Cases](#the-three-cases)
        * [Worst Case Analysis](#worst-case-analysis)
        * [Best Case Analysis — Common Pitfalls](#best-case-analysis--common-pitfalls)
        * [Average Case Analysis](#average-case-analysis)
        * [Average Case vs. Amortized](#average-case-vs-amortized)
        * [Case Analysis for Common Algorithms](#case-analysis-for-common-algorithms)
    * [T5. Amortized Analysis — Aggregate, Accounting, and Potential Methods](#t5-amortized-analysis--aggregate-accounting-and-potential-methods)
        * [Motivation](#motivation)
        * [Method 1 — Aggregate Analysis](#method-1--aggregate-analysis)
        * [Method 2 — Accounting (Banker's) Method](#method-2--accounting-bankers-method)
        * [Method 3 — Potential Method](#method-3--potential-method)
        * [Method Comparison](#method-comparison)
        * [Other Amortized Examples](#other-amortized-examples)
    * [T6. Space Complexity vs. Time Complexity Trade-offs](#t6-space-complexity-vs-time-complexity-trade-offs)
        * [Defining Space Complexity](#defining-space-complexity)
        * [The Fundamental Trade-off](#the-fundamental-trade-off)
        * [Common Trade-off Patterns](#common-trade-off-patterns)
        * [When to Choose Time over Space (and vice versa)](#when-to-choose-time-over-space-and-vice-versa)
        * [In-Place Algorithms](#in-place-algorithms)
    * [T7. The Master Theorem for Divide-and-Conquer Recurrences](#t7-the-master-theorem-for-divide-and-conquer-recurrences)
        * [What It Solves](#what-it-solves)
        * [The Critical Exponent](#the-critical-exponent)
        * [The Three Cases](#the-three-cases-1)
        * [Worked Examples](#worked-examples)
        * [When the Master Theorem Does NOT Apply](#when-the-master-theorem-does-not-apply)
        * [Master Theorem Quick Reference](#master-theorem-quick-reference)
        * [The Recursion Tree as an Alternative](#the-recursion-tree-as-an-alternative)

<!-- TOC -->

---

## T1. What Is an Algorithm — Properties: Correctness, Efficiency, Finiteness, Generality

### Definition

An **algorithm** is a finite, unambiguous sequence of instructions that takes some input, performs computation, and
produces an output that satisfies a defined goal. The word comes from the name of the 9th-century mathematician Muhammad
ibn Musa al-Khwarizmi, whose work formalized step-by-step problem solving.

More precisely, an algorithm is a **function** from inputs to outputs, described procedurally. What separates an
algorithm from arbitrary code is that it carries *provable guarantees*. The four classical properties are:

---

### Property 1 — Correctness

An algorithm is **correct** if, for every valid input, it produces the correct output as defined by the problem
specification.

Correctness has two components:

- **Partial correctness**: if the algorithm terminates, its output is correct.
- **Total correctness**: the algorithm terminates *and* its output is correct.

Total correctness = partial correctness + termination guarantee.

**Example — why this distinction matters:**

```java
// Partially correct: if it terminates, result is right.
// But does it always terminate?
static int collatz(int n) {
    while (n != 1) {
        if (n % 2 == 0) {
            n = n / 2;
        } else {
            n = 3 * n + 1;
        }
    }
    return 1;
}
```

The Collatz conjecture — that this always reaches 1 — is mathematically unproven. So `collatz()` is only partially
correct as of today.

**How to establish correctness:**

- Loop invariants (see T2)
- Mathematical induction (see T2)
- Pre/postconditions (Hoare triples)
- Testing (necessary but not sufficient — cannot prove correctness for all inputs)

---

### Property 2 — Efficiency

An algorithm is **efficient** if it uses an acceptable amount of computational resources (time and/or space) relative to
the size of its input.

Efficiency is never absolute — it is always relative to:

1. The problem size n
2. Available hardware
3. The best known algorithm for the same problem

**Two dimensions:**

| Dimension        | Question                                |
|------------------|-----------------------------------------|
| Time efficiency  | How many operations as a function of n? |
| Space efficiency | How much memory as a function of n?     |

**Efficiency tiers (approximate guidance):**

```
Input n ≈ 10⁸ → O(n) is the ceiling in most interview contexts
Input n ≈ 10⁶ → O(n log n) is acceptable
Input n ≈ 10⁴ → O(n²) is acceptable
Input n ≈ 20  → O(2ⁿ) is acceptable
```

Efficiency is analyzed asymptotically (Big-O, Big-Ω, Big-Θ — see T3). But efficiency in practice also depends on
constants, cache behavior, and memory allocation patterns — asymptotic analysis gives the shape of growth, not the exact
cost.

---

### Property 3 — Finiteness

An algorithm must **terminate** after a finite number of steps for every valid input.

A procedure that never terminates is not an algorithm — it is a process (e.g., an operating system event loop, a
server's main loop). These are intentionally non-terminating and are called *computational processes*, not algorithms.

**How to prove finiteness:**

Define a **loop variant** (also called a *bound function*): a non-negative integer quantity that:

1. Decreases by at least 1 on every iteration
2. Cannot go below 0

When the variant reaches 0 (or some base case), the algorithm must terminate.

```java
static int binarySearch(int[] arr, int target) {
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {             // Variant: hi - lo + 1
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            lo = mid + 1;          // Variant decreases: range shrinks
        } else {
            hi = mid - 1;          // Variant decreases: range shrinks
        }
    }
    return -1;
}
```

Variant at each step: `hi - lo + 1`. Each iteration either returns or strictly shrinks the search range. When `hi < lo`,
the range is empty and the loop terminates. ✓

---

### Property 4 — Generality

An algorithm is **general** if it solves an entire *class* of problems, not just a specific instance.

A procedure that computes `3 + 5 = 8` is not general. An algorithm for `a + b` for any integers a, b is general.

**Why generality matters:**

- General algorithms are reusable across many inputs
- They are testable across a problem space, not just a single case
- They expose edge cases (empty input, n=0, n=1, maximum values)

**The spectrum of generality:**

```
Least general                                        Most general
│ hardcoded answer │ handles one type │ handles all valid inputs │
```

**Practical implication:** When you design an algorithm, ask: "What is the full set of valid inputs?" Then ensure
correctness for all of them — not just the happy path. Edge cases are where generality is tested:

- Empty arrays
- Single-element inputs
- All-duplicate values
- Negative numbers, zeros
- Maximum/minimum integer values

---

### Summary Table

| Property    | Question it answers                | How to verify                 |
|-------------|------------------------------------|-------------------------------|
| Correctness | Does it produce the right answer?  | Invariants, induction, proof  |
| Efficiency  | Does it use acceptable resources?  | Complexity analysis           |
| Finiteness  | Does it always terminate?          | Loop variant / bound function |
| Generality  | Does it work for all valid inputs? | Edge case analysis            |

---

---

## T2. Mathematical Induction and Loop Invariants as Proof Tools

### Why Proofs Matter in Algorithms

Without proof, you have code that *seems* to work. With proof, you have an algorithm that *must* work. Formal
verification is impractical for large systems, but the reasoning patterns — induction and invariants — train your mind
to write code that is correct by construction, not by luck.

---

### Mathematical Induction

**Principle of Mathematical Induction (Weak Form):**

To prove a statement P(n) holds for all integers n ≥ n₀:

1. **Base case**: Prove P(n₀) is true.
2. **Inductive step**: Assume P(k) is true for some arbitrary k ≥ n₀ (the *inductive hypothesis*). Prove P(k+1) is true.
3. **Conclusion**: P(n) holds for all n ≥ n₀.

**Strong Induction:**

In the inductive step, you may assume P(m) holds for *all* m where n₀ ≤ m ≤ k, not just for k alone. Useful when a
recurrence depends on more than one prior value.

---

### Induction Applied to Algorithm Analysis

**Example 1 — Proving a sum formula:**

Claim: The sum of the first n positive integers is n(n+1)/2.

Formally: ∑ᵢ₌₁ⁿ i = n(n+1)/2

- **Base case** n=1: ∑ = 1. Formula: 1(2)/2 = 1. ✓
- **Inductive step**: Assume ∑ᵢ₌₁ᵏ i = k(k+1)/2.
  We want to show ∑ᵢ₌₁ᵏ⁺¹ i = (k+1)(k+2)/2.

  ∑ᵢ₌₁ᵏ⁺¹ i = (∑ᵢ₌₁ᵏ i) + (k+1)
  = k(k+1)/2 + (k+1)         [by inductive hypothesis]
  = (k+1)[k/2 + 1]
  = (k+1)(k+2)/2 ✓

**Why this matters for algorithms:** The cost analysis of many loops reduces to summing arithmetic or geometric series.
Induction is how those closed-form bounds are derived.

---

**Example 2 — Proving Merge Sort is correct (sketch):**

Claim: `mergeSort(arr)` returns arr sorted in non-decreasing order.

Proof by strong induction on n = arr.length:

- **Base case** n ≤ 1: A single element is trivially sorted. ✓
- **Inductive step**: Assume `mergeSort` is correct for all inputs of length < n.
    - `left = mergeSort(arr[0..mid])` — correct by inductive hypothesis (length < n)
    - `right = mergeSort(arr[mid+1..n-1])` — correct by inductive hypothesis (length < n)
    - `merge(left, right)` — the merge procedure on two sorted arrays produces a sorted array (proven separately by its
      own invariant)
    - Therefore `mergeSort(arr)` returns a sorted array. ✓

---

### Loop Invariants

A **loop invariant** is a property that:

1. Holds *before* the first iteration (initialization)
2. If it holds at the start of iteration i, it holds at the start of iteration i+1 (maintenance)
3. When the loop terminates, the invariant + termination condition together imply correctness (termination)

Loop invariants are the primary formal tool for proving iterative algorithms correct. They are the iterative counterpart
of induction.

**The three obligations (mirroring induction):**

| Invariant Obligation | Analogous Induction Step             |
|----------------------|--------------------------------------|
| Initialization       | Base case                            |
| Maintenance          | Inductive step                       |
| Termination          | Applying P(n) to conclude the result |

---

### Loop Invariant: Insertion Sort

```java
static void insertionSort(int[] arr) {
    for (int i = 1; i < arr.length; i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
```

**Invariant**: At the start of each iteration of the outer `for` loop with index i, the subarray `arr[0..i-1]` contains
the first i elements of the original array in sorted order.

- **Initialization**: i = 1. `arr[0..0]` is a single element — trivially sorted. ✓
- **Maintenance**: Assume `arr[0..i-1]` is sorted. The inner loop shifts elements greater than `key` one position right,
  then inserts `key` at its correct position. After this, `arr[0..i]` is sorted. ✓
- **Termination**: The loop ends when i = n. The invariant tells us `arr[0..n-1]` is sorted — the entire array is
  sorted. ✓

---

### Loop Invariant: Binary Search

```java
static int binarySearch(int[] arr, int target) {
    int lo = 0, hi = arr.length - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return -1;
}
```

**Invariant**: If `target` exists in `arr`, then `target` exists in `arr[lo..hi]`.

- **Initialization**: lo=0, hi=n-1. The invariant holds trivially — the entire array is in range. ✓
- **Maintenance**:
    - If `arr[mid] < target`: target cannot be in `arr[lo..mid]`, so we safely set `lo = mid+1`. Invariant preserved. ✓
    - If `arr[mid] > target`: target cannot be in `arr[mid..hi]`, so we safely set `hi = mid-1`. Invariant preserved. ✓
- **Termination**: `lo > hi` → the range is empty. By the invariant, if target were present, it would be in the empty
  range — contradiction. Therefore target is not in arr. Return -1. ✓

---

### Connecting Induction to Invariants

They are two expressions of the same idea:

```
Induction:   Base case → P(n₀) true
             Inductive step → P(k) ⟹ P(k+1)
             ∴ P(n) true for all n

Invariant:   Initialization → I holds before loop starts
             Maintenance → I holds at start of i ⟹ I holds at start of i+1
             Termination → I ∧ ¬(loop condition) ⟹ algorithm is correct
```

The loop counter plays the role of n; the invariant plays the role of P.

---

### Practical Use: Writing Correct Code from Invariants

Before writing a loop, state the invariant first. The invariant tells you:

- What the loop variable means at all times
- How to update state correctly
- When and why the loop terminates with a correct result

```
Example: "Given a sorted array, find the leftmost position where val ≥ target."

Invariant: arr[lo-1] < target and arr[hi] >= target (with sentinel lo=0, hi=n)
→ This invariant directly tells you the boundary conditions and the correct return value.
→ Writing the code from this invariant produces a correct binary search variant
  with no off-by-one bugs.
```

---

---

## T3. Asymptotic Notation: Big-O, Big-Ω, Big-Θ

### Why Asymptotic Notation Exists

When we analyze algorithms, we want to describe how resource usage grows with input size n, *independent of*:

- The specific machine running the code
- Programming language constants
- Low-level implementation details

Asymptotic notation captures the *rate of growth* by discarding constants and lower-order terms, and by bounding
behavior for sufficiently large n.

---

### Big-O: Upper Bound

**Formal definition:**

f(n) = O(g(n)) if and only if there exist positive constants c and n₀ such that:

```
f(n) ≤ c · g(n)   for all n ≥ n₀
```

Interpretation: g(n) is an **upper bound** on f(n) up to a constant factor, for sufficiently large n.

**What Big-O answers:** "How bad can this algorithm get at most?"

**Examples:**

```
f(n) = 3n² + 5n + 7

Is f(n) = O(n²)?
  We need: 3n² + 5n + 7 ≤ c·n² for large n
  For n ≥ 1: 3n² + 5n + 7 ≤ 3n² + 5n² + 7n² = 15n²
  Choose c = 15, n₀ = 1. ✓ So f(n) = O(n²).

Is f(n) = O(n³)?
  Yes — O(n²) implies O(n³), but it's a loose bound.

Is f(n) = O(n)?
  No — for any constant c, 3n² eventually exceeds c·n.
```

**Common mistake:** O(n) does not mean "fast." It means "grows at most linearly." A linear scan of 10¹⁰ elements is O(n)
and may take hours.

---

### Big-Ω: Lower Bound

**Formal definition:**

f(n) = Ω(g(n)) if and only if there exist positive constants c and n₀ such that:

```
f(n) ≥ c · g(n)   for all n ≥ n₀
```

Interpretation: g(n) is a **lower bound** on f(n) up to a constant factor.

**What Big-Ω answers:** "How good can this algorithm ever be, in the best case?"

Also used to state **lower bounds on problems** — the minimum cost any algorithm must pay to solve the problem.

```
Example: Any comparison-based sorting algorithm requires Ω(n log n) comparisons
in the worst case. This is a lower bound on the problem, not just an algorithm.
→ No comparison sort can do better than O(n log n) in the worst case.
```

---

### Big-Θ: Tight Bound

**Formal definition:**

f(n) = Θ(g(n)) if and only if f(n) = O(g(n)) AND f(n) = Ω(g(n)).

Equivalently: there exist positive constants c₁, c₂, and n₀ such that:

```
c₁ · g(n) ≤ f(n) ≤ c₂ · g(n)   for all n ≥ n₀
```

Interpretation: g(n) is a **tight bound** — it captures both the upper and lower behavior.

**What Big-Θ answers:** "What is the exact growth rate of this algorithm?"

```
f(n) = 3n² + 5n + 7

Θ(n²):
  Upper: 3n² + 5n + 7 ≤ 15n² ✓ (c₂ = 15)
  Lower: 3n² + 5n + 7 ≥ 3n²   ✓ (c₁ = 3)
  Therefore f(n) = Θ(n²)
```

---

### Little-o and Little-ω (Strict Bounds)

Less commonly tested but occasionally appear:

| Notation | Meaning                          | Formal condition       |
|----------|----------------------------------|------------------------|
| f = o(g) | f grows *strictly slower* than g | f(n)/g(n) → 0 as n → ∞ |
| f = ω(g) | f grows *strictly faster* than g | f(n)/g(n) → ∞ as n → ∞ |

Example: n = o(n²), n² = ω(n), n = o(n log n)

---

### The Relationships Between Notations

```
Analogy with real numbers:

f = O(g)  ↔  f ≤ g   (up to constants)
f = Ω(g)  ↔  f ≥ g   (up to constants)
f = Θ(g)  ↔  f = g   (up to constants)
f = o(g)  ↔  f < g   (strictly)
f = ω(g)  ↔  f > g   (strictly)
```

---

### Rules for Computing Big-O

**1. Drop constants:**

```
O(3n) = O(n)
O(n/2) = O(n)
O(100) = O(1)
```

**2. Drop lower-order terms:**

```
O(n² + n) = O(n²)
O(n log n + n) = O(n log n)
O(2ⁿ + n¹⁰⁰) = O(2ⁿ)
```

**3. Sequential composition — add:**

```java
void f(int[] arr) {
    pass1(arr);   // O(n)
    pass2(arr);   // O(n log n)
    pass3(arr);   // O(1)
}
// Total: O(n) + O(n log n) + O(1) = O(n log n)
```

**4. Nested composition — multiply:**

```java
for(int i = 0;
i<n;i++){       // O(n)
        for(
int j = 0;
j<n;j++){   // O(n) per outer iteration

doWork();                    // O(1)
    }
            }
// Total: O(n) × O(n) = O(n²)
```

**5. Logarithm base is irrelevant (up to a constant factor):**

```
log₂(n) = log₁₀(n) / log₁₀(2) = Θ(log n)
All logarithms differ by a constant factor → same Big-Θ class.
```

---

### The Complexity Hierarchy

```
O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

Concrete values at n = 1,000,000:

| Class      | Value at n = 10⁶ | Category    |
|------------|------------------|-------------|
| O(1)       | 1                | Constant    |
| O(log n)   | ~20              | Sub-linear  |
| O(√n)      | 1,000            | Sub-linear  |
| O(n)       | 1,000,000        | Linear      |
| O(n log n) | ~20,000,000      | Near-linear |
| O(n²)      | 10¹²             | Quadratic   |
| O(2ⁿ)      | 10³⁰⁰⁰⁰⁰         | Exponential |

---

---

## T4. Best, Average, and Worst Case Analysis

### The Three Cases

For any algorithm on an input of size n, there is a distribution of possible inputs. The cases capture different points
on this distribution:

| Case             | Definition                                            | Formal notation              |
|------------------|-------------------------------------------------------|------------------------------|
| **Best case**    | Minimum resource usage over all inputs of size n      | T_best(n) = min over inputs  |
| **Worst case**   | Maximum resource usage over all inputs of size n      | T_worst(n) = max over inputs |
| **Average case** | Expected resource usage over a distribution of inputs | T_avg(n) = E[T(n)]           |

**Critical insight:** These three cases are *independent* of Big-O/Ω/Θ. Each case can itself be described with any
asymptotic notation. The cases describe *which inputs* to consider; the notation describes *how fast the cost grows* for
those inputs.

---

### Worst Case Analysis

Worst case is the most commonly analyzed because:

1. It provides a **guarantee** — the algorithm will never exceed this cost
2. It is tractable to analyze — you maximize over inputs, which is often explicit
3. It is what interviewers mean when they say "what's the time complexity?"

```java
static int linearSearch(int[] arr, int target) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == target) return i;
    }
    return -1;
}
// Best case:    O(1)  — target is at index 0
// Worst case:   O(n)  — target is at last index or absent
// Average case: O(n/2) = O(n) — assuming uniform random position
```

The worst case is what you must guarantee to users of your code.

---

### Best Case Analysis — Common Pitfalls

Best case analysis is often misleading and rarely used to characterize algorithm performance. However, it matters in two
legitimate contexts:

1. **Algorithm design**: Algorithms can be augmented to check for already-sorted input (e.g., Timsort checks if the
   array is already sorted: O(n) best case, O(n log n) worst).
2. **Lower bounds**: The best case gives a lower bound on the algorithm's cost — it can never be cheaper than its best
   case.

**Danger**: Using best case to argue an algorithm is "fast" is misleading. Bubble sort has O(n) best case; it's still O(
n²) in general.

---

### Average Case Analysis

Average case analysis requires specifying a **probability distribution** over inputs. Without this, "average" is
undefined.

Common assumptions:

- Uniform random permutation of input elements
- Uniform random keys (for hashing)
- Arbitrary adversarial inputs (this gives worst case)

**Example — Quicksort:**

```
Worst case:   O(n²)      — pivot is always min or max (e.g., sorted input with naive pivot)
Best case:    O(n log n) — pivot always splits array exactly in half
Average case: O(n log n) — over uniform random permutations
```

The average case analysis of Quicksort is among the most elegant in CS. In expectation, a random pivot lands within the
middle half of the sorted order with probability 1/2. Each "good" split reduces the problem size by at least a factor of
3/4. Over n levels of such splits, the expected total work is O(n log n).

---

### Average Case vs. Amortized

These are frequently confused:

|             | Average Case                                                     | Amortized                                                      |
|-------------|------------------------------------------------------------------|----------------------------------------------------------------|
| What varies | Input distribution                                               | Sequence of operations                                         |
| Probability | Relies on probability                                            | No probability — worst case over a sequence                    |
| Question    | "What is the expected cost for one operation on a random input?" | "What is the worst-case cost per operation over n operations?" |

---

### Case Analysis for Common Algorithms

| Algorithm         | Best       | Average    | Worst      |
|-------------------|------------|------------|------------|
| Linear Search     | O(1)       | O(n)       | O(n)       |
| Binary Search     | O(1)       | O(log n)   | O(log n)   |
| Bubble Sort       | O(n)       | O(n²)      | O(n²)      |
| Insertion Sort    | O(n)       | O(n²)      | O(n²)      |
| Merge Sort        | O(n log n) | O(n log n) | O(n log n) |
| Quicksort         | O(n log n) | O(n log n) | O(n²)      |
| Heapsort          | O(n log n) | O(n log n) | O(n log n) |
| Hash table lookup | O(1)       | O(1)       | O(n)       |

---

---

## T5. Amortized Analysis — Aggregate, Accounting, and Potential Methods

### Motivation

Some operations are occasionally expensive but cheap on average over a long sequence. Amortized analysis captures this
by distributing the cost of expensive operations over the many cheap ones that surround them.

**Key distinction**: Amortized analysis is *not* probabilistic. It gives a *worst-case guarantee* for the average cost
per operation over a sequence of n operations — no probability involved.

If an algorithm has amortized cost O(1) per operation, it means: no matter how you construct a sequence of n operations,
the total cost is O(n).

---

### Method 1 — Aggregate Analysis

Compute the total cost of n operations directly, then divide by n to get the amortized cost per operation.

**Example — Dynamic Array (ArrayList in Java):**

Each `add()` is O(1) if there is space. When full, the array doubles in size: a resize copies all k current elements,
costing O(k).

Capacity doubling sequence for n adds: 1, 2, 4, 8, 16, ..., ≤ n

Total copy cost = 1 + 2 + 4 + 8 + ... + n = 2n - 1 < 2n  [geometric series]

Total cost of n adds = n (insertions) + 2n (copies) = 3n = O(n)

Amortized cost per add = O(n)/n = **O(1) amortized**

Even though individual adds can cost O(n) (during resize), the amortized cost is O(1).

---

### Method 2 — Accounting (Banker's) Method

Assign "amortized charges" to each operation. Cheap operations are **overcharged** — the surplus is stored as credit.
Expensive operations **consume credit** rather than paying the full actual cost.

Requirement: at all times, the total credit in the "bank" must remain non-negative. This ensures actual cost ≤ total
amortized charges.

**Example — Dynamic Array:**

Assign amortized cost = 3 per add:

- 1 token pays for the actual insertion
- 1 token is stored on the element just inserted (future copy cost)
- 1 token is stored on an element in the first half (future copy cost for an older element)

When resize happens:

- The array is full: every element in the second half has 1 token (from when it was inserted)
- Every element in the first half has 1 token left over from earlier insertions
- Total tokens available = n, which exactly covers the n copy operations during resize ✓

Total amortized charge: 3 per operation → O(1) amortized.

---

### Method 3 — Potential Method

Define a **potential function** Φ(Dᵢ) mapping the data structure state Dᵢ to a real number representing "stored energy."

The **amortized cost** of operation i is defined as:

```
â_i = c_i + Φ(D_i) - Φ(D_{i-1})

where:
  c_i = actual cost of operation i
  Φ(D_i) = potential after operation i
  Φ(D_{i-1}) = potential before operation i
```

Summing over n operations:

```
∑ â_i = ∑ c_i + Φ(D_n) - Φ(D_0)

If Φ(D_n) ≥ Φ(D_0), then:  ∑ c_i ≤ ∑ â_i
(total actual cost ≤ total amortized cost)
```

**Example — Dynamic Array:**

Define Φ(D) = 2 × (current size) − (current capacity)

- Φ starts at 0 (empty array, size=0, capacity=1 → 0-1... adjust: Φ(D₀)=0)
- Φ grows as elements are inserted
- When the array is full: size = capacity, so Φ = 2n - n = n
- After resize: new capacity = 2n, size = n+1 (after inserting), Φ = 2(n+1) - 2n = 2

**Amortized cost of a normal add (no resize):**

```
â = c + ΔΦ = 1 + 2 = 3
```

**Amortized cost of an add with resize (actual cost = n + 1):**

```
Before resize: Φ = 2n - n = n
After resize:  Φ = 2(n+1) - 2n = 2
â = (n+1) + (2 - n) = 3
```

Every add has amortized cost exactly 3 → O(1) amortized. ✓

---

### Method Comparison

| Method     | Approach                       | Best used when                                             |
|------------|--------------------------------|------------------------------------------------------------|
| Aggregate  | Total cost / n                 | All operations are similar; easy to sum total              |
| Accounting | Assign credits per operation   | You can identify which cheap ops "pay for" expensive ones  |
| Potential  | Define a Φ function over state | Operations on complex data structures (heaps, splay trees) |

All three methods must give the same amortized bound — they are three frameworks for the same underlying truth.

---

### Other Amortized Examples

**Stack with multipop:**

- `push(x)`: O(1) actual
- `multipop(k)`: O(min(k, s)) actual, where s = stack size

Potential: Φ = number of elements on stack

- Amortized push: 1 + 1 = 2 = O(1)
- Amortized multipop of k elements: k + (−k) = 0 = O(1)

Over n operations: total actual cost = O(n) → O(1) amortized per operation.

**Binary counter (increment):**

- Increment flips bits; worst case O(k) flips (k = number of bits)

Potential: Φ = number of 1-bits in the counter

- Each increment: sets some 0-bit, clears t trailing 1-bits. Actual cost = t+1.
- ΔΦ = 1 - t
- Amortized = (t+1) + (1-t) = 2 = O(1) amortized per increment ✓

---

---

## T6. Space Complexity vs. Time Complexity Trade-offs

### Defining Space Complexity

**Space complexity** is the amount of memory used by an algorithm as a function of input size n.

There are two ways to count space:

1. **Total space**: includes the input itself
2. **Auxiliary space**: only the additional memory beyond the input (more commonly what "space complexity" means in an
   interview context)

```
Example: merge sort
  Input: array of n elements — O(n) space
  Auxiliary: merge buffer — O(n) additional space
  Total: O(n)
  Auxiliary: O(n)
```

Call stack space for recursion also counts:

```
Binary search (recursive): O(log n) stack frames → O(log n) auxiliary space
                           even though no arrays are allocated
```

---

### The Fundamental Trade-off

**Time and space are often inversely related.** Using more space often allows you to precompute results, enabling faster
queries. Using less space often forces recomputation.

The canonical examples:

| Strategy                   | Time       | Space        | Trade-off direction |
|----------------------------|------------|--------------|---------------------|
| Precompute all results     | O(1) query | O(n) or more | Space for time      |
| Recompute each time        | O(n) query | O(1)         | Time for space      |
| Memoization / DP           | O(n) time  | O(n) space   | Space for time      |
| Streaming / rolling window | O(n) time  | O(1) space   | Time for space      |

---

### Common Trade-off Patterns

**Pattern 1 — Memoization: trade space for time**

```java
// Naive Fibonacci: O(2ⁿ) time, O(n) space (call stack)
static int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}

// Memoized: O(n) time, O(n) space (cache + call stack)
static Map<Integer, Integer> memo = new HashMap<>();

static int fibMemo(int n) {
    if (memo.containsKey(n)) return memo.get(n);
    if (n <= 1) return n;
    int result = fibMemo(n - 1) + fibMemo(n - 2);
    memo.put(n, result);
    return result;
}

// Space-optimized DP: O(n) time, O(1) space
static int fibDP(int n) {
    if (n <= 1) return n;
    int a = 0, b = 1;
    for (int i = 2; i <= n; i++) {
        int c = a + b;
        a = b;
        b = c;
    }
    return b;
}
```

Moving from memoized to space-optimized: we lose the ability to look up fib(k) for arbitrary k, but gain O(1) space.
That is the trade-off made explicit.

**Pattern 2 — Prefix sums: precompute for faster range queries**

```java
// Without prefix sum: O(n) per range query
static int rangeSum(int[] arr, int l, int r) {
    int sum = 0;
    for (int i = l; i <= r; i++) sum += arr[i];
    return sum;
}

// With prefix sum: O(n) precompute, O(1) per query
int[] prefix = new int[arr.length + 1];
for(
int i = 0;
i<arr.length;i++){
prefix[i +1]=prefix[i]+arr[i];
        }

static int rangeSumFast(int[] prefix, int l, int r) {
    return prefix[r + 1] - prefix[l];
}
```

O(n) additional space bought us O(n) → O(1) per query. If you have q queries: total cost drops from O(nq) to O(n + q).

**Pattern 3 — Hash map vs. sorted array**

```
Lookup in HashMap:      O(1) average,  O(n) space
Lookup in sorted array: O(log n)       O(1) auxiliary space (input is the storage)
```

For small n, the sorted array + binary search often wins in practice despite worse asymptotic lookup, due to cache
locality.

---

### When to Choose Time over Space (and vice versa)

**Prefer trading space for time when:**

- Query frequency is high (many lookups, many range queries)
- Time constraints are tight (real-time systems, latency-sensitive APIs)
- Input fits comfortably in available RAM

**Prefer trading time for space when:**

- Memory is constrained (embedded systems, large datasets on disk)
- The computation is a one-shot operation (not repeated)
- Data is streaming (cannot store the full input)

**Classic interview framing:**
> "Your current solution is O(n²) time and O(1) space. Can you do better?"
> The expected answer is often: O(n) time and O(n) space using a HashMap.

Always state both dimensions when presenting a solution. The ability to articulate the trade-off is what separates a
strong answer from a weak one.

---

### In-Place Algorithms

An **in-place** algorithm uses O(1) auxiliary space (or O(log n) for recursion stack — definitions vary).

Examples:

- Heapsort: O(n log n) time, O(1) auxiliary space
- Quicksort: O(n log n) average time, O(log n) stack space (in-place)
- Mergesort: O(n log n) time, O(n) auxiliary space (not in-place without tricks)

In-place sorting is a fundamental trade-off: you give up the simplicity of auxiliary space to achieve memory efficiency.

---

---

## T7. The Master Theorem for Divide-and-Conquer Recurrences

### What It Solves

Many divide-and-conquer algorithms follow this pattern:

- Divide the problem into **a** subproblems
- Each subproblem has size **n/b**
- Recombining the subproblem solutions costs **f(n)**

This gives the recurrence:

```
T(n) = a·T(n/b) + f(n)

where:
  a ≥ 1  (number of subproblems)
  b > 1  (factor by which input shrinks)
  f(n)   (cost of divide + combine steps)
```

The Master Theorem gives a closed-form solution for T(n) in three cases.

---

### The Critical Exponent

Define: **p = log_b(a)**

This is the exponent of n in the "work done by the recursion tree leaves" term. It represents how fast the subproblem
tree grows.

The Master Theorem compares f(n) — the work at each level — against n^p — the work at the leaves.

---

### The Three Cases

**Case 1 — Leaves dominate:**

```
If f(n) = O(n^(p−ε)) for some ε > 0 (f grows strictly slower than n^p)

Then: T(n) = Θ(n^p)
```

The leaves of the recursion tree do the most work. The combine step is negligible.

**Case 2 — Equal work at every level:**

```
If f(n) = Θ(n^p · log^k(n)) for some k ≥ 0

Then: T(n) = Θ(n^p · log^(k+1)(n))

Most common sub-case: k=0, so if f(n) = Θ(n^p) → T(n) = Θ(n^p · log n)
```

The work is evenly distributed across all levels. Each level contributes equally, and there are log n levels.

**Case 3 — Root dominates:**

```
If f(n) = Ω(n^(p+ε)) for some ε > 0 (f grows strictly faster than n^p)
AND the regularity condition holds: a·f(n/b) ≤ c·f(n) for some c < 1 and large n

Then: T(n) = Θ(f(n))
```

The top level of the recursion does the most work. The subproblems are a negligible fraction of the total.

---

### Worked Examples

**Example 1 — Merge Sort:**

```
T(n) = 2T(n/2) + n
a=2, b=2, f(n)=n

p = log₂(2) = 1  →  n^p = n

f(n) = n = Θ(n^1 · log⁰(n)) = Θ(n^p)  → Case 2 with k=0

T(n) = Θ(n · log n) = Θ(n log n) ✓
```

**Example 2 — Binary Search:**

```
T(n) = T(n/2) + 1
a=1, b=2, f(n)=1

p = log₂(1) = 0  →  n^p = 1

f(n) = 1 = Θ(n⁰) = Θ(n^p)  → Case 2 with k=0

T(n) = Θ(log n) ✓
```

**Example 3 — Strassen's Matrix Multiplication:**

```
T(n) = 7T(n/2) + n²
a=7, b=2, f(n)=n²

p = log₂(7) ≈ 2.807  →  n^p = n^2.807

f(n) = n² = O(n^(2.807 − ε))  → Case 1

T(n) = Θ(n^log₂7) ≈ Θ(n^2.807)

This beats naive matrix multiplication's O(n³). ✓
```

**Example 4 — Case 3:**

```
T(n) = 2T(n/2) + n²
a=2, b=2, f(n)=n²

p = log₂(2) = 1  →  n^p = n

f(n) = n² = Ω(n^(1+ε))  → need to check regularity condition:
  a·f(n/b) = 2·(n/2)² = n²/2 ≤ (1/2)·n²  → c=1/2 < 1 ✓  Regularity holds.

T(n) = Θ(n²) ✓
```

---

### When the Master Theorem Does NOT Apply

The Master Theorem fails in these situations:

1. **Non-uniform subproblem sizes**: T(n) = T(n/3) + T(2n/3) + n → use recursion tree
2. **f(n) is not polynomially larger/smaller than n^p**: e.g., T(n) = 2T(n/2) + n/log n — gap between f and n^p is not
   polynomial
3. **Non-constant a or b**: T(n) = nT(n/2) — a depends on n
4. **Subtraction instead of division**: T(n) = T(n−1) + 1 — not a divide-and-conquer split

For cases like T(n) = T(n/3) + T(2n/3) + n:

- Use the recursion tree: each level costs n, depth is log_{3/2}(n) → O(n log n)

---

### Master Theorem Quick Reference

| Recurrence   | a | b | p=log_b(a) | f(n) | Case | Result      |
|--------------|---|---|------------|------|------|-------------|
| T(n/2) + 1   | 1 | 2 | 0          | 1    | 2    | O(log n)    |
| 2T(n/2) + n  | 2 | 2 | 1          | n    | 2    | O(n log n)  |
| 4T(n/2) + n  | 4 | 2 | 2          | n    | 1    | O(n²)       |
| 4T(n/2) + n² | 4 | 2 | 2          | n²   | 2    | O(n² log n) |
| 4T(n/2) + n³ | 4 | 2 | 2          | n³   | 3    | O(n³)       |
| 7T(n/2) + n² | 7 | 2 | ~2.807     | n²   | 1    | O(n^2.807)  |
| 3T(n/3) + n  | 3 | 3 | 1          | n    | 2    | O(n log n)  |
| 2T(n/4) + 1  | 2 | 4 | 0.5        | 1    | 1    | O(√n)       |

---

### The Recursion Tree as an Alternative

When the Master Theorem does not apply, draw the recursion tree:

1. At level 0 (root): cost = f(n)
2. At level 1: a subproblems each of size n/b, each costing f(n/b) → total: a·f(n/b)
3. At level k: aᵏ subproblems of size n/bᵏ → total: aᵏ·f(n/bᵏ)
4. Leaves: at depth log_b(n), each subproblem has size 1 → n^p leaves total

Sum all levels. If one level dominates, that's your answer (corresponds to Cases 1 or 3). If all levels are equal,
multiply by the number of levels (Case 2).

```
Recursion tree for T(n) = 2T(n/2) + n:

Level 0: n
Level 1: n/2 + n/2 = n
Level 2: n/4 + n/4 + n/4 + n/4 = n
...
Level log n: n leaf nodes, cost 1 each = n

Total: n × (log n + 1) levels = O(n log n) ✓
```