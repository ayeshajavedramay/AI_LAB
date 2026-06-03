# Cybersecurity Attack Path Visualization System

## AI-Based Graph Search Algorithms Simulator

**Cybersecurity Attack Path Visualization System** is an Artificial Intelligence based graph search simulator that models a computer network as a weighted graph and demonstrates how different AI search algorithms can be used to discover, analyze, and visualize possible attack paths from an attacker node to a critical target system.

This project was developed as a Lab Mid Project for the Artificial Intelligence course.

---

## Project Overview

In cybersecurity, attackers often move through different systems in a network to reach sensitive assets such as databases, servers, or cloud resources. This project represents such a network as a graph, where:

* Nodes represent systems or network components
* Edges represent connections between systems
* Edge weights represent cost, risk, distance, or difficulty of movement
* Search algorithms are used to identify possible attack paths

The main goal of this project is to visually demonstrate how AI graph search techniques can help in understanding attack path discovery and decision-making in network security scenarios.

---

## Key Features

* Cybersecurity network represented as a weighted graph
* Visualization of network nodes and connections
* Implementation of multiple AI search algorithms
* Path discovery from attacker node to target database
* Cost calculation for weighted paths
* Node expansion tracking
* Execution time comparison
* Graphical representation of algorithm results
* Demonstration of local maxima problem in Hill Climbing
* Game tree based Minimax and Alpha-Beta Pruning visualization

---

## Algorithms Implemented

The following Artificial Intelligence algorithms are implemented in this project:

### 1. Breadth-First Search

Breadth-First Search explores the graph level by level. It is useful for finding the shortest path in terms of number of edges when all edges have equal cost.

In this project, BFS is used to show traversal order starting from the attacker node.

### 2. Depth-First Search

Depth-First Search explores one path deeply before backtracking. It is useful for exploring possible attack routes where depth-based traversal is required.

The DFS implementation finds a path from the attacker to the database and calculates total cost.

### 3. Uniform Cost Search

Uniform Cost Search explores paths based on the lowest cumulative cost. It is suitable for weighted graphs where the cheapest or most efficient path is required.

The UCS algorithm identifies the optimal lowest-cost path from the attacker to the target database.

### 4. A* Search Algorithm

A* Search combines actual path cost and heuristic estimation to guide the search toward the goal efficiently.

In this project, A* is used to visualize an intelligent attack path from the attacker node to the database.

### 5. Hill Climbing Algorithm

Hill Climbing selects the best neighboring node based on heuristic values. It is a greedy local search algorithm.

The project demonstrates both successful path discovery and the local maxima problem where Hill Climbing gets stuck before reaching the goal.

### 6. Minimax Algorithm

Minimax is implemented using a game tree to model attacker and defender decision-making.

It helps demonstrate how an optimal decision can be selected in adversarial environments.

### 7. Alpha-Beta Pruning

Alpha-Beta Pruning improves Minimax by eliminating unnecessary branches from the game tree.

The project shows how pruning reduces the number of explored paths while still producing the same optimal result.

---

## Network Model

The cybersecurity graph includes the following nodes:

* Attacker
* Firewall
* MailServer
* WebServer
* AdminPC
* BackupServer
* CloudNode
* Database

The target node is:

```text
Database
```

The starting node is:

```text
Attacker
```

Example weighted connections include:

```text
Attacker -> Firewall
Attacker -> MailServer
Firewall -> WebServer
Firewall -> AdminPC
MailServer -> WebServer
WebServer -> Database
CloudNode -> Database
AdminPC -> Database
```

---

## Sample Results

### BFS Traversal Order

```text
Attacker -> Firewall -> MailServer -> WebServer -> AdminPC -> BackupServer -> Database -> CloudNode
```

### DFS Result

```text
Path: Attacker -> Firewall -> AdminPC -> Database
Total Cost: 9
Nodes Expanded: 4
```

### UCS Result

```text
Path: Attacker -> Firewall -> WebServer -> Database
Total Cost: 6
Nodes Expanded: 5
```

### Hill Climbing Result

```text
Path: Attacker -> MailServer -> WebServer -> Database
Total Cost: 7
Nodes Expanded: 3
```

### Hill Climbing Local Maxima Case

```text
Final Path: Attacker -> MailServer
Result: Failed due to local maxima
```

### Minimax Result

```text
Optimal Value: 3
Best Path: Attacker -> Firewall -> Node3
```

### Alpha-Beta Pruning Result

```text
Result: 3
Pruned Edge: MailServer -> Node9
```

---

## Technologies Used

* Python
* Jupyter Notebook
* NetworkX
* Matplotlib
* Pandas
* Heap Queue
* Collections Deque
* Time Module

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/cybersecurity-attack-path-visualization.git
```

Move into the project folder:

```bash
cd cybersecurity-attack-path-visualization
```

Install the required libraries:

```bash
pip install networkx matplotlib pandas
```

---

## How to Run

Open the Jupyter Notebook:

```bash
jupyter notebook
```

Then run the notebook file:

```text
AI_Lab_Mids.ipynb
```

Run each cell step by step to view:

* Cybersecurity graph visualization
* BFS traversal
* DFS path discovery
* UCS optimal path
* A* path visualization
* Hill Climbing result
* Local maxima demonstration
* Minimax game tree
* Alpha-Beta Pruning output

---

## Project Structure

```text
Cybersecurity-Attack-Path-Visualization/
│
├── AI_Lab_Mids.ipynb
├── README.md
└── requirements.txt
```

Suggested `requirements.txt`:

```text
networkx
matplotlib
pandas
```

---

## Visual Output

The notebook generates multiple graph visualizations, including:

* Complete cybersecurity network graph
* BFS traversal graph
* DFS path visualization
* UCS optimal path visualization
* A* path visualization
* Hill Climbing path visualization
* Local maxima graph representation
* Minimax game tree
* Alpha-Beta Pruning tree with pruned edges

The visualizations make it easier to understand how each algorithm explores the network and selects a path.

---

## Learning Outcomes

This project helps in understanding:

* How cybersecurity problems can be modeled using graphs
* How AI search algorithms work in practical scenarios
* Difference between uninformed and informed search algorithms
* Cost-based path optimization using UCS
* Heuristic-based decision-making using A* and Hill Climbing
* Limitations of greedy search algorithms
* Decision-making in adversarial environments using Minimax
* Optimization using Alpha-Beta Pruning

---

## Academic Information

**Course Title:** Artificial Intelligence
**Course Code:** CSC 262
**Project Type:** Lab Mid Project
**Session:** Spring 2026
**Institution:** COMSATS University Islamabad, Abbottabad Campus

---

## Author

**Ayesha Javed Ramay**
Roll No: FA24-BCS-102
Department of Computer Science
COMSATS University Islamabad, Abbottabad Campus

---

## Future Improvements

The project can be improved further by adding:

* Interactive user input for start and goal nodes
* More complex cybersecurity network topology
* Real-time comparison table of all algorithms
* Web-based interface using HTML, CSS, and JavaScript
* Attack probability calculation
* Risk scoring for each node
* Exportable graph images
* Dashboard for algorithm performance analysis

---

## Conclusion

This project demonstrates how Artificial Intelligence search algorithms can be applied to cybersecurity attack path analysis. By representing a network as a graph, different algorithms can be used to explore possible routes, calculate path costs, identify optimal paths, and visualize decision-making behavior.

The project provides a strong practical understanding of graph search algorithms and their application in network security analysis.
