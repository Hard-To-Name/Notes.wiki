# Introduction
**This note is written by Hard-To-Name (Email: leuchteintraum@gmail.com) and references to several online sources which are mentioned below. Inspired by Wikibook _Graph Algorithms_ by David Eppstein.**

***

# Table of Contents
* [Basic Search algorithms (BFS, DFS)](#BasicSearch)
* [Topological Sorting](#TopoSort)
* [Single Source Shortest Path (SSSP) algorithms](#SSSP)
* [Minimum Spanning Tree (MST) algorithms](#MST)
* [Eulerian Path, Cycle/Circuit, Graph](#Eulerian)
* [Travelling Salesperson Problem (TSP)](#TSP)
* [Widest Path Problem (Maximum Flow, Minimum Cut, Bipartite Maximum Matching)](#WidestPath)
* [Stream Order (River Networks, Register Allocation, Hierarchical System)](#StreamOrder)
* [Graph Coloring, Clique Problem, Maximum Independent Set Problem (Perfect Graph, Chordal Graph, Interval Graph)](#GraphColoring)
* [Social Networks (Sparsity, Small World Property, Power Laws)](#SocialNetworks)
* [Planar Graph (Duality, Bipartiteness, Planarity Testing)](#Planar)

***

<a name="BasicSearch"></a>
## Basic Search algorithms (BFS, DFS)

***

<a name="BFS"></a>
### 1. Breadth-first search (BFS)

* **Time Complexity: O(|V| + |E|)**  

* **Pseudocode (from Emory)**
```
Set all nodes to "not visited";

q = new Queue();

q.enqueue(initial node);

while ( q ≠ empty ) do
{
    x = q.dequeue();

    if ( x has not been visited )
    {
         visited[x] = true;         // Visit node x !

         for ( every edge (x, y)  /* we are using all edges ! */ )    
             if ( y has not been visited )   
	         q.enqueue(y);       // Use the edge (x,y) !!!
    }
}
```

* **Thoughts**  
(1) Breadth-first search is guaranteed to get optimal result, comparing to Depth-first search.  
(2) Breadth-first search consumes more memory than Depth-first search, in that Depth-first search only remembers one branch at a time.  
(3) Breadth-first search can be combined with Depth-first search to get Iterative Deepening Search, which secures optimization as well as reduces memory usage.  

***

<a name="DFS"></a>
### 2. Depth-first search (DFS)

* **Time Complexity: O(|V| + |E|)**  

* **Pseudo-code (from Emory)**
```
Set all nodes to "not visited";

s = new Stack();    ******* Change to use a stack

s.push(initial node);    ***** Push() stores a value in a stack

while ( s ≠ empty ) do
{
    x = s.pop();         ****** Pop() remove a value from the stack

    if ( x has not been visited )
    {
        visited[x] = true;         // Visit node x !

        for ( every edge (x, y)  /* we are using all edges ! */ )    
            if ( y has not been visited )   
	        s.push(y);       ***** Use push() !
    }
}
```

* **Thoughts**  
(1) Depth-first search is NOT guaranteed to get optimal result, because it can get stuck in loops (may set an extra list to keep track of visited nodes).  
(2) Depth-first search consumes less memory than Breadth-first search, because it only remembers one branch at a time while Breadth-first search remembers all branches until reaching the result.  
(3) Depth-first search can be combined with Breadth-first search to get Iterative Deepening Search, which secures optimization as well as reduces memory usage.  

***
Credit to:  
https://en.wikipedia.org/wiki/Breadth-first_search
http://www.mathcs.emory.edu/~cheung/Courses/171/Syllabus/11-Graph/bfs.html  
https://en.wikipedia.org/wiki/Depth-first_search
http://www.mathcs.emory.edu/~cheung/Courses/171/Syllabus/11-Graph/dfs.html  
***



<a name="TopoSort"></a>
## Topological Sorting

***

### 1. Kahn's algorithm

***

### 2. Depth-first search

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
function Dijkstra(Graph, source):

    create vertex set Q

    for each vertex v in Graph:             // Initialization
        dist[v] ← INFINITY                  // Unknown distance from source to v
        prev[v] ← UNDEFINED                 // Previous node in optimal path from source
        add v to Q                          // All nodes initially in Q (unvisited nodes)

    dist[source] ← 0                        // Distance from source to source

    while Q is not empty:
        u ← vertex in Q with min dist[u]    // Node with the least distance
                                            // will be selected first
        remove u from Q 
          
        for each neighbor v of u:           // where v is still in Q.
            alt ← dist[u] + length(u, v)
            if alt < dist[v]:               // A shorter path to v has been found
                dist[v] ← alt 
                prev[v] ← u 

    return dist[], prev[]
```

* **Thoughts**  
(1) Dijkstra's algorithm can be viewed as a special variant of Bellman-Ford algorithm. Because it assumes all edges have positive weights, once a node is extracted, its distance to the source node should not decrease anymore. Thus Dijkstra's algorithm can remove unnecessary relaxations from Bellman-Ford algorithm.  
(2) Dijkstra's algorithm is similar to A* algorithm except that A* considers heuristics in order to restrict the expansion of nodes and to reach the goal earlier.  
(3) Dijkstra's algorithm can be executed |V| times to find the shortest paths between every pair of nodes. When there are negative edges or cycles, Bellman-Ford Algorithm can be executed first to adjust all weights to be positive, which leads to [Johnson's algorithm](#Johnson).  
(4) Dijkstra's algorithm can also be changed to find top K shortest paths by keeping a fixed size priority queue of shortest distances of each node. To further optimize the time complexity, see Eppstein's algorithm.  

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

<a name="Johnson"></a>
### 3. Johnson's algorithm

* **Time Complexity: O(|V|^2 log|V| + |V||E|)**  
Explanation: Johnson's algorithm first executes Bellman-Ford algorithm. Then it updates the weights of all edges by [new weight of edge A->B] = [old weight of edge A->B] + dist[A] - dist[B]. After the update process, it executes Dijkstra's algorithm |V| times to find the shortest paths between every pair of vertices.  

* **Restrictions**  
No Restrictions

* **Pseudo-code (from brilliant.org)**
```
Johnson(G)

    create G` where G`.V = G.V + {s},
        G`.E = G.E + ((s, u) for u in G.V), and 
        weight(s, u) = 0 for u in G.V

    if Bellman-Ford(s) == False
        return "The input graph has a negative weight cycle"
    else:
        for vertex v in G`.V:
            h(v) = distance(s, v) computed by Bellman-Ford
        for edge (u, v) in G`.E:
            weight`(u, v) = weight(u, v) + h(u) - h(v)

    D = new matrix of distances initialized to infinity
    for vertex u in G.V:
        run Dijkstra(G, weight`, u) to compute distance`(u, v) for all v in G.V
        for each vertex v in G.V:
            D_(u, v) = distance`(u, v) + h(v) - h(u)
    return D
```

***

Credit to:  
https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm  
https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm  
https://stackoverflow.com/questions/21065855/the-big-o-on-the-dijkstra-fibonacci-heap-solution  
https://brilliant.org/wiki/johnsons-algorithm

***



<a name="MST"></a>
## Minimum Spanning Tree (MST) algorithms

***

<a name="Boruvka"></a>
### 1. Boruvka's algorithm

* **Time Complexity: O(|E|log|V|)**  
Explanation: At beginning Boruvka's algorithm initializes a set in which every node itself is a "minimum spanning tree". While the set has more than one element (or "minimum spanning tree"), each element finds the edge that has the cheapest weight and connects to a different element, then the two elements merge to one. For each iteration, the number of elements is thus guaranteed to decrease at least by half.  

* **Restrictions**  
(1) Graph is Connected (can be eliminated)

* **Pseudo-code (from Wikipedia)**
```
 Input: A graph G whose edges have distinct weights
 Initialize a forest F to be a set of one-vertex trees, one for each vertex of the graph.

 While F has more than one component:
     Find the connected components of F and label each vertex of G by its component
     Initialize the cheapest edge for each component to "None"
     For each edge uv of G:
         If u and v have different component labels:
             If uv is cheaper than the cheapest edge for the component of u:
                 Set uv as the cheapest edge for the component of u
             If uv is cheaper than the cheapest edge for the component of v:
                 Set uv as the cheapest edge for the component of v
     For each component whose cheapest edge is not "None":
         Add its cheapest edge to F

Output: F is the minimum spanning forest of G.
```

* **Thoughts**  
(1) Boruvka's algorithm implements Union-Find (also called Disjoint-Set) data structure. Thus, both can be optimized by reducing ```O(log|V|)``` to ```O(α(|V|))``` in which α() is inverse Ackermann function.  
(2) Restriction of connected graph can be eliminated by modifying the code (e.g. to break when no edge are found by all elements).  

<a name="Kruskal"></a>
### 2. Kruskal's algorithm

* **Time Complexity: O(|E|log|V|)**  
Explanation: At beginning Kruskal's algorithm sorts all edges by weights from cheapest to the most expensive. Then it iterates through the sorted array of edges. For each iteration, if the edge can connect two vertices from different group, then add the edge to minimum spanning tree.  

* **Restrictions**  
No Restrictions  

* **Pseudo-code (from Wikipedia)**
```
KRUSKAL(G):
    A = ∅
    foreach v ∈ G.V:
        MAKE-SET(v)
    foreach (u, v) in G.E ordered by weight(u, v), increasing:
        if FIND-SET(u) ≠ FIND-SET(v):
            A = A ∪ {(u, v)}
            UNION(u, v)
    return A
```

* **Thoughts**  
(1) Based on Union-Find data structure, Kruskal's algorithm can be optimized to ```O(|E|α(|V|))``` as well (see [Boruvka's algorithm](#Boruvka)).  
(2) Kruskal's algorithm have many things in common with Boruvka's algorithm. The only difference is that Kruskal's algorithm iterates over edges, whereas Boruvka's algorithm iterates over groups of vertices.  

### 3. Prim-Dijkstra-Jarnik algorithm (shown as Prim's algorithm below)

* **Time Complexity: O(|E| |decrease-key(Q)| + |V| |extract-min(Q)|)**  
(1) Adjacency Matrix Implementation: ```O(|E| + |V|^2)```  
(2) Adjacency List & Binary Heap Implementation: ```O(|E|log|V| + |V|log|V|)```  
(3) Adjacency List & Fibonacci Heap Implementation: ```O(|E| + |V|log|V|)```  
Explanation: Time complexity is similar to Dijkstra's algorithm because the logic is pretty much the same. Prim's algorithm starts with a tree containing one arbitrary node. Until the tree contains all vertices, it keeps finding the cheapest edge that reaches the remaining nodes, then includes the edge and the new node in the tree.  

* **Restrictions**  
(1) Graph is Connected  

* **Pseudo-code (from Wikipedia)**
```
Associate with each vertex v of the graph a number C[v] (the cheapest cost of a connection 
to v) and an edge E[v] (the edge providing that cheapest connection). To initialize these 
values, set all values of C[v] to +∞ (or to any number larger than the maximum edge weight) 
and set each E[v] to a special flag value indicating that there is no edge connecting v to 
earlier vertices.

Initialize an empty forest F and a set Q of vertices that have not yet been included in F 
(initially, all vertices). Repeat the following steps until Q is empty:

    Find and remove a vertex v from Q having the minimum possible value of C[v]

    Add v to F and, if E[v] is not the special flag value, also add E[v] to F

    Loop over the edges vw connecting v to other vertices w. For each such edge, if w 
    still belongs to Q and vw has smaller weight than C[w], perform the following steps:

        Set C[w] to the cost of edge vw

        Set E[w] to point to edge vw

Return F
```

* **Thoughts**  
(1) Prim-Dijkstra-Jarnik algorithm inherits the thought of Dijkstra's algorithm and is the same as Uniform Cost Search (UCS).  
(2) If the graph is dense, then adjacency matrix can be considered; otherwise, use adjacency list.  
(3) Prim's algorithm has the limitation of connected graph comparing to [Boruvka's algorithm](#Boruvka) and [Kruskal's algorithm](#Kruskal) mentioned above. Yet Prim's algorithm can reach linear time when applying to sufficiently dense graphs. Base on Union-Find data structure, all three MST algorithms share very similar traits.

***

Credit to:  
https://en.wikipedia.org/wiki/Borůvka%27s_algorithm  
https://en.wikipedia.org/wiki/Disjoint-set_data_structure  
https://en.wikipedia.org/wiki/Kruskal%27s_algorithm  
https://en.wikipedia.org/wiki/Prim%27s_algorithm  

***



<a name="Eulerian"></a>
## Eulerian Path, Cycle/Circuit, Graph

* **Definition**  
<1> Eulerian Path is a trail in a finite graph which visits every edge exactly once.  
<2> Eulerian Cycle/Circuit is an Eulerian Path that starts and ends at the same vertex.  

***

### 1. Problem

#### Euler Tour

* **Definition**  
Find a cycle that uses each edge exactly once.  

* **Problem Type**  
Polynomial, Easy  


#### Chinese Postman Tour

* **Definition**  
Find the shortest cycle that visits every edge of an (connected) undirected graph.  

* **Problem Type**  
Polynomial, More Complicated  

#### Hamiltonian Cycle

* **Definition**  
Find a cycle in an undirected or directed graph that visits each vertex exactly once.  

* **Problem Type**  
NP Complete  

#### Traveling Salesperson Tour

* **Definition**  
Find the shortest cycle in an undirected or directed graph that visits each vertex exactly once.  

* **Problem Type**  
NP Complete  

***

### 2. Algorithm

#### Fleury's algorithm

* **Time Complexity: O(|E|^2)**  
Explanation: Fleury's algorithm first picks an arbitrary vertex as current node (vertices of odd degree are of prior choice). Until every edge is selected, it repeatedly selects an edge that will not disconnect the graph, then moves current node forward. Determining if the removal of edge disconnects the graph normally takes ```O(|E|)```.  

* **Restriction**  
No restriction but significantly slower than Hierholzer's algorithm.  

#### Hierholzer's algorithm

* **Time Complexity: O(|E|)**  
Explanation: Hierholzer's algorithm first picks an arbitrary vertex as current node. Until an Euler Cycle is formed (e.g. every edge is visited), it repeatedly expands an unvisited edge and moves current node forward.  

* **Restriction**  
(1) All nodes are even degree (assume there is an Euler cycle)  
(2) Cannot find Euler Path that is not an Euler Cycle, comparing to Fleury's algorithm.  

***

Credit to:  
https://en.wikipedia.org/wiki/Eulerian_path  
https://en.wikipedia.org/wiki/Hamiltonian_path  

***



<a name="TSP"></a>
## Travelling Salesperson Problem (TSP)

* **Definition**  
<1> Travelling Salesperson Problem aims to find the shortest route that visits every node in the graph.  
<2> Travelling Salesperson Problem is the same as finding the shortest Hamiltonian cycle.  

***

### 1. Exact algorithms

**(1) Brute-force search**  

* Time Complexity: ```O(|V|!)```  
Explanation: Brute-force search simply tries all permutations of vertices in order to get the shortest path.  

**(2) Held–Karp algorithm**  

* Time Complexity: ```O(|V|^2 2^|V|)```  
Explanation: Held-Karp algorithm implements Dynamic Programming thoughts. It keeps a set of length ```O(2^|V|)``` to store the shortest path of all combinations of vertices. Then it updates the shortest path of each combination in the order of increasing sizes (e.g. combination that contains 1 vertex, combination that contains 2 vertices, ...) by the formula path_length[set[v]] = min(path_length[set[v]], path_length[set[u]] + the_shortest_edge_from_u_to_v). The update process of each combinition takes ```O(|V|^2)``` time, because there are ```O(|V|)``` predecessor sets which contains 1 element less than set[v] that can lead to set[v] and each predecessor set need ```O(|V|)``` time to find the shortest edge.  

***

### 2. Approximation algorithms

* **Definition**  
<1> Approximation algorithms find sub-optimal solutions for TSP problems (especially large ones) in a reasonable amount of time (e.g. polynomial time complexity).  
<2> The performance of approximation algorithms is usually measured by both time complexity and approximation ratio.  
<3> Approximation ratio/factor = [quality of approximation algorithm] / [quality of optimal solution] in the worst case.  
<4> Quality is usually measured by the length of the route found.  
<5> The goal is to make approximation ratio close to 1.

**(1) Nearest Neighbor algorithm (also called Greedy algorithm)**  

* Time Complexity: ```O(|V|^2)```; Approximation Ratio: ```Θ(log|V|)``` (can be the worst for special cases)  
Explanation: Nearest Neighbor algorithm first picks an arbitrary vertex as current node. Until reaching the initial node, it repeatedly expands the cheapest edge and moves current node forward.  

**(2) Double Minimum Spanning Tree algorithm**  

* Time Complexity: ```O(|V|^2 α(|V|))```; Approximation Ratio: ```At most 2 times than the optimal solution```  
Explanation: Double Minimum Spanning Tree algorithm first finds a Minimum Spanning Tree and doubles the paths. Then it finds an Euler Cycle in the result paths and performs short-cutting (```O(|V|^3)```, e.g. for every node remove all but one of its occurrences in the Eulerian trail).  

**(3) Christofides algorithm**  

* Time Complexity: ```O(|V|^3)``` (PQ-tree Implementation); Approximation Ratio: ```At most 1.5 times than the optimal solution```  
Explanation: Christofides algorithm first finds the Minimum Spanning Tree in the graph. Second, it forms a sub-graph with all vertices of odd degree (the number of odd-degree vertices is even because of handshaking lemma), finds minimum weight paths between pairs of odd-degree vertices (```O(|V|^3)```), and combines the paths with the original MST to form a new graph. Third, it finds an Euler Cycle in the new graph and performs short-cutting (```O(|V|^3)```, e.g. for every node remove all but one of its occurrences in the Eulerian trail).  

* Pseudo-code (from Wikipedia)
```
Create a minimum spanning tree T of G.

Let O be the set of vertices with odd degree in T. By the handshaking lemma, 
O has an even number of vertices.

Find a minimum-weight perfect matching M in the induced subgraph given by 
the vertices from O.

Combine the edges of M and T to form a connected multigraph H in which each 
vertex has even degree.

Form an Eulerian circuit in H.

Make the circuit found in previous step into a Hamiltonian circuit by 
skipping repeated vertices (shortcutting).
```
[A Beautiful Visualization and Explanation](http://www.cs.princeton.edu/~wayne/cs423/lectures/approx-alg-4up.pdf)

***

Credit to:  
https://en.wikipedia.org/wiki/Travelling_salesman_problem  
https://en.wikipedia.org/wiki/Christofides_algorithm  
https://cse442-17f.github.io/Traveling-Salesman-Algorithms  
https://en.wikipedia.org/wiki/Hamiltonian_path_problem
http://www.cs.princeton.edu/~wayne/cs423/lectures/approx-alg-4up.pdf  
https://pubsonline.informs.org/doi/pdf/10.1287/moor.24.1.262

***

<a name="WidestPath"></a>
## Widest Path Problem (Maximum Flow, Minimum Cut, Bipartite Maximum Matching)

* **Definition**  
<1> Widest Path Problem is the problem of finding a path between two designated vertices in a weighted graph, maximizing the weight of the minimum-weight edge in the path.  
<2> Widest Path Problem can be solved by finding Maximum Spanning Tree in undirected graphs but not directed graphs.   
<3> Famous cases include [Baseball Elimination](http://www.cs.princeton.edu/courses/archive/spr03/cs226/assignments/baseball.html), [Stable Marriage](https://en.wikipedia.org/wiki/Stable_marriage_problem)  

***

<a name="MaximumFlowProblem"></a>
### 1. Maximum Flow Problem

#### Definition  
<1> Maximum Flow Problem is the problem of finding a feasible flow through a single-source, single-sink flow network that is maximum (imagine each edge is a pipe which has a fixed capability, with source node releasing water, and sink node receiving water; try to route as much flow as possible from source node to sink node).

#### Property
(1) Capacity constraints: ```flow(u, v) <= capacity(u, v)```  
(2) Skew symmetry: ```flow(u, v) = -flow(v, u)```  
(3) Flow conservation: for every node ```u``` in flow network except source node ```s``` and sink node ```t```, the total flow from it to all its neighbors is **0**  

#### Theorem & Lemma
***Integral flow theorem:*** If each edge in a flow network has integral capacity, then there exists an integral maximal flow.  
***Max-flow min-cut theorem:*** In a flow network, the maximum amount of flow passing from the source to the sink is equal to the total weight of the edges in the minimum cut.  

#### Algorithm

#### (1) Ford–Fulkerson algorithm (also called Augmenting Path algorithm)

* **Time Complexity: O(Ef) (where f is the maximum flow)**  
    Explanation: Ford-Fulkerson algorithm implements [Depth-first Search](#DFS). While there is a path from s to t with the remaining capacity of all nodes along the path greater than 0, it updates the flow at each node by adding the minimum capacity along the path. In the worst case the flow at t increases 1 by each update (```O(f)```), which has the time complexity of ```O(E)```.  
  
* **Pseudocode (from Wikipedia)**  
```
Algorithm Ford-Fulkerson

    Input: Given a Network F = (V, E) with flow capacity c, a source node s, and a sink node t
    Output: Compute a flow f from s to t of maximum value

    f(u, v) <- 0 for all edges (u, v)
    While there is a path p from s to t in G, such that cost(u, v) > 0 for all edges
        Find cost(p) = min{cost(u, v) : all (u, v) in p}
        For each edge (u, v) in p
            f(u, v) <- f(u, v) + cost(p)  // Send flow along the path
            f(v, u) <- f(v, u) - cost(p)  // The flow might be returned later
    return total flow at t
```

* **Thoughts**  
When change Depth-first Search to Breadth-first Search, Ford–Fulkerson algorithm can be transformed to Edmonds-Karp algorithm, in which the searching order is defined.  

##### (2) Edmonds–Karp algorithm  

***

### 2. Minimum Cut Problem

#### Definition
<1> Minimum Flow Problem is the problem of finding the cheapest possible way to send a certain amount of flow from source node s to sink node t with each edge assigned a cost of sending flow (proportional to the amount).

#### Property
(1) Capacity constraints: ```flow(u, v) <= capacity(u, v)```  
(2) Skew symmetry: ```flow(u, v) = -flow(v, u)```  
(3) Flow conservation: for every node ```u``` in flow network except source node ```s``` and sink node ```t```, the total flow from it to its neighbors is **0**  
(4) Requirement: Amount of flow ```d``` need to be sent from source node ```s``` to sink node ```t```  

#### Algorithm
(1) (Minimum mean) Cycle canceling  
(2) Successive shortest path and capacity scaling  
(3) Network simplex algorithm  

***

### 3. Bipartite Maximum Matching Problem

#### Definition
<1> Bipartite Maximum Matching Problem includes Maximum Cardinality Matching Problem and Stable Matching Problem.  
<2> Maximum Cardinality Matching Problem is the problem of maximizing the number of edges selected in a graph such that no two edges share the same node.  
<3> Stable Matching Problem is the problem of finding a stable matching between two equally sized sets of elements given an ordering of preferences for each element. (stable: there does not exist any match (A, B) and (C, D) such that A prefers C more and C also prefers A more).  
<4> Bipartite Maximum Matching Problem is a special case of [Maximum Flow Problem](#MaximumFlowProblem) in which the capacity of all edges is set to 1. The goal is to find a maximum matching that contains as many edges as possible.  
<5> **Vertex Cover**: set of vertices that touches all edges.  
<6> **Minimum Vertex Cover**: the vertex cover with minimum number of vertices.  
<7> **Independent Set**: set of vertices in which each vertex does not touch the rest of the vertices in the set.  
<8> **Maximum Independent Set**: the independent set with maximum number of vertices.  

#### Property
(1) The capacity of all edges is 1  
(2) If there is a matching of k edges, there is a flow f of value k (vice versa)  
(3) Create source node and sink node artificially that connect two partitions which contain all nodes  
(4) For every graph, Maximum Independent Set complements Minimum Vertex Cover.  
    e.g.#(Vertices in maximum matching) = N - #(Vertices in minimum vertex cover)  
(5) In bipartite graphs, #(Vertices in maximum matching) = #(Vertices in minimum vertex cover)  
(6) #(Edges in maximum match) <= #(Vertices in minimum vertex cover) <= 2 * #(Edges in maximum match)  

#### Algorithm

#### (1) Hopcroft–Karp algorithm (for Maximum Cardinality Matching)

* **Time Complexity: O(M * sqrt(N))**  
Explanation: Suppose the bipartite graph is composed of set ```U``` and set ```V```. Until there is no augmenting paths regarding current matchings: Hopcroft–Karp algorithm first iterates through every node in set ```U``` and pick a choice for each of them (skip if there is no choice), then it grows trees rooted at every unmatched node in set ```U``` by [breadth-first search](#BFS) until the trees reaches all unmatched nodes in set ```V```, finally it uses [depth-first search](#DFS) to find paths from the roots (free nodes in set ```U```) to free nodes in set ```V``` (leaf nodes) and for each founded path replace original matchings existing along the path by all matchings along the path starting from the root.  

* **Pseudocode (from Wikipedia)**  
```
Input: Bipartite graph G(U ∪ V, E)
Output: Set of matchings M ⊆ E
Set M to empty
repeat
    // P is an augmenting path regarding M
    Set P to maximal set of vertex-disjoint shortest augmenting paths
    Set M to the symmetric difference of M and P
until P is empty
```

#### (2) Gale-Shapley algorithm / Deferred Acceptance algorithm (for Stable Matching/Marriage)  

* **Time Complexity: O(N^2)**  
Explanation: Gale-Shapley algorithm continuously selects a free man and makes him send match requests to woman one by one in the order of his preference until his being accepted. From the perspective of a woman, she accepts a request only if she is currently free or she prefers the man who sends the request to her current match. For every pair of man and woman, there is at most one request sent between them, thus the worst time complexity is equal to the maximum number of edges (fully connected), which is ```O(N^2)```.

* **Pseudocode (from Wikipedia)**  
```
function stableMatching {
    Initialize all m ∈ M and w ∈ W to free
    while ∃ free man m who still has a woman w to propose to {
       w = first woman on m’s list to whom m has not yet proposed
       if w is free
         (m, w) become engaged
       else some pair (m', w) already exists
         if w prefers m to m'
            m' becomes free
           (m, w) become engaged 
         else
           (m', w) remain engaged
    }
}
```

#### Thoughts
(1) **2-SAT Problem** is a restricted Bipartite Maximum Matching Problem: Bipartite Maximum Matching Problem specifies edges (which pair of nodes can be connected); while 2-SAT Problem specifies constraints (which pair of nodes can NOT be connected). Add 2-SAT Problem only allows matches between two sets (not inside).  
(2) **Stable Matching Problem** (e.g. stable marriage) is a kind of Bipartite Maximum Matching Problem: Stable Matching Problem has edges with weights whose values are not restricted to 1, and was given all nodes can be matched.  
(3) **Baseball Elimination Problem** is another variant of Bipartite Maximum Matching Problem: Baseball Elimination Problem focuses on saturating all edges from start node (note that it is different from matching all nodes), instead of merely maximizing the total flow.  
(4) All of these problems can be reduced to [Maximum Flow Problem](#MaximumFlowProblem).  
(5) The relationship between Maximum Independent Set and Minimum Vertex Cover is similar to the relationship between Maximum Flow and Minimum Cut.  

***

Credit to:  
https://en.wikipedia.org/wiki/Widest_path_problem  
https://en.wikipedia.org/wiki/Maximum_flow_problem  
https://en.wikipedia.org/wiki/Minimum-cost_flow_problem  
https://en.wikipedia.org/wiki/Stable_marriage_problem  
http://www.cs.princeton.edu/courses/archive/spr03/cs226/assignments/baseball.html  
http://www.cs.princeton.edu/courses/archive/spr04/cos226/lectures/maxflow.4up.pdf  
https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/matching.pdf  
https://en.wikipedia.org/wiki/Stable_marriage_problem#Solution  

***

<a name="StreamOrder"></a>
## Stream Order (River Networks, Register Allocation, Hierarchical System)

* **Definition**  

***

### 1. Application

#### River Networks

#### Register Allocation

#### Hierarchical System

***

### 2. Division

#### Classic stream order

#### Strahler stream order

#### Shreve stream order

***

Credit to:  
https://en.wikipedia.org/wiki/Stream_order  

***

<a name="GraphColoring"></a>
## Graph Coloring, Clique Problem, Maximum Independent Set Problem (Perfect Graph, Chordal Graph, Interval Graph)

***

### 1. Problem

#### Graph Coloring

* **Definition**  
***Graph Coloring*** is the computational problem of finding a way of coloring the vertices of a graph such that no two adjacent vertices are of the same color.

#### Clique Problem

* **Definition**  
***Clique Problem*** is the computational problem of finding cliques (subsets of vertices, all adjacent to each other, also called complete subgraphs) in a graph.  
***Maximal Clique Problem*** aims to find cliques that cannot be enlarged.  
***Maximum Clique Problem*** aims to find a clique with the largest possible number of vertices.  

#### Maximum Independent Set Problem

* **Definition**  
***Maximum Independent Set Problem*** is the computational problem of finding an independent set of largest possible size in a graph.

* **Thoughts**  
(1) Finding the maximum independent set in the original graph is the same as finding the maximum clique in the complementary graph, which is NP-Complete in normal graph, polynomial in perfect graph, and linear in chordal graph.  

***

### 2. Relevant Concepts

#### Perfect Graph

* **Definition**  
***Perfect Graph*** is a graph such that neither itself nor its complement contains an induced cycle of odd length 5 or more.  
 the chromatic number of every induced subgraph equals the size of the largest clique of that subgraph.  
***Chromatic Number*** is the smallest number of colors needed to color the vertices of so that no two adjacent vertices share the same color.  
***Clique*** is a subset of vertices, all adjacent to each other, also called complete subgraph.  
***Induced Path*** is a sequence of vertices in a graph such that  
(1) each two adjacent vertices in the sequence are connected by an edge in the graph  
(2) each two nonadjacent vertices in the sequence are NOT connected by any edge in the graph  
***Induced Cycle*** is a cycle that is an induced subgraph, also called chordless cycles.
  
* **Property**  
(1) For interval graphs, bipartite graphs, and complements of bipartite graphs, a graph is perfect if and only if the chromatic number is equal to the size of the maximum clique.  

#### Chordal Graph (also called Rigid Circuit Graph or Triangulated Graph)

* **Definition**  
***Chordal Graph*** is a graph in which all cycles of four or more vertices have a chord.  
***Chord*** is an edge that is not part of the cycle but connects two vertices of the cycle.  
  
* **Property**  
(1) Chordal Graph is a subset of Perfect Graph  

#### Interval Graph

* **Definition**  
***Interval Graph*** is the intersection graph of a family of intervals on the real line. It has one vertex for each interval in the family, and an edge between vertices whose intervals intersect.  
  
* **Property**  
(1) Interval Graph is a subset of Chordal Graph  

<a name="Turan"></a>
#### Turán Graph (also called Moon–Moser Graph)

* **Definition**  
***Turán Graph*** is a complete multipartite graph formed by partitioning a set of ```n``` vertices into ```r``` subsets, with sizes as equal as possible, and connecting two vertices by an edge if and only if they belong to different subsets.  
  
* **Property**  
(1) Turán Graph has the maximum possible number of edges among all ```(r + 1)```-clique-free graphs with ```n``` vertices.  
(2) Turán graph is also the only ```(r + 1)```-clique-free graph of order ```n``` in which every subset of αn vertices spans at least ```[(r-1)/2r] * (2α - 1)n^2``` edges.  
(3) The Erdős–Stone theorem extends Turán's theorem by bounding the number of edges in a graph that does not have a fixed Turán graph as a subgraph.  
(4) The Turán graph ```T(n, ceiling(n/3))``` has ```3^a2^b``` maximal cliques, where ```3a + 2b = n``` and ```b ≤ 2``` (each maximal clique is formed by choosing one vertex from each partition subset), which is the largest number of maximal cliques possible among all ```n```-vertex graphs.  

***

### 3. Algorithm

#### Bron–Kerbosch algorithm (for finding Maximal Cliques)

* **Time Complexity: O(3^(n/3))**  
Explanation: ```R``` maintains founded vertices of the current clique so far (initially empty); ```P``` maintains unvisited vertices that could possibly be added to make R bigger (initially all vertices); ```X``` maintains visited vertices that could not be added to R, so no need to visit them again (initially empty).  
According to the fourth property of Turán graph, there are at most ```3^a2^b``` maximal cliques. Therefore the maximum number of outputs is equal to the worst time complexity ```O(3^(n/3))```, given ```3a``` is infinitely close to ```n``` when ```n``` is close to infinity.
  
* **Pseudocode (from Wikipedia)**
```
BronKerbosch(R,P,X):
    if P and X are both empty:
        return R as a maximal clique
    for each vertex v in P ⋃ X:
        BronKerbosch(R ⋃ {v}, P ⋂ neighbors(v), X ⋂ neighbors(v))
        remove v from P
        add v to X
```
  
* **Variants**  
(1) [With pivoting](https://en.wikipedia.org/wiki/Bron%E2%80%93Kerbosch_algorithm#With_pivoting)  
(2) [With vertex ordering](https://en.wikipedia.org/wiki/Bron%E2%80%93Kerbosch_algorithm#With_vertex_ordering)  

***

Credit to:  
https://en.wikipedia.org/wiki/Graph_coloring  
https://en.wikipedia.org/wiki/Clique_problem  
https://en.wikipedia.org/wiki/Independent_set_(graph_theory)  
https://en.wikipedia.org/wiki/Perfect_graph  
https://en.wikipedia.org/wiki/Chordal_graph  
https://en.wikipedia.org/wiki/Interval_graph  
https://en.wikipedia.org/wiki/Induced_path  
https://en.wikipedia.org/wiki/Bron%E2%80%93Kerbosch_algorithm  
https://en.wikipedia.org/wiki/Turán_graph  

***

<a name="SocialNetworks"></a>
## Social Networks (Sparsity, Small World Property, Power Laws)

* **Definition**

***

### 1. Observation from Social Networks

#### Experiment

##### Small-World Experiment by Stanley Milgram in 1960s
[Basic Procedure](https://en.wikipedia.org/wiki/Small-world_experiment#Basic_procedure)

#### Property

##### Small World Network
A graph in which  
(1) most nodes are not neighbors of one another  
(2) the neighbors of any given node are likely to be neighbors of each other (["Triadic Closure"](https://en.wikipedia.org/wiki/Triadic_closure))  
(3) most nodes can be reached from every other node by a small number of steps  

##### Scale-Free Network  
A graph whose **degree distribution** follows a **power law**, at least asymptotically (e.g. most people has only a few connections; whereas a few people has the most connections)  
(1) Degree (of a vertex): the number of edges connected to the vertex  
(2) Degree Distribution: the distribution of degrees of all vertices in the graph  
(3) Power Law: A functional relationship between two quantities, where a relative change in one quantity results in a proportional relative change in the other quantity, independent of the initial size of those quantities (e.g. given a relation ```f(x) = ax^(-k)```, scaling by a constant c simply multiplies the original power-law relation by the constant c^(-k)  
  
**[number of vertices of degree d] ≈ [total number of vertices] / (d^c)** for some constant c

***

### 2. Generation of Artificial Networks

#### Relevant Concepts

#### (1) K-Degenerate Graph (also called K-Inductive Graph)
***K-Degenerate Graph*** is an undirected graph in which every subgraph has a vertex of degree at most K.  

#### (2) K Cores and Degeneracy
***K Cores*** are the connected components that are left after all vertices of degree less than k have been removed.  
***Degeneracy*** is the smallest value of K for which it is K-degenerate.  

#### (3) Degeneracy Ordering vs. Elimination Ordering
***Degeneracy Ordering*** is the ordering obtained by repeatedly deleting a vertex v of minimum degree.  

* Degeneracy Ordering is found by repeatedly removing vertex with the minimum degree.  
* If we color the graph using the greedy algorithm in reverse degeneracy ordering, then ```Number of colors needed ≤ Maximum degree + 1```.  

***Elimination Ordering*** is the ordering in which every vertex and its later neighbors form a clique.  

* Elimination Ordering is found by repeatedly removing simplicial vertex v. (```Simplicial```: all neighbors of v form a clique)  
  
#### Algorithm

(1) Random Graphs  
(2) Exponential Random Graphs  
(3) Random Graphs with Fixed Degree Distribution  
(4) Preferential Attachment (["Barabási–Albert Model"](https://en.wikipedia.org/wiki/Barab%C3%A1si%E2%80%93Albert_model))  
  
#### Application

#### (1) PageRanking

#### (2) Computer Networks

***

Credit to:  
https://en.wikipedia.org/wiki/Social_network  
https://en.wikipedia.org/wiki/Small-world_network  
https://en.wikipedia.org/wiki/Scale-free_network  
https://en.wikipedia.org/wiki/Power_law  
https://en.wikipedia.org/wiki/Small-world_experiment  
https://en.wikipedia.org/wiki/Triadic_closure  
https://en.wikipedia.org/wiki/Barab%C3%A1si%E2%80%93Albert_model  
https://en.wikipedia.org/wiki/Degeneracy_(graph_theory)  

***

<a name="Planar"></a>
## Planar Graph (Duality, Bipartiteness, Planarity Testing)

* **Definition**  
<1> Planar Graph is a graph that can be embedded in the plane (i.e. it can be drawn in such a way that no edges cross each other).  
<2> Most road maps with planarity can find the shortest path in linear time.  
<3> planarity of grid graphs can be used for maze generation and invasion percolation.  
<4> Every planar graph needs no more than 4 colors to color (Four-Color theorem).  
[A Comprehensive and Detailed Article about Planarity](http://cs.brown.edu/people/rtamassi/gdhandbook/chapters/planarity.pdf)

***

### 1. Relevant Concepts

#### Several Cases of [Turán Graph](#Turan)
  
(1) [Butterfly Graph](https://en.wikipedia.org/wiki/Butterfly_graph) -- Planar  
(2) Complete Graph (fully connected graph) K_{4} -- Planar  
(3) Complete Graph (fully connected graph) K_{5} -- Non-planar  
(4) Utility Graph (complete bipartite graph) K_{3,3} -- Non-planar  
  
#### Dual Graph
Dual Graph is drawn from its original graph. Suppose the original graph is planar.  
(1) Vertices in Dual Graph are the faces of the original graph  
(2) Edges in Dual Graph are between pairs of faces that touch each other  
(3) Dual Graph may have parallel edges and self-loops  

#### Flap (also called Bridge)
Given any cycle C in any graph, Flap is a maximal subgraph that connect to C through paths which do not include edges on C.  
Two flaps are compatible if there are not 4 vertices a, b, c, d in order around C, with one flap touching a, c, the other flap touching b, d.  
***Incompatibility Graph*** is a graph in which vertices are flaps, and edges exist between every pair of incompatible flaps.  

***
  
### 2. Property

#### Every planar graph with n vertices has:
(1) at most ```3n - 6``` edges  
(2) at least one vertex that has no more than 5 edges  
(3) degeneracy no more than 5  

#### Every bipartite planar graph has at most ```2n - 4``` edges

#### Kuratowski’s Theorem
A finite graph is planar if and only if it does not contain a subgraph that is a subdivision of the complete graph K_{5} or the complete bipartite graph K_{3, 3}.  

#### Euler's Formula
Suppose a planar graph has ```n``` vertices, ```m``` edges, and ```f``` faces:  
(1) ```n - m + f = 2```  
(2) in a simple graph (with neither loops nor parallel edges), ```[Number of edge-face adjacencies] = 2m ≥ 3f```, thus ```m ≤ 3n - 6``` (See the first property)  
(3) in a bipartite simple planar graph, ```[Number of edge-face adjacencies] = 2m ≥ 4f```  
[Very Nice Proofs](https://www.ics.uci.edu/~eppstein/junkyard/euler/)

#### Fary's theorem
Any simple planar graph can be drawn without crossings so that its edges are straight line segments. (Algorithm: first find the topological sorting, then straighten it)  

#### Relationship between Planar Graph and its Dual Graph
(1) If there is a vertex of degree 2 or there are 2 edges whose removal will disconnect the graph in the Planar Graph, then there are 2 parallel edges in the same area in the Dual Graph.  
(2) If there is a vertex of degree 1 or there is 1 edge whose removal will disconnect the graph in the Planar Graph, then there is a self loop in the same area in the Dual Graph.  
(3) If the Planar Graph is Eularian, then the Dual Graph is a bipartite graph.  
(4) If a subgraph in the Planar Graph is acyclic, then the uncrossed edges in the Dual Graph form a connected spanning subgraph.  
(5) Spanning tree in the Planar Graph complements spanning tree in the Dual Graph: ```(n - 1) + (f - 1) = m``` (corresponds to Euler's Formula).  

#### Graph with a given cycle C is planar if and only if:
(1) for every flap ```F```, ```C + F``` is planar.  
(2) incompatibility graph of flaps is bipartite.  

***

### 3. Algorithm

#### Cycle-Based Algorithms

#### (1) Auslander-Parter algorithm

#### (2) Hopcroft-Tarjan algorithm

#### (3) de Fraysseix-Ossona de Mendez-Rosenstiehl algorithm

#### Vertex Addition Algorithms

#### (1) Lempel-Even-Cederbaum algorithm

#### (2) Boyer-Myrvold algorithm

***

Credit to:  
https://en.wikipedia.org/wiki/Planar_graph  
https://en.wikipedia.org/wiki/Dual_graph  
https://en.wikipedia.org/wiki/F%C3%A1ry%27s_theorem  
https://www.ics.uci.edu/~eppstein/junkyard/euler/  
http://cs.brown.edu/people/rtamassi/gdhandbook/chapters/planarity.pdf  
