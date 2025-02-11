<html><head></head><body><h1><strong>Union and Find Algorithms (Disjoint Set Data Structure)</strong></h1>
<h2><strong>1. Overview</strong></h2>
<p>The <strong>Union-Find</strong> (or <strong>Disjoint Set</strong>) data structure is used to efficiently manage and merge disjoint sets. It supports two key operations:</p>
<ol>
<li><strong>Find</strong> – Determines which set an element belongs to.</li>
<li><strong>Union</strong> – Merges two sets into one.</li>
</ol>
<p>📌 <strong>Applications:</strong></p>
<ul>
<li><strong>Graph algorithms</strong> (e.g., <strong>Kruskal's Minimum Spanning Tree</strong>).</li>
<li><strong>Connected components detection</strong> in a graph.</li>
<li><strong>Cycle detection</strong> in an undirected graph.</li>
<li><strong>Dynamic connectivity problems</strong> in networks.</li>
</ul>
<hr>
<h2><strong>2. Find Algorithm (Path Compression)</strong></h2>
<p>The <strong>Find</strong> operation returns the <strong>root (representative)</strong> of the set containing an element.</p>
<p>🔹 <strong>Naïve Approach:</strong></p>
<ul>
<li>Traverse up the tree until reaching the root.</li>
<li><strong>Time Complexity:</strong> O(n) in the worst case.</li>
</ul>
<p>🔹 <strong>Optimized Approach: Path Compression</strong></p>
<ul>
<li>Flattens the structure by directly connecting nodes to the root.</li>
<li><strong>Time Complexity:</strong> <strong>O(α(n))</strong>, where α(n) is the <strong>inverse Ackermann function</strong> (almost constant).</li>
</ul>
<h3><strong>Python Implementation of Find</strong></h3>
<pre><code class="language-python">def find(self, x):
    if self.parent[x] != x:
        self.parent[x] = self.find(self.parent[x])  # Path compression
    return self.parent[x]
</code></pre>
<p>📌 <strong>Path compression speeds up future <code inline="">find</code> operations by reducing tree height.</strong></p>
<hr>
<h2><strong>3. Union Algorithm (Union by Rank)</strong></h2>
<p>The <strong>Union</strong> operation merges two sets by linking their roots.</p>
<p>🔹 <strong>Naïve Approach:</strong></p>
<ul>
<li>Attach one tree under another arbitrarily.</li>
<li>Can create deep trees, making <code inline="">find</code> slow (<strong>O(n)</strong> in the worst case).</li>
</ul>
<p>🔹 <strong>Optimized Approach: Union by Rank</strong></p>
<ul>
<li>Attach <strong>smaller tree</strong> under the <strong>larger tree</strong>.</li>
<li>Ensures the tree remains shallow.</li>
<li><strong>Time Complexity:</strong> <strong>O(α(n))</strong>, where α(n) is nearly constant.</li>
</ul>
<h3><strong>Python Implementation of Union</strong></h3>
<pre><code class="language-python">def union(self, x, y):
    rootX = self.find(x)
    rootY = self.find(y)

    if rootX != rootY:
        if self.rank[rootX] &gt; self.rank[rootY]:  # Attach smaller tree
            self.parent[rootY] = rootX
        elif self.rank[rootX] &lt; self.rank[rootY]:
            self.parent[rootX] = rootY
        else:
            self.parent[rootY] = rootX
            self.rank[rootX] += 1  # Increase rank when merging same-rank trees
</code></pre>
<p>📌 <strong>Union by rank ensures logarithmic depth, making <code inline="">find</code> more efficient.</strong></p>
<hr>
<h2><strong>4. Complete Disjoint Set Implementation</strong></h2>
<pre><code class="language-python">class DisjointSet:
    def __init__(self, n):
        self.parent = [i for i in range(n)]  # Each node is its own parent
        self.rank = [1] * n  # Rank helps optimize union

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x, y):
        rootX = self.find(x)
        rootY = self.find(y)

        if rootX != rootY:
            if self.rank[rootX] &gt; self.rank[rootY]:
                self.parent[rootY] = rootX
            elif self.rank[rootX] &lt; self.rank[rootY]:
                self.parent[rootX] = rootY
            else:
                self.parent[rootY] = rootX
                self.rank[rootX] += 1

# Example usage
ds = DisjointSet(5)

ds.union(0, 1)
ds.union(2, 3)
ds.union(1, 2)

print(ds.find(0))  # Output: Representative (root) of the set
print(ds.find(3))  # Output: Same as find(0) since they are connected
</code></pre>
<hr>
<h2><strong>5. Time Complexity Analysis</strong></h2>

Operation | Naïve Approach | With Optimizations (Path Compression + Union by Rank)
-- | -- | --
Find | O(n) | O(α(n)) ≈ O(1)
Union | O(n) | O(α(n)) ≈ O(1)


<p>🔹 <strong>α(n)</strong> is the <strong>inverse Ackermann function</strong>, which grows extremely slowly, making the algorithm nearly <strong>constant time O(1)</strong> in practical cases.</p>
<p>✅ <strong>Union-Find with Path Compression and Union by Rank is one of the most efficient data structures for disjoint set operations!</strong> 🚀 