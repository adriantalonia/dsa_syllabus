# 4. Stacks & Queues

### Theory
- Stack: LIFO — push/pop/peek all O(1)
- Queue: FIFO — enqueue/dequeue O(1)
- Monotonic stack: maintains elements in increasing or decreasing order
- Deque (double-ended queue): O(1) at both ends
- Priority Queue: not a true queue — see §7 Heaps
- Applications: expression evaluation, DFS, BFS, undo systems, sliding window maximum

### Key Points
- In Java: use `Deque<T>` (preferably `ArrayDeque`) for both stack and queue — `Stack<T>` is legacy/synchronized, avoid it
- Monotonic stack is one of the most underrated interview patterns — recognize it by: "next greater element," "largest rectangle," "trapping rain water"
- Circular buffer implementation of queue: O(1) enqueue/dequeue without shifting
- BFS always uses a queue; DFS always uses a stack (or call stack via recursion)

### Explanation

**Monotonic Stack Pattern:**
Maintain a stack where elements are always in sorted order (increasing or decreasing). When a new element violates the order, pop until the invariant is restored. Each element is pushed/popped at most once → O(n) total.

Use for: next greater element, previous smaller element, largest rectangle in histogram, stock span problem.

**Expression Evaluation:**
Two stacks: operands and operators. When an operator arrives, compare precedence with top of operator stack before pushing. Apply all pending higher-precedence operators first.

### Examples

```java
// Next Greater Element — O(n) with monotonic stack
int[] nextGreater(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // stores indices
    for (int i = 0; i < n; i++) {
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            result[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return result;
}

// Valid Parentheses
boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') stack.push(c);
        else {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if (c == ')' && top != '(') return false;
            if (c == ']' && top != '[') return false;
            if (c == '}' && top != '{') return false;
        }
    }
    return stack.isEmpty();
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 20 | Valid Parentheses | Stack |
| LC 84 | Largest Rectangle in Histogram | Monotonic Stack |
| LC 85 | Maximal Rectangle | Monotonic Stack |
| LC 155 | Min Stack | Auxiliary min-tracking stack |
| LC 232 | Implement Queue using Stacks | Two-stack trick |
| LC 739 | Daily Temperatures | Monotonic Stack |
| LC 295 | Find Median from Data Stream | Two Heaps |

### References
- CLRS Chapter 10
- *Competitive Programmer's Handbook* — Chapter 8
