<html><head></head><body><h1><strong>Disjoint Set Operations (Union-Find Data Structure)</strong></h1>
<h2><strong>1. What is a Disjoint Set?</strong></h2>
<p>A <strong>disjoint-set data structure</strong> (also called <strong>Union-Find</strong>) keeps track of a collection of <strong>non-overlapping</strong> sets. It supports two primary operations:</p>
<ol>
<li><strong>Find</strong> – Determines the set to which an element belongs.</li>
<li><strong>Union</strong> – Merges two sets into one.</li>
</ol>
<p>📌 <strong>Use Case:</strong></p>
<ul>
<li>Used in <strong>graph algorithms</strong> (e.g., Kruskal’s MST Algorithm).</li>
<li>Helps in <strong>network connectivity problems</strong>.</li>
<li>Used in <strong>image processing</strong> for connected components.</li>
</ul>
<hr>
<h2><strong>2. Basic Operations of Disjoint Set</strong></h2>
<h3><strong>(a) Make-Set (Initialization)</strong></h3>
<p>Each element is placed in its <strong>own set</strong> (singleton set).</p>
<pre><code class="language-python">class DisjointSet:
    def __init__(self, n):
        self.parent = [i for i in range(n)]  # Each element is its own parent
        self.rank = [1] * n  # Rank used for union optimization
</code></pre>
<p>📌 <strong>Initially, every element is its own parent, forming individual sets.</strong></p>
<hr>
<h3><strong>(b) Find (Path Compression)</strong></h3>
<p>Finds the <strong>representative (root)</strong> of the set containing <code inline="">x</code>.</p>
<pre><code class="language-python">def find(self, x):
    if self.parent[x] != x:
        self.parent[x] = self.find(self.parent[x])  # Path compression
    return self.parent[x]
</code></pre>
<p>🔹 <strong>Path Compression:</strong></p>
<ul>
<li><strong>Flattens the structure</strong>, making future queries faster.</li>
<li>Ensures almost constant-time lookup <strong>O(α(n))</strong>, where <strong>α(n)</strong> is the inverse Ackermann function (very slow-growing).</li>
</ul>
<hr>
<h3><strong>(c) Union (Union by Rank)</strong></h3>
<p>Merges two sets by linking <strong>smaller rank trees</strong> under larger ones.</p>
<pre><code class="language-python">def union(self, x, y):
    rootX = self.find(x)
    rootY = self.find(y)

    if rootX != rootY:
        if self.rank[rootX] &gt; self.rank[rootY]:  # Attach smaller tree to larger
            self.parent[rootY] = rootX
        elif self.rank[rootX] &lt; self.rank[rootY]:
            self.parent[rootX] = rootY
        else:
            self.parent[rootY] = rootX
            self.rank[rootX] += 1  # Increase rank when merging same-rank trees
</code></pre>
<p>🔹 <strong>Union by Rank:</strong></p>
<ul>
<li>Always attaches <strong>smaller tree</strong> under <strong>larger tree</strong>.</li>
<li>Keeps tree height small, improving efficiency.</li>
</ul>
<hr>
<h2><strong>3. Example Usage</strong></h2>
<pre><code class="language-python"># Example usage of Disjoint Set (Union-Find)
ds = DisjointSet(5)

ds.union(0, 1)
ds.union(2, 3)
ds.union(1, 2)

print(ds.find(0))  # Output: Representative (root) of the set containing 0
print(ds.find(3))  # Output: Same representative as 0, since they are merged
</code></pre>
<p><strong>Step-by-step execution:</strong></p>
<ol>
<li><code inline="">{0,1} {2,3} {4}</code> → After <code inline="">union(0,1)</code> and <code inline="">union(2,3)</code></li>
<li><code inline="">{0,1,2,3} {4}</code> → After <code inline="">union(1,2)</code>, merging sets <code inline="">{0,1}</code> and <code inline="">{2,3}</code></li>
</ol>
<hr>
<h2><strong>4. Complexity Analysis</strong></h2>

Operation | Naive Approach | With Optimization (Path Compression & Union by Rank)
-- | -- | --
Find | O(n) | O(α(n)) ≈ O(1)
Union | O(n) | O(α(n)) ≈ O(1)


<p>✅ <strong>Optimized Union-Find runs in nearly constant time</strong> for most practical applications. 🚀</p>