### code review:
* 10:13 am
* note CLEAR -old data doesn't flash in initially
* https://codesandbox.io/s/43x42nwmn7

### lab... watch video

### Graph  11:01 am w/ Vinico
* anything can be a graph -kind of
* only 2 rules:
  * O -nodes -not preferred word.   Vertex preferred term
  * Edge
#### in theory edge not specific
###  must have rules in order to code
#### Directed Edge -can only go from A to B
#### non-directed Edge go back and forth
#### weight -cost to travel from A to B
* most test questions not weighted...  adds significant complexity
* in reality could have multiple. ie. gas, time, traffic
#### B to B -self-loop.  in Seattle, move, still in Seattle  -more complicated so not likely in interview question
#### cycle: from A to C to D back to A:  complicated -present in interviews
* traversing can be complicated:  can infinite loop if not accounting for cycle.  (w analogy at 11:10)
* In-degree / Out-degree.  how many come in and how many out...
* (A*) -google maps
* island not connected to anything
#### Applications:
* Social Media
* Maps
* Networks
* Natural Language Processing
## Implementations
### Adjacency Matrix video at 11:20  set up table and log 
* 2D array example
### Complete -can go from any node to any node -in one step
### Connected -can go from any node to any node
### Adjacency List
* Hashmap + Linked List
*  most common
* A, B, C example: 11:28 key-value key = A - value = B, C  / key = B - value = B (if nondirected edge) key C has no value if directed edge from A to C
## How to search for values in a graph
* in a graph always given two nodes.  
  * start
  * end
* often trying to find a path -most optimal path
#### if no weight, breadth first search is the best way to go
#### if weight, Dijkstra's algorithim
### BST                      Queue    https://en.wikipedia.org/wiki/Breadth-first_search
### Dijkstra's algorithim    Priority Queue    https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm
### A*                       add guess();   -hueristic   https://en.wikipedia.org/wiki/A*_search_algorithm
#### examples:  seattle-javascript-401d19
* https://github.com/codefellows/seattle-javascript-401d19/tree/master/51-extra-graphs/src
* neighbor: can be reached in 1 step.  note diff between directed and non.  
* dfs goes on one path until it can't go any further.
#### reading bfs
* step 1: find the goal
* step 2: find result (start)
* priority queue - heap  -kind of a heap kin of a tree - 
* `let visitedNode = new Set();` -
* `if(visitedNode.has(neighbor.node){go for it....
### find island question. 12:09

