<div align="center">

# 🧠 DSA Patterns Roadmap

> A curated, pattern-based roadmap to master Data Structures & Algorithms for coding interviews.

[![Problems](https://img.shields.io/badge/Problems-150%2B-blue?style=flat-square)](https://leetcode.com)
[![Patterns](https://img.shields.io/badge/Patterns-22-green?style=flat-square)](#patterns)
[![Stars](https://img.shields.io/github/stars/KushalVijay/DSA-Patterns-Roadmap?style=flat-square)](https://github.com/KushalVijay/DSA-Patterns-Roadmap/stargazers)
[![Forks](https://img.shields.io/github/forks/KushalVijay/DSA-Patterns-Roadmap?style=flat-square)](https://github.com/KushalVijay/DSA-Patterns-Roadmap/network/members)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

<br/>

*Stop grinding randomly. Learn the patterns, recognize the problem type, and solve confidently.*

</div>

---

## 📌 Why This Roadmap?

Most DSA prep resources throw hundreds of problems at you without structure. This roadmap takes a **pattern-first** approach — once you internalize a pattern, you can solve entire families of problems you've never seen before.

**Built for:**
- 🎯 Software engineers preparing for FAANG / top-tier interviews
- 📚 Students building DSA fundamentals from scratch
- 🔁 Engineers revisiting and solidifying problem-solving skills

---

## 🗺️ Table of Contents

| # | Pattern | # of Problems |
|---|---------|--------------|
| 1 | [Fast and Slow Pointer](#1-fast-and-slow-pointer) | 4 |
| 2 | [Overlapping Intervals](#2-overlapping-intervals) | 5 |
| 3 | [Prefix Sum](#3-prefix-sum) | 5 |
| 4 | [Sliding Window](#4-sliding-window) | 13 |
| 5 | [Two Pointers](#5-two-pointers) | 6 |
| 6 | [Cyclic Sort (Index-Based)](#6-cyclic-sort-index-based) | 4 |
| 7 | [Reversal of Linked List (In-place)](#7-reversal-of-linked-list-in-place) | 3 |
| 8 | [Matrix Manipulation](#8-matrix-manipulation) | 4 |
| 9 | [Breadth First Search (BFS)](#9-breadth-first-search-bfs) | 4 |
| 10 | [Depth First Search (DFS)](#10-depth-first-search-dfs) | 6 |
| 11 | [Backtracking](#11-backtracking) | 7 |
| 12 | [Modified Binary Search](#12-modified-binary-search) | 9 |
| 13 | [Bitwise XOR](#13-bitwise-xor) | 5 |
| 14 | [Top 'K' Elements](#14-top-k-elements) | 4 |
| 15 | [K-way Merge](#15-k-way-merge) | 4 |
| 16 | [Two Heaps](#16-two-heaps) | 3 |
| 17 | [Monotonic Stack](#17-monotonic-stack) | 6 |
| 18 | [Trees](#18-trees) | 35+ |
| 19 | [Dynamic Programming](#19-dynamic-programming) | 30+ |
| 20 | [Graphs](#20-graphs) | 10 |
| 21 | [Greedy](#21-greedy) | 7 |
| 22 | [Design Data Structure](#22-design-data-structure) | 6 |

---

## Patterns

### 1. Fast and Slow Pointer

> **When to use:** Problems involving cycles in linked lists, finding middle elements, or detecting periodicity.

| Problem | Difficulty |
|---------|-----------|
| [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) | 🟡 Medium |
| [Remove Nth Node from the End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | 🟡 Medium |
| [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) | 🟡 Medium |
| [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) | 🟢 Easy |

---

### 2. Overlapping Intervals

> **When to use:** Problems that require merging, inserting, or finding relations between time/range intervals.

| Problem | Difficulty |
|---------|-----------|
| [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | 🟡 Medium |
| [Insert Interval](https://leetcode.com/problems/insert-interval/) | 🟡 Medium |
| [My Calendar II](https://leetcode.com/problems/my-calendar-ii/) | 🟡 Medium |
| [Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/) | 🟡 Medium |
| [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | 🟡 Medium |

---

### 3. Prefix Sum

> **When to use:** Range sum queries, cumulative totals, and subarray problems where preprocessing sums saves repeated computation.

| Problem | Difficulty |
|---------|-----------|
| [Find the Middle Index in Array](https://leetcode.com/problems/find-the-middle-index-in-array/) | 🟢 Easy |
| [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | 🟡 Medium |
| [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | 🟡 Medium |
| [Number of Ways to Split Array](https://leetcode.com/problems/number-of-ways-to-split-array/) | 🟡 Medium |
| [Range Sum Query 2D](https://leetcode.com/problems/range-sum-query-2d-immutable/) | 🟡 Medium |

---

### 4. Sliding Window

> **When to use:** Contiguous subarray / substring problems. Fixed size for exact-K windows; variable size for optimal windows under a constraint.

#### Fixed Size

| Problem | Difficulty |
|---------|-----------|
| [Maximum Sum Subarray of Size K](https://leetcode.com/problems/maximum-average-subarray-i/) | 🟢 Easy |
| [Number of Subarrays having Average ≥ Threshold](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/) | 🟡 Medium |
| [Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) | 🟡 Medium |
| [Permutation in String](https://leetcode.com/problems/permutation-in-string/) | 🟡 Medium |
| [Sliding Subarray Beauty](https://leetcode.com/problems/sliding-subarray-beauty/) | 🟡 Medium |
| [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | 🔴 Hard |

#### Variable Size

| Problem | Difficulty |
|---------|-----------|
| [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | 🟡 Medium |
| [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | 🟡 Medium |
| [Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/) | 🟡 Medium |
| [Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones-iii/) | 🟡 Medium |
| [Fruits Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) | 🟡 Medium |
| [Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/) | 🟡 Medium |
| [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | 🔴 Hard |

---

### 5. Two Pointers

> **When to use:** Sorted arrays, pair/triplet sum problems, or partitioning problems where two indices move toward each other.

| Problem | Difficulty |
|---------|-----------|
| [Two Sum II - Input Array is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | 🟡 Medium |
| [Dutch National Flag: Sort Colors](https://leetcode.com/problems/sort-colors/) | 🟡 Medium |
| [Next Permutation](https://leetcode.com/problems/next-permutation/) | 🟡 Medium |
| [Bag of Tokens](https://leetcode.com/problems/bag-of-tokens/) | 🟡 Medium |
| [Container with Most Water](https://leetcode.com/problems/container-with-most-water/) | 🟡 Medium |
| [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | 🔴 Hard |

---

### 6. Cyclic Sort (Index-Based)

> **When to use:** Problems involving arrays where elements are in range `[1, n]` or `[0, n]` and you need to find missing/duplicate numbers.

| Problem | Difficulty |
|---------|-----------|
| [Missing Number](https://leetcode.com/problems/missing-number/) | 🟢 Easy |
| [Find Missing Numbers](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) | 🟢 Easy |
| [Set Mismatch](https://leetcode.com/problems/set-mismatch/) | 🟢 Easy |
| [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) | 🔴 Hard |

---

### 7. Reversal of Linked List (In-place)

> **When to use:** Reversing all or part of a linked list without extra space.

| Problem | Difficulty |
|---------|-----------|
| [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | 🟢 Easy |
| [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | 🔴 Hard |
| [Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) | 🟡 Medium |

---

### 8. Matrix Manipulation

> **When to use:** Grid traversal, rotation, spiral access, or in-place transformation of 2D arrays.

| Problem | Difficulty |
|---------|-----------|
| [Rotate Image](https://leetcode.com/problems/rotate-image/) | 🟡 Medium |
| [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | 🟡 Medium |
| [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) | 🟡 Medium |
| [Game of Life](https://leetcode.com/problems/game-of-life/) | 🟡 Medium |

---

### 9. Breadth First Search (BFS)

> **When to use:** Shortest path in unweighted graphs, level-order processing, or multi-source spreading (e.g., rotten oranges).

| Problem | Difficulty |
|---------|-----------|
| [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/) | 🟡 Medium |
| [Rotten Oranges](https://leetcode.com/problems/rotting-oranges/) | 🟡 Medium |
| [As Far From Land as Possible](https://leetcode.com/problems/as-far-from-land-as-possible/) | 🟡 Medium |
| [Word Ladder](https://leetcode.com/problems/word-ladder/) | 🔴 Hard |

---

### 10. Depth First Search (DFS)

> **When to use:** Exploring all paths, connected components, cycle detection, and tree-like recursive decomposition.

| Problem | Difficulty |
|---------|-----------|
| [Number of Closed Islands](https://leetcode.com/problems/number-of-closed-islands/) | 🟡 Medium |
| [Coloring a Border](https://leetcode.com/problems/coloring-a-border/) | 🟡 Medium |
| [Number of Enclaves](https://leetcode.com/problems/number-of-enclaves/) | 🟡 Medium |
| [Time Needed to Inform All Employees](https://leetcode.com/problems/time-needed-to-inform-all-employees/) | 🟡 Medium |
| [Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) | 🟡 Medium |

---

### 11. Backtracking

> **When to use:** Generating all combinations, permutations, or subsets; constraint satisfaction problems like N-Queens or Sudoku.

| Problem | Difficulty |
|---------|-----------|
| [Permutation II](https://leetcode.com/problems/permutations-ii/) | 🟡 Medium |
| [Combination Sum](https://leetcode.com/problems/combination-sum/) | 🟡 Medium |
| [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | 🟡 Medium |
| [N-Queens](https://leetcode.com/problems/n-queens/) | 🔴 Hard |
| [Sudoku Solver](https://leetcode.com/problems/sudoku-solver/) | 🔴 Hard |
| [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | 🟡 Medium |
| [Word Search](https://leetcode.com/problems/word-search/) | 🟡 Medium |

---

### 12. Modified Binary Search

> **When to use:** Searching in sorted (or partially sorted) arrays, finding peaks, or binary searching on the answer space.

| Problem | Difficulty |
|---------|-----------|
| [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | 🟡 Medium |
| [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | 🟡 Medium |
| [Find Peak Element](https://leetcode.com/problems/find-peak-element/) | 🟡 Medium |
| [Single Element in a Sorted Array](https://leetcode.com/problems/single-element-in-a-sorted-array/) | 🟡 Medium |
| [Minimum Time to Arrive on Time](https://leetcode.com/problems/minimum-speed-to-arrive-on-time/) | 🟡 Medium |
| [Capacity to Ship Packages within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | 🟡 Medium |
| [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | 🟡 Medium |
| [Find in Mountain Array](https://leetcode.com/problems/find-in-mountain-array/) | 🔴 Hard |
| [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | 🔴 Hard |

---

### 13. Bitwise XOR

> **When to use:** Finding unique elements, detecting differences between arrays, or prefix XOR for range queries.

| Problem | Difficulty |
|---------|-----------|
| [Missing Number](https://leetcode.com/problems/missing-number/) | 🟢 Easy |
| [Single Number II](https://leetcode.com/problems/single-number-ii/) | 🟡 Medium |
| [Single Number III](https://leetcode.com/problems/single-number-iii/) | 🟡 Medium |
| [Find the Original Array of Prefix XOR](https://leetcode.com/problems/find-the-original-array-of-prefix-xor/) | 🟡 Medium |
| [XOR Queries of a Subarray](https://leetcode.com/problems/xor-queries-of-a-subarray/) | 🟡 Medium |

---

### 14. Top 'K' Elements

> **When to use:** Finding the K largest/smallest/most-frequent elements using a heap (priority queue).

| Problem | Difficulty |
|---------|-----------|
| [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | 🟡 Medium |
| [Kth Largest Element](https://leetcode.com/problems/kth-largest-element-in-an-array/) | 🟡 Medium |
| [Ugly Number II](https://leetcode.com/problems/ugly-number-ii/) | 🟡 Medium |
| [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | 🟡 Medium |

---

### 15. K-way Merge

> **When to use:** Merging K sorted lists/arrays; finding the Kth smallest across multiple sorted sources.

| Problem | Difficulty |
|---------|-----------|
| [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) | 🟡 Medium |
| [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) | 🟡 Medium |
| [Merge K Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | 🔴 Hard |
| [Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) | 🔴 Hard |

---

### 16. Two Heaps

> **When to use:** Problems that require tracking both the lower and upper halves of a data stream simultaneously (e.g., running median).

| Problem | Difficulty |
|---------|-----------|
| [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | 🔴 Hard |
| [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) | 🔴 Hard |
| [IPO](https://leetcode.com/problems/ipo/) | 🔴 Hard |

---

### 17. Monotonic Stack

> **When to use:** Next greater/smaller element, span problems, and histogram area problems where you need O(n) traversal with order tracking.

| Problem | Difficulty |
|---------|-----------|
| [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) | 🟡 Medium |
| [Next Greater Node in Linked List](https://leetcode.com/problems/next-greater-node-in-linked-list/) | 🟡 Medium |
| [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | 🟡 Medium |
| [Online Stock Span](https://leetcode.com/problems/online-stock-span/) | 🟡 Medium |
| [Maximum Width Ramp](https://leetcode.com/problems/maximum-width-ramp/) | 🟡 Medium |
| [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | 🔴 Hard |

---

### 18. Trees

> **When to use:** Any problem on Binary Trees, Binary Search Trees, or N-ary trees. Sub-patterns by operation type below.

#### Level Order Traversal

| Problem | Difficulty |
|---------|-----------|
| [Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | 🟡 Medium |
| [Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | 🟡 Medium |
| [Even Odd Tree](https://leetcode.com/problems/even-odd-tree/) | 🟡 Medium |
| [Reverse Odd Levels](https://leetcode.com/problems/reverse-odd-levels-of-binary-tree/) | 🟡 Medium |
| [Deepest Leaves Sum](https://leetcode.com/problems/deepest-leaves-sum/) | 🟡 Medium |
| [Add One Row to Tree](https://leetcode.com/problems/add-one-row-to-tree/) | 🟡 Medium |
| [Maximum Width of Binary Tree](https://leetcode.com/problems/maximum-width-of-binary-tree/) | 🟡 Medium |
| [All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) | 🟡 Medium |

#### Tree Construction

| Problem | Difficulty |
|---------|-----------|
| [Construct BT from Preorder and Inorder](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | 🟡 Medium |
| [Construct BT from Postorder and Inorder](https://leetcode.com/problems/construct-binary-tree-from-inorder-and-postorder-traversal/) | 🟡 Medium |
| [Maximum Binary Tree](https://leetcode.com/problems/maximum-binary-tree/) | 🟡 Medium |
| [Construct BST from Preorder](https://leetcode.com/problems/construct-binary-search-tree-from-preorder-traversal/) | 🟡 Medium |

#### Height Related

| Problem | Difficulty |
|---------|-----------|
| [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | 🟢 Easy |
| [Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/) | 🟢 Easy |
| [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | 🟢 Easy |
| [Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/) | 🟢 Easy |

#### Root to Leaf Path

| Problem | Difficulty |
|---------|-----------|
| [Binary Tree Paths](https://leetcode.com/problems/binary-tree-paths/) | 🟢 Easy |
| [Path Sum II](https://leetcode.com/problems/path-sum-ii/) | 🟡 Medium |
| [Sum Root to Leaf Numbers](https://leetcode.com/problems/sum-root-to-leaf-numbers/) | 🟡 Medium |
| [Smallest String Starting from Leaf](https://leetcode.com/problems/smallest-string-starting-from-leaf/) | 🟡 Medium |
| [Insufficient Nodes in Root to Leaf Paths](https://leetcode.com/problems/insufficient-nodes-in-root-to-leaf-paths/) | 🟡 Medium |
| [Pseudo-Palindromic Paths in a Binary Tree](https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/) | 🟡 Medium |
| [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | 🔴 Hard |

#### Ancestor Problems

| Problem | Difficulty |
|---------|-----------|
| [LCA of Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | 🟡 Medium |
| [Maximum Difference Between Node and Ancestor](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/) | 🟡 Medium |
| [LCA of Deepest Leaves](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves/) | 🟡 Medium |
| [Kth Ancestor of a Tree Node](https://leetcode.com/problems/kth-ancestor-of-a-tree-node/) | 🔴 Hard |

#### Binary Search Tree

| Problem | Difficulty |
|---------|-----------|
| [Validate BST](https://leetcode.com/problems/validate-binary-search-tree/) | 🟡 Medium |
| [Range Sum of BST](https://leetcode.com/problems/range-sum-of-bst/) | 🟢 Easy |
| [Minimum Absolute Difference in BST](https://leetcode.com/problems/minimum-absolute-difference-in-bst/) | 🟢 Easy |
| [Insert into a BST](https://leetcode.com/problems/insert-into-a-binary-search-tree/) | 🟡 Medium |
| [LCA of BST](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | 🟡 Medium |

---

### 19. Dynamic Programming

> **When to use:** Optimization problems with overlapping subproblems and optimal substructure. Identify recurrence → memoize or tabulate.

#### Take / Not Take (0/1 Knapsack)

| Problem | Difficulty |
|---------|-----------|
| [House Robber II](https://leetcode.com/problems/house-robber-ii/) | 🟡 Medium |
| [Target Sum](https://leetcode.com/problems/target-sum/) | 🟡 Medium |
| [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/) | 🟡 Medium |
| [Ones and Zeroes](https://leetcode.com/problems/ones-and-zeroes/) | 🟡 Medium |
| [Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/) | 🟡 Medium |

#### Infinite Supply (Unbounded Knapsack)

| Problem | Difficulty |
|---------|-----------|
| [Coin Change](https://leetcode.com/problems/coin-change/) | 🟡 Medium |
| [Coin Change II](https://leetcode.com/problems/coin-change-ii/) | 🟡 Medium |
| [Perfect Squares](https://leetcode.com/problems/perfect-squares/) | 🟡 Medium |
| [Minimum Cost For Tickets](https://leetcode.com/problems/minimum-cost-for-tickets/) | 🟡 Medium |

#### Longest Increasing Subsequence (LIS)

| Problem | Difficulty |
|---------|-----------|
| [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | 🟡 Medium |
| [Largest Divisible Subset](https://leetcode.com/problems/largest-divisible-subset/) | 🟡 Medium |
| [Maximum Length of Pair Chain](https://leetcode.com/problems/maximum-length-of-pair-chain/) | 🟡 Medium |
| [Number of LIS](https://leetcode.com/problems/number-of-longest-increasing-subsequence/) | 🟡 Medium |
| [Longest String Chain](https://leetcode.com/problems/longest-string-chain/) | 🟡 Medium |

#### DP on Grids

| Problem | Difficulty |
|---------|-----------|
| [Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) | 🟡 Medium |
| [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/) | 🟡 Medium |
| [Triangle](https://leetcode.com/problems/triangle/) | 🟡 Medium |
| [Minimum Falling Path Sum](https://leetcode.com/problems/minimum-falling-path-sum/) | 🟡 Medium |
| [Maximal Square](https://leetcode.com/problems/maximal-square/) | 🟡 Medium |
| [Cherry Pickup](https://leetcode.com/problems/cherry-pickup/) | 🔴 Hard |
| [Dungeon Game](https://leetcode.com/problems/dungeon-game/) | 🔴 Hard |

#### DP on Strings

| Problem | Difficulty |
|---------|-----------|
| [Longest Common Subsequence](https://leetcode.com/problems/longest-common-subsequence/) | 🟡 Medium |
| [Longest Palindromic Subsequence](https://leetcode.com/problems/longest-palindromic-subsequence/) | 🟡 Medium |
| [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) | 🟡 Medium |
| [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | 🟡 Medium |
| [Edit Distance](https://leetcode.com/problems/edit-distance/) | 🟡 Medium |
| [Minimum ASCII Delete Sum for Two Strings](https://leetcode.com/problems/minimum-ascii-delete-sum-for-two-strings/) | 🟡 Medium |
| [Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/) | 🔴 Hard |
| [Shortest Common Supersequence](https://leetcode.com/problems/shortest-common-supersequence/) | 🔴 Hard |
| [Wildcard Matching](https://leetcode.com/problems/wildcard-matching/) | 🔴 Hard |

#### DP on Stocks

| Problem | Difficulty |
|---------|-----------|
| [Buy and Sell Stocks II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/) | 🟡 Medium |
| [Buy and Sell Stocks III](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/) | 🔴 Hard |
| [Buy and Sell Stocks IV](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iv/) | 🔴 Hard |
| [Buy and Sell Stocks with Cooldown](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) | 🟡 Medium |
| [Buy and Sell Stocks with Transaction Fee](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/) | 🟡 Medium |

---

### 20. Graphs

> **When to use:** Any problem with nodes and edges — dependency ordering, connected components, network problems.

#### Topological Sort

| Problem | Difficulty |
|---------|-----------|
| [Course Schedule](https://leetcode.com/problems/course-schedule/) | 🟡 Medium |
| [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | 🟡 Medium |
| [Strange Printer II](https://leetcode.com/problems/strange-printer-ii/) | 🔴 Hard |
| [Sequence Reconstruction](https://leetcode.com/problems/sequence-reconstruction/) | 🟡 Medium |
| [Alien Dictionary](https://leetcode.com/problems/alien-dictionary/) | 🔴 Hard |

#### Union-Find (Disjoint Set Union)

| Problem | Difficulty |
|---------|-----------|
| [Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/) | 🟡 Medium |
| [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | 🟡 Medium |
| [Accounts Merge](https://leetcode.com/problems/accounts-merge/) | 🟡 Medium |
| [Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) | 🟡 Medium |

---

### 21. Greedy

> **When to use:** When a locally optimal choice at each step leads to a globally optimal solution. Always verify the greedy choice property.

| Problem | Difficulty |
|---------|-----------|
| [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | 🟡 Medium |
| [Gas Station](https://leetcode.com/problems/gas-station/) | 🟡 Medium |
| [Bag of Tokens](https://leetcode.com/problems/bag-of-tokens/) | 🟡 Medium |
| [Boats to Save People](https://leetcode.com/problems/boats-to-save-people/) | 🟡 Medium |
| [Wiggle Subsequence](https://leetcode.com/problems/wiggle-subsequence/) | 🟡 Medium |
| [Car Pooling](https://leetcode.com/problems/car-pooling/) | 🟡 Medium |
| [Candy](https://leetcode.com/problems/candy/) | 🔴 Hard |

---

### 22. Design Data Structure

> **When to use:** System design and OOP-heavy interview rounds. Focuses on efficient data structure composition.

| Problem | Difficulty |
|---------|-----------|
| [Design Twitter](https://leetcode.com/problems/design-twitter/) | 🟡 Medium |
| [Design Browser History](https://leetcode.com/problems/design-browser-history/) | 🟡 Medium |
| [Design Circular Deque](https://leetcode.com/problems/design-circular-deque/) | 🟡 Medium |
| [Snapshot Array](https://leetcode.com/problems/snapshot-array/) | 🟡 Medium |
| [LRU Cache](https://leetcode.com/problems/lru-cache/) | 🟡 Medium |
| [LFU Cache](https://leetcode.com/problems/lfu-cache/) | 🔴 Hard |

---

## 🚀 How to Use This Roadmap

1. **Study the pattern first.** Before jumping into problems, understand the core idea behind each pattern — what type of problem it solves and why it works.
2. **Solve in order.** Problems within each section are roughly ordered from foundational to challenging.
3. **Don't look at solutions too early.** Give each problem at least 20–30 minutes before checking hints.
4. **Revisit.** Come back to problems you struggled with after a week. Spaced repetition is key.
5. **Time yourself.** In interviews you have 30–45 minutes. Practice under pressure.

---

## 📊 Progress Tracker

Use this as a checklist. Copy it to your own fork and mark problems as you complete them.

| Pattern | Progress |
|---------|---------|
| Fast & Slow Pointer | `0 / 4` |
| Overlapping Intervals | `0 / 5` |
| Prefix Sum | `0 / 5` |
| Sliding Window | `0 / 13` |
| Two Pointers | `0 / 6` |
| Cyclic Sort | `0 / 4` |
| Linked List Reversal | `0 / 3` |
| Matrix Manipulation | `0 / 4` |
| BFS | `0 / 4` |
| DFS | `0 / 5` |
| Backtracking | `0 / 7` |
| Modified Binary Search | `0 / 9` |
| Bitwise XOR | `0 / 5` |
| Top K Elements | `0 / 4` |
| K-way Merge | `0 / 4` |
| Two Heaps | `0 / 3` |
| Monotonic Stack | `0 / 6` |
| Trees | `0 / 35+` |
| Dynamic Programming | `0 / 30+` |
| Graphs | `0 / 10` |
| Greedy | `0 / 7` |
| Design Data Structure | `0 / 6` |

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Add problems to existing patterns
- Suggest new patterns that are missing
- Fix broken links or incorrect difficulty labels
- Improve pattern descriptions

Please open an issue or submit a PR.

---

## 📚 Resources

- [NeetCode](https://neetcode.io) — Video explanations aligned with this roadmap
- [LeetCode](https://leetcode.com) — Problem platform
- [Grokking the Coding Interview](https://www.educative.io/courses/grokking-the-coding-interview) — Deep pattern breakdowns

---

<div align="center">

*If this roadmap helped you, please ⭐ the repo — it helps others find it!*

</div>
