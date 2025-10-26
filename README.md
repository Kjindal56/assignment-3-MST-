DAA Assignment 3 — City Transportation Network Optimization (Minimum Spanning Tree) MST:

Student Name: Kartik Jindal
Course: Design and Analysis of Algorithms
Topic: Minimum Spanning Tree (Prim’s & Kruskal’s Algorithms)
Tool Used: IntelliJ IDEA + Maven
Repository: DAA-Assignment-3

🎯 Objective

The main aim of this assignment is to optimize a city’s transportation network by identifying the minimum-cost set of roads required to connect all districts efficiently — ensuring complete connectivity with the least total construction cost.

The city is represented as a weighted undirected graph, where:

Vertices (V) → city districts

Edges (E) → potential roads

Edge weights → construction costs

To achieve this, two classic graph algorithms — Prim’s and Kruskal’s — were implemented to compute the Minimum Spanning Tree (MST) and analyze their performance.

⚙️ Algorithms Overview
🧩 Prim’s Algorithm

Begins from a chosen vertex and gradually expands the MST by adding the lowest-weight edge that connects a new vertex.

Utilizes a min-heap (PriorityQueue) for fast edge selection.

Time Complexity: O(E log V)

Space Complexity: O(V + E)

🧮 Kruskal’s Algorithm

Sorts all edges in ascending order and adds them one by one to the MST if they don’t form a cycle.

Uses a Disjoint Set Union (Union–Find) structure to detect cycles efficiently.

Time Complexity: O(E log E)

Space Complexity: O(V + E)

📂 Input Data

Input graphs were loaded from src/main/resources/input/input.json
.

Graph ID	Vertices	Edges	Description
1	5	7	Medium-sized city network
2	4	5	Small city network
📊 Experimental Results

All computed results were stored in src/main/resources/output/output.json
.

Graph ID	Algorithm	MST Total Cost	Execution Time (ms)	Key Ops / Comparisons	Heap / Union Ops
1	Prim	16	0.725	7 comparisons, 7 key updates	14 heap ops
1	Kruskal	16	0.140	5 edge comparisons	23 finds, 4 unions
2	Prim	6	0.015	5 comparisons, 5 key updates	10 heap ops
2	Kruskal	6	0.010	3 edge comparisons	16 finds, 3 unions

✅ Both algorithms generated identical MST costs, confirming their correctness.
The edge structures differ slightly, which is expected since both algorithms follow different selection orders.

🧠 Comparison & Insights
Criterion	Prim’s Algorithm	Kruskal’s Algorithm
Approach	Grows MST from one vertex	Adds smallest edges avoiding cycles
Data Structure	Priority Queue (Min-Heap)	Disjoint Set (Union-Find)
Best For	Dense Graphs	Sparse Graphs
Time Complexity	O(E log V)	O(E log E)
Implementation	Slightly complex (heap updates)	Simple (sorting + union–find)
Observed Performance	Slightly slower on smaller graphs	Faster on small/sparse graphs

Key Takeaways:

Kruskal’s algorithm was faster on smaller graphs due to simple sorting.

Prim’s algorithm becomes more efficient on larger or denser graphs because of heap optimization.

🧾 Conclusion

Both Prim’s and Kruskal’s algorithms correctly computed the MST with identical total costs.

Kruskal’s algorithm performed slightly better for the given small datasets.

Prim’s algorithm scales better with dense graphs.

Overall, this project highlights the balance between heap-based and union–find-based optimizations in graph algorithms.

🧪 Testing Summary

Correctness Checks:

MST total cost matched across both algorithms.

Number of MST edges = V − 1 (no cycles).

Full connectivity verified.

Performance Checks:

Execution time recorded in milliseconds.

Operation counts tracked (comparisons, unions, key updates).

🧰 Tools & Technologies

Language: Java 17

IDE: IntelliJ IDEA

Build Tool: Apache Maven

Libraries: Gson (JSON parsing), JUnit (testing)

 Project Structure: 

DAA-Assignment3/
├── pom.xml
├── README.md
├── src/
│   ├── main/
│   │   ├── java/edu/kartik/daa/
│   │   │   ├── DisjointSet.java
│   │   │   ├── Edge.java
│   │   │   ├── Graph.java
│   │   │   ├── GraphLoader.java
│   │   │   ├── KruskalMST.java
│   │   │   ├── PrimMST.java
│   │   │   └── MainRunner.java
│   └── resources/
│       ├── input/input.json
│       ├── output/output.json
│       └── output/results_summary.csv
└── target/

---

## How to Run

bash 
# Compile
mvn -q clean compile

# Run the program
mvn -q exec:java -Dexec.mainClass="edu.kartik.daa.MainRunner"


