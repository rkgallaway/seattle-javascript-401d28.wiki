## Graphs
* [notes from Vinicio's lecture on Graphs](https://github.com/rkgallaway/seattle-javascript-401d28/wiki/class-34-notes:--Remote-CRUD,-Feb-07,-2019)
* [reading](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/graphs.html)
### Here is some common terminology used when working with Graphs:

* Vertex - A vertex, also called a “node”, is a data object that can have zero or more adjacent vertices.
* Edge - An edge is a connection between two nodes.
* Neighbor - The neighbors of a node are its adjacent nodes, i.e., are connected via an edge.
* Degree - The degree of a vertex is the number of edges connected to that vertex.
### types of graphs.  
* directd:  a --> b
* undirected: a--b
* complete: all vertixes and nodes have at least one edge
* connected: everything connected
* disconnected:  outliers a--b and c---d  or/and f
* acyclic:  a--b--c--a.  not directional
* cyclic:  a-->b-->c-->a.  directional
#### Adjacency Matrix:
* looks like a 2-D array chart (with fast and slow like salmon cookies)
#### Adjacency List:
* flow chart of sorts:  a -> b-> c -> d
### weighted graphs:
* edges have values
### Traversals:
#### Breadth First
* Here is what the algorithm breadth first traversal looks like:
  * Enqueue the declared start node into the Queue.
  * Create a loop that will run while the node still has nodes present.
  * Dequeue the first node from the queue
  * if the Dequeue‘d node has unvisited child nodes, mark the unvisited children as visited and re-insert them back into the queue.
#### Depth First
* The algorithm for a depth first traversal is as follows:
  * Push the root node into the stack
  * Start a while loop while the stack is not empty
  * Peek at the top node in the stack
  * If the top node has unvisited children, mark the top node as visited, and then Push any unvisited children back into the stack.
  * If the top node does not have any unvisited children, Pop that node off the stack
repeat until the stack is empty.