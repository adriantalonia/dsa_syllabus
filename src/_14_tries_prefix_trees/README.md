# 14. Tries (Prefix Trees)

### Theory
- Tree where each node represents a character; root represents empty string
- Each path from root to terminal node represents a word/prefix
- Space: O(ALPHABET_SIZE × key_length × N) in worst case
- Operations: insert O(L), search O(L), startsWith O(L) where L = key length
- Compressed trie (Patricia trie, Radix tree): merge single-child nodes
- Suffix tree: all suffixes of a string; O(n) construction (Ukkonen's)

### Key Points
- Tries are optimal for prefix queries — O(L) regardless of number of words
- Used in autocomplete, spell-check, IP routing tables
- In interviews, implement a simple trie from scratch — it's a 10-minute exercise
- XOR trie: store binary representation of integers; find maximum XOR pair in O(n log max)

### Examples

```java
class Trie {
    private TrieNode root = new TrieNode();

    static class TrieNode {
        TrieNode[] children = new TrieNode[26];
        boolean isEnd;
    }

    public void insert(String word) {
        TrieNode cur = root;
        for (char c : word.toCharArray()) {
            int idx = c - 'a';
            if (cur.children[idx] == null) cur.children[idx] = new TrieNode();
            cur = cur.children[idx];
        }
        cur.isEnd = true;
    }

    public boolean search(String word) {
        TrieNode node = find(word);
        return node != null && node.isEnd;
    }

    public boolean startsWith(String prefix) {
        return find(prefix) != null;
    }

    private TrieNode find(String s) {
        TrieNode cur = root;
        for (char c : s.toCharArray()) {
            int idx = c - 'a';
            if (cur.children[idx] == null) return null;
            cur = cur.children[idx];
        }
        return cur;
    }
}
```

### Coding Problems
| # | Problem | Pattern |
|---|---------|---------|
| LC 208 | Implement Trie | Basic Trie |
| LC 211 | Design Add and Search Words | Trie + wildcard DFS |
| LC 212 | Word Search II | Trie + DFS on grid |
| LC 421 | Maximum XOR of Two Numbers | XOR Trie |
| LC 745 | Prefix and Suffix Search | Double-ended Trie |
