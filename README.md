# Data Structures and Algorithms in Java

A reference collection of Java implementations and practice exercises, organized by topic. It covers data structures, classic algorithms and multiple approaches to common problems.

## Topic map

| Area | Examples in the repository |
| --- | --- |
| Arrays and hashing | `ArrayLists/`, `Hashing/`: pair sums, anagrams, subarrays and set operations |
| Trees | `BinaryTree/`, `BinarySearchTree/`, `Tries/`, `SegmentTrees/`, `Heaps/` |
| Linear data structures | `LinkedList/`, `Queue/`, `Stack/` |
| Graph algorithms | `Graph/`: Dijkstra, Bellman-Ford, Kruskal, Prim, strongly connected components and topological sorting |
| Dynamic programming | `DynamicProgramming/`: knapsack, LCS, LIS, coin change, edit distance and matrix-chain multiplication |
| Search and optimization | `BackTracking/`, `GreedyAlgorithms/`: Sudoku, N-queens, permutations and scheduling |

Several DP folders include separate recursive, memoized and tabulated implementations.

## Run an example

Install a Java Development Kit (JDK), clone the repository, and work from its root. Many exercises expose a `main` method. For example:

```bash
javac Graph/DijkstraAlgorithm.java
java Graph.DijkstraAlgorithm
```

Read an exercise's package declaration and input assumptions before compiling it. This collection is not a single packaged application and does not have a unified test runner. The example path and main method were verified by source inspection; compilation was not executed.

## How to use the collection

Compare alternative implementations, work through sample inputs and add independent tests for boundary cases and complexity tradeoffs.
