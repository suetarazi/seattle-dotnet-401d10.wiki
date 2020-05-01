https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/graphs.html

* Graph = a non-linear data structure that can be looked at as a collection of vertices (or nodes) potentially connected by line segments named edges.

* Terminology:
1. Vertex - A vertex, also called a “node”, is a data object that can have zero or more adjacent vertices.
1. Edge - An edge is a connection between two nodes.
1. Neighbor - The neighbors of a node are its adjacent nodes, i.e., are connected via an edge.
1. Degree - The degree of a vertex is the number of edges connected to that vertex.

* Types:
* Undirected Graph = a graph where each edge is undirected or bi-directional. This means that the undirected graph does not move in any direction.
* Directed Graph (a.k.a. Digraph) = a graph where every edge is directed. i.e. has "direction" or arrows between nodes
* Complete graph = all nodes are connected to all other nodes.
* Connected graph = graph that has all of vertices/nodes have at least one edge
* Disconnected graph = a graph where some vertices may not have edges.
* Acyclic graph = a directed graph without cycles
* Cyclic graph = a graph that has cycles. (Cycle = a path of a positive length that starts and ends at the same vertex.)

* Graphs can be represented with matricies or lists
* Graphs can be traversed using breadth first (uses queues) or depth first (uses stacks) traversals
