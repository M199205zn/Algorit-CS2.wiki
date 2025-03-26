### **Minimum Cost Spanning Trees (MCST)**
A **Minimum Cost Spanning Tree (MCST)** is a subset of edges in a weighted graph that connects all the vertices together without cycles and with the minimum possible total edge weight. It is widely used in network design, such as optimizing road networks, power grids, and telecommunication systems.

#### **Algorithms for MCST**
1. **Prim’s Algorithm** – Greedy algorithm that starts from an arbitrary node and grows the tree by adding the minimum weight edge from the existing tree.


### **Prim’s Algorithm**  
Prim’s algorithm is a **greedy algorithm** used to find the **Minimum Cost Spanning Tree (MCST)** of a **connected, weighted, and undirected graph**. It starts with a single vertex and iteratively adds the smallest edge that expands the tree, ensuring no cycles.

![image](https://github.com/user-attachments/assets/63536088-4996-4df7-8d84-b87c1a024ef2)


#### **Steps of Prim’s Algorithm**  
1. **Initialize**  
   - Pick an arbitrary vertex as the starting point.
   - Create an empty Minimum Spanning Tree (MST).
   - Maintain a priority queue (or min-heap) to keep track of the edges with the smallest weights.
   
2. **Iterate**  
   - Select the smallest edge that connects a new vertex to the MST.
   - Add that edge and the new vertex to the MST.
   - Update the priority queue with edges connected to the newly added vertex.
   
3. **Repeat** until all vertices are included in the MST.

---

### **Example of Prim’s Algorithm**
Consider the following weighted graph:

```
     A
   /   \
  2     3
 /       \
B ----- C
 |  \   /
 6   8 5
 |     /
 D----E
   9
```

#### **Step-by-Step Execution**
1. **Start at A**  
   - Possible edges: **(A, B) = 2**, **(A, C) = 3**  
   - Pick the smallest edge: **(A, B)**
   - MST: **{ (A, B) }**

2. **Expand from B**  
   - Possible edges: **(B, C) = 8**, **(B, D) = 6**  
   - Pick the smallest: **(B, D)**
   - MST: **{ (A, B), (B, D) }**

3. **Expand from D**  
   - Possible edges: **(D, E) = 9**, **(C, E) = 5**  
   - Pick **(C, E) = 5** (cheaper than 9)
   - MST: **{ (A, B), (B, D), (C, E) }**

4. **Expand from E**  
   - Possible edges: **(C, A) = 3**, **(D, E) = 9**  
   - Pick **(A, C) = 3**
   - MST: **{ (A, B), (B, D), (C, E), (A, C) }**

Now, all vertices are included, and the MST is complete with a **total cost of 2 + 6 + 5 + 3 = 16**.

---

2. **Kruskal’s Algorithm** – Greedy algorithm that sorts all edges by weight and keeps adding the smallest edge that does not form a cycle until all nodes are connected.

![image](https://github.com/user-attachments/assets/8ebbb8f1-18a0-4e0a-97ad-74dca9a5e716)


<html><head></head><body><h3><strong>Kruskal’s Algorithm</strong></h3>
<p>Kruskal’s algorithm is a <strong>greedy algorithm</strong> used to find the <strong>Minimum Cost Spanning Tree (MCST)</strong> of a <strong>connected, weighted, and undirected graph</strong>. It works by sorting edges in increasing order and adding them one by one while ensuring no cycles are formed.</p>
<hr>
<h3><strong>Steps of Kruskal’s Algorithm</strong></h3>
<ol>
<li>
<p><strong>Sort all edges</strong> in increasing order of weight.</p>
</li>
<li>
<p><strong>Initialize an empty MST</strong> and a <strong>disjoint-set (Union-Find)</strong> to track connected components.</p>
</li>
<li>
<p><strong>Iterate through sorted edges</strong>:</p>
<ul>
<li>
<p>If adding the edge <strong>does not form a cycle</strong>, include it in the MST.</p>
</li>
<li>
<p>If it forms a cycle, discard it.</p>
</li>
</ul>
</li>
<li>
<p><strong>Repeat until MST contains (V - 1) edges</strong>, where V is the number of vertices.</p>
</li>
</ol>
<hr>
<h3><strong>Example of Kruskal’s Algorithm</strong></h3>
<p>Consider the following weighted graph:</p>
<pre><code>     A
   /   \
  2     3
 /       \
B ----- C
 |  \   /
 6   8 5
 |     /
 D----E
   9
</code></pre>
<h4><strong>Step 1: Sort the edges by weight</strong></h4>

Edge | Weight
-- | --
A - B | 2
A - C | 3
C - E | 5
B - D | 6
B - C | 8
D - E | 9


<h4><strong>Step 2: Add edges while avoiding cycles</strong></h4>
<ol>
<li>
<p><strong>Add A - B (2)</strong> → No cycle</p>
</li>
<li>
<p><strong>Add A - C (3)</strong> → No cycle</p>
</li>
<li>
<p><strong>Add C - E (5)</strong> → No cycle</p>
</li>
<li>
<p><strong>Add B - D (6)</strong> → No cycle</p>
</li>
<li>
<p><strong>Skip B - C (8)</strong> (would create a cycle)</p>
</li>
<li>
<p><strong>Skip D - E (9)</strong> (would create a cycle)</p>
</li>
</ol>
<h4><strong>Final MST</strong></h4>
<p>The edges included in the MST are:</p>
<ul>
<li>
<p><strong>A - B (2)</strong></p>
</li>
<li>
<p><strong>A - C (3)</strong></p>
</li>
<li>
<p><strong>C - E (5)</strong></p>
</li>
<li>
<p><strong>B - D (6)</strong></p>
</li>
</ul>
<p>Total Minimum Cost = <strong>2 + 3 + 5 + 6 = 16</strong>.</p>
<hr>
<h3><strong>Applications of Kruskal’s Algorithm</strong></h3>
<ul>
<li>
<p><strong>Network Design</strong>: Connecting cities with the minimum cost.</p>
</li>
<li>
<p><strong>Clustering in Machine Learning</strong>: Used in hierarchical clustering.</p>
</li>
<li>
<p><strong>Game Development</strong>: Procedural generation of maps with minimal paths.</p>
</li>
</ul>

### **Applications of Prim’s Algorithm**
- **Network Design**: Connecting cities with roads, electrical grids, fiber-optic cables.
- **Computer Networks**: LAN network optimization.
- **Game Development**: Procedural map generation (e.g., building minimum-cost dungeon paths).

---

#### **Games Related to MCST**
- **Railroad/Metro Games (e.g., Mini Metro, Train Valley)** – Players must connect cities or stations with minimum cost while ensuring a well-connected network.
- **Resource Management Games (e.g., Factorio, SimCity)** – Players optimize infrastructure like roads, pipelines, or electricity networks to minimize costs.

---

### **Single Source Shortest Path Problem (SSSP)**
The **Single Source Shortest Path Problem** finds the shortest path from a single starting node to all other nodes in a graph. It is commonly used in navigation systems, network routing, and AI pathfinding.

#### **Algorithms for SSSP**
1. **Dijkstra’s Algorithm** – Uses a priority queue to always expand the shortest known path first. Best for graphs with non-negative weights.
2. **Bellman-Ford Algorithm** – Can handle negative weights but runs slower than Dijkstra’s algorithm.
3. **A* Algorithm** – Uses heuristics to speed up shortest-path calculations, making it efficient in gaming AI and real-world routing.

#### **Games Related to SSSP**
- **Pathfinding Games (e.g., Pac-Man, Tower Defense Games, RTS Games like Age of Empires)** – Uses shortest-path algorithms to determine how AI units move.
- **Navigation-Based Games (e.g., Open-world games like GTA or Assassin’s Creed)** – Used in NPC movement and path planning.
- **Puzzle Games (e.g., Hexcells, Flow Free)** – Often use shortest-path techniques to solve puzzles efficiently.

LINK:

Kruskal https://www.youtube.com/watch?v=ivcbaIhrcsE
Prims https://www.youtube.com/watch?v=Uj47dxYPow8