# Introduction
**This note is written by Hard-To-Name (Email: leuchteintraum@gmail.com) and references to several online sources which are mentioned below.**

***

# Table of Contents
* [Single Source Shortest Path (SSSP) algorithms](#SSSP)
* [Minimum Spanning Tree (MST) algorithms](#MST)

***

<a name="SSSP"></a>
## Single Source Shortest Path (SSSP) algorithms

***

### 1. Dijkstra's algorithm

* **Time Complexity: O(|E| |decrease-key(Q)| + |V| |extract-min(Q)|)**  
(1) Naive: ```O(|E| + |V|^2)```  
(2) Binary Heap Implementation: ```O(|E|log|V| + |V|log|V|)```  
(3) Fibonacci Heap Implementation: ```O(|E| + |V|log|V|)```  
  
Explanation: Dijkstra's algorithm keeps extracting node that is closest to the source node. After each extraction, it updates the distances to the source node of all remaining nodes that are reachable from the extracted node.  

* **Restrictions**  
(1) No Negative Edges  
(2) No Cycles  
  
* **Pseudo-code (from Wikipedia)**  
```
 1  function Dijkstra(Graph, source):
 2
 3      create vertex set Q
 4
 5      for each vertex v in Graph:             // Initialization
 6          dist[v] ← INFINITY                  // Unknown distance from source to v
 7          prev[v] ← UNDEFINED                 // Previous node in optimal path from source
 8          add v to Q                          // All nodes initially in Q (unvisited nodes)
 9
10      dist[source] ← 0                        // Distance from source to source
11      
12      while Q is not empty:
13          u ← vertex in Q with min dist[u]    // Node with the least distance
14                                              // will be selected first
15          remove u from Q 
16          
17          for each neighbor v of u:           // where v is still in Q.
18              alt ← dist[u] + length(u, v)
19              if alt < dist[v]:               // A shorter path to v has been found
20                  dist[v] ← alt 
21                  prev[v] ← u 
22
23      return dist[], prev[]
```

* **Thoughts**  
(1) Dijkstra's algorithm can be viewed as a special variant of Bellman-Ford algorithm. Because it assumes all edges have positive weights, once a node is extracted, its distance to the source node should not decrease anymore. Thus Dijkstra's algorithm can remove unnecessary relaxations from Bellman-Ford algorithm.  
(2) Dijkstra's algorithm can be executed |V| times to find the shortest paths between every pair of nodes. When there are negative edges or cycles, Bellman-Ford Algorithm can be executed first to change all weights to positive, which leads to Johnson's algorithm.  
(3) Dijkstra's algorithm can also be changed to find top K shortest paths by keeping a fixed size priority queue of shortest distances of each node. To further optimize the time complexity, see Eppstein's algorithm.  

***

### 2. Bellman–Ford algorithm

* **Time Complexity: O(|V||E|)**  
Explanation: Every shortest path should contain no more than |V| nodes, thus finding shortest paths should take no more than |V| relaxations. Bellman-Ford algorithm iterates |V| times. For each iteration (also called relaxation), it goes through all edges in the graph. For each edge ```u -> v``` with weight```w```, it performs update ```dist[v] = min(dist[v], dist[u] + w)```.

* **Restrictions**  
No restrictions  

* **Pseudo-code (from Wikipedia)**
```
function BellmanFord(list vertices, list edges, vertex source)
   ::distance[],predecessor[]
   
   // This implementation takes in a graph, represented as
   // lists of vertices and edges, and fills two arrays
   // (distance and predecessor) about the shortest path
   // from the source to each vertex
   
   // Step 1: initialize graph
   for each vertex v in vertices:
       distance[v] := inf             // Initialize the distance to all vertices to infinity
       predecessor[v] := null         // And having a null predecessor
   
   distance[source] := 0              // The distance from the source to itself is, of course, zero
   
   // Step 2: relax edges repeatedly
   for i from 1 to size(vertices)-1:
       for each edge (u, v) with weight w in edges:
           if distance[u] + w < distance[v]:
               distance[v] := distance[u] + w
               predecessor[v] := u
   
   // Step 3: check for negative-weight cycles
   for each edge (u, v) with weight w in edges:
       if distance[u] + w < distance[v]:
           error "Graph contains a negative-weight cycle"
   
   return distance[], predecessor[]
```

* **Thoughts**  
(1) The update process of Bellman-Ford algorithm is similar to the transition formula of Dynamic Programming. And Bellman-Ford algorithm itself is like 2-Dimensional Dynamic Programming in which dp[i][j] denotes the shortest length of path that includes i vertices and terminates at vertex j.  
(2) There are several variants of Bellman-Ford algorithm to increase its speed, such as Shortest Path Faster Algorithm (SFPA). But all of them still have ```O(|V||E|)``` as their worst case complexity.  

***

Credit to:  
https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm  
https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm  
https://stackoverflow.com/questions/21065855/the-big-o-on-the-dijkstra-fibonacci-heap-solution  



<a name="MST"></a>
## Minimum Spanning Tree (MST) algorithms

***

### 1. Boruvka's algorithm

* **Time Complexity: O(|E|log|V|)**

### 2. Kruskal's algorithm

* **Time Complexity: O(|E|log|V|)**

### 3. Prim-Dijkstra-Jarnik algorithm

* **Time Complexity: O(|E|log|V|)**

***

Credit to:  
https://en.wikipedia.org/wiki/Borůvka%27s_algorithm  
https://en.wikipedia.org/wiki/Kruskal%27s_algorithm  
https://en.wikipedia.org/wiki/Prim%27s_algorithm  