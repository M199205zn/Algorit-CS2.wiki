<html><head></head><body><h2><strong>Probabilistic Analysis: Understanding Randomized Algorithms</strong></h2>
<h3><strong>1. What is Probabilistic Analysis?</strong></h3>
<p>Probabilistic analysis is a method of <strong>analyzing algorithms</strong> by considering the <strong>probability distribution</strong> of inputs. Instead of worst-case or best-case analysis, it evaluates the <strong>expected performance</strong> of an algorithm when inputs are chosen randomly.</p>
<p>🔹 <strong>Why is it useful?</strong></p>
<ul>
<li>Many algorithms perform <strong>better on average</strong> than in the worst case.</li>
<li>Helps analyze <strong>randomized algorithms</strong>, which rely on random choices to improve efficiency.</li>
<li>Used in <strong>sorting, hashing, and data structures</strong> (e.g., QuickSort, Hash Tables).</li>
</ul>
<hr>
<h3><strong>2. Example: Probabilistic Analysis of QuickSort</strong></h3>
<p>QuickSort has a worst-case time complexity of <strong>O(n²)</strong> if the pivot is always the smallest or largest element. However, if we <strong>randomly pick the pivot</strong>, the expected time complexity is <strong>O(n log n)</strong>.</p>
<h4><strong>QuickSort with Random Pivot</strong></h4>
<pre><code class="language-python">import random

def quicksort(arr):
    if len(arr) &lt;= 1:
        return arr
    
    pivot = random.choice(arr)  # Randomly select a pivot
    left = [x for x in arr if x &lt; pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x &gt; pivot]

    return quicksort(left) + middle + quicksort(right)

arr = [5, 3, 8, 6, 2, 7]
print(quicksort(arr))  # Output: [2, 3, 5, 6, 7, 8]
</code></pre>
<p>📌 <strong>Why does random pivot improve performance?</strong></p>
<ul>
<li><strong>Avoids worst-case scenario</strong> where data is already sorted.</li>
<li><strong>Expected number of comparisons</strong> is <strong>O(n log n)</strong>.</li>
</ul>
<hr>
<h3><strong>3. Hashing and Probabilistic Analysis</strong></h3>
<p>Hash tables use probabilistic analysis to <strong>minimize collisions</strong>. The expected time complexity for <strong>search, insert, and delete</strong> in a <strong>good hash function</strong> is <strong>O(1)</strong>.</p>
<p>🔹 <strong>Example: Hashing with Probabilistic Analysis</strong></p>
<ul>
<li>Given <strong>n keys</strong> and <strong>m buckets</strong>, we assume a <strong>uniform distribution</strong> of keys.</li>
<li>The expected number of elements per bucket is <strong>n/m</strong>.</li>
<li>If <strong>n = m</strong>, then each bucket has at most <strong>1 element on average</strong> → <strong>O(1) lookup time</strong>.</li>
</ul>
<hr>
<h3><strong>4. Randomized Algorithms &amp; Probabilistic Analysis</strong></h3>
<p>Some algorithms use <strong>randomization</strong> to improve performance. Examples:</p>
<ol>
<li><strong>Randomized QuickSort</strong> – Picks a random pivot for better performance.</li>
<li><strong>Las Vegas Algorithm</strong> – Always gives correct results but takes variable time (e.g., QuickSort).</li>
<li><strong>Monte Carlo Algorithm</strong> – Has a small probability of error (e.g., primality testing).</li>
</ol>
<p>🔹 <strong>Example: Monte Carlo Algorithm for Primality Test</strong><br>
The <strong>Fermat Primality Test</strong> uses probability to check if a number is prime:</p>
<pre><code class="language-python">import random

def is_prime(n, k=5):  # Test n for primality using k trials
    if n &lt;= 1:
        return False
    for _ in range(k):
        a = random.randint(2, n - 1)
        if pow(a, n - 1, n) != 1:
            return False  # Definitely composite
    return True  # Probably prime

print(is_prime(53))  # Output: True (with high probability)
</code></pre>
<p>📌 <strong>This algorithm may give a false positive, but the probability of error decreases with more trials.</strong></p>
<hr>
<h3><strong>5. Summary</strong></h3>

Concept | Explanation
-- | --
Probabilistic Analysis | Evaluates expected performance under random inputs
QuickSort Analysis | Random pivot gives O(n log n) expected time
Hashing | Expected time complexity O(1) if keys are distributed evenly
Randomized Algorithms | Use randomness to improve efficiency
Monte Carlo Algorithms | Give results with a small probability of error
Las Vegas Algorithms | Always correct but have variable runtime


<p>✅ <strong>Probabilistic analysis is powerful in analyzing algorithms that involve randomness!</strong> 