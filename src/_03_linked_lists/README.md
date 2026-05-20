# 3. Linked Lists

### Theory
- Singly linked, doubly linked, circular linked lists
- Node structure; head/tail sentinel nodes
- Memory layout: non-contiguous, pointer-chasing cost (cache-unfriendly)
- Common operations and their complexities: insert/delete (O(1) with pointer), search (O(n))
- Floyd's cycle detection algorithm (fast/slow pointers)
- Reverse in-place; merge two lists; find middle

### Key Points
- In Java, `LinkedList` implements both `List` and `Deque` — useful but rarely the right choice for interviews; build your own node structure
- Drawing pointer diagrams before coding saves enormous time
- Dummy/sentinel head node eliminates null checks on insert/delete at head — always use it
- When reversing, you need three pointers: `prev`, `curr`, `next` — trace through a 3-node example
- Fast/slow pointer: after meeting in cycle, reset one to head — they meet at cycle entrance

### Explanation

**Reverse a Singly Linked List:**
Iteratively maintain `prev = null`, `curr = head`. At each step: save `next = curr.next`, point `curr.next = prev`, advance both. After loop, `prev` is new head.

**Floyd's Cycle Detection:**
- Phase 1: slow moves 1 step, fast moves 2 steps. If they meet → cycle exists.
- Phase 2: reset slow to head, keep fast at meeting point. Advance both 1 step. They meet at cycle entrance.
- Proof: if cycle length is C and entrance is at distance k from head, they meet at distance k inside the cycle.

### Examples

```java
// Reverse singly linked list — O(n) time, O(1) space
ListNode reverse(ListNode head) {
    ListNode prev = null, curr = head;
    while (curr != null) {
        ListNode next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

// Find middle — slow/fast pointer
ListNode findMiddle(ListNode head) {
    ListNode slow = head, fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }
    return slow; // for even length, returns second middle
}

// Merge two sorted lists with dummy head
ListNode mergeSorted(ListNode l1, ListNode l2) {
    ListNode dummy = new ListNode(0), curr = dummy;
    while (l1 != null && l2 != null) {
        if (l1.val <= l2.val) { curr.next = l1; l1 = l1.next; }
        else                  { curr.next = l2; l2 = l2.next; }
        curr = curr.next;
    }
    curr.next = (l1 != null) ? l1 : l2;
    return dummy.next;
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 206 | Reverse Linked List | Iterative/Recursive reversal |
| LC 21 | Merge Two Sorted Lists | Dummy head, merge |
| LC 141 | Linked List Cycle | Floyd's |
| LC 142 | Linked List Cycle II | Floyd's Phase 2 |
| LC 19 | Remove Nth Node From End | Two pointers offset by N |
| LC 23 | Merge k Sorted Lists | Heap / Divide & Conquer |
| LC 25 | Reverse Nodes in k-Group | Hard — recursive groups |
| LC 146 | LRU Cache | HashMap + Doubly Linked List |

### References
- CLRS Chapter 10
- *Cracking the Coding Interview* — Chapter 2
