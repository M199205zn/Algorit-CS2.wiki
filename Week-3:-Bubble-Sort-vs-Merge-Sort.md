<html><head></head><body><h3><strong>Bubble Sort vs. Merge Sort</strong></h3>
<p>Bubble Sort and Merge Sort are two common sorting algorithms, but they differ significantly in terms of efficiency and how they work.</p>
<hr>
<h2><strong>Bubble Sort</strong></h2>
<p>Bubble Sort is a simple sorting algorithm that repeatedly steps through the list, compares adjacent elements, and swaps them if they are in the wrong order. The process repeats until the list is sorted.</p>
<h3><strong>Algorithm Steps</strong>:</h3>
<ol>
<li>Start at the first element of the array.</li>
<li>Compare the current element with the next element.</li>
<li>If the current element is greater than the next one, swap them.</li>
<li>Move to the next pair and repeat until the end of the list.</li>
<li>Repeat the entire process for all elements until no swaps are needed.</li>
</ol>
<h3><strong>Time Complexity</strong>:</h3>
<ul>
<li><strong>Best Case (Already Sorted):</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span></li>
<li><strong>Average Case:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><msup><mi>n</mi><mn>2</mn></msup><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n^2)</annotation></semantics></math></span></li>
<li><strong>Worst Case (Reverse Sorted):</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><msup><mi>n</mi><mn>2</mn></msup><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n^2)</annotation></semantics></math></span></li>
</ul>
<h3><strong>Space Complexity</strong>:</h3>
<ul>
<li><strong><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(1)</annotation></semantics></math></span></strong> (In-place sorting, no extra memory used)</li>
</ul>
<h3><strong>Pros</strong>:</h3>
<p>✅ Simple and easy to implement<br>
✅ Works well for small datasets</p>
<h3><strong>Cons</strong>:</h3>
<p>❌ Very inefficient for large datasets<br>
❌ Performance degrades as input size increases</p>
<hr>
<h2><strong>Merge Sort</strong></h2>
<p>Merge Sort is a <strong>divide and conquer</strong> algorithm that recursively divides the array into smaller subarrays, sorts them, and then merges them back together in sorted order.</p>
<h3><strong>Algorithm Steps</strong>:</h3>
<ol>
<li>Divide the array into two halves.</li>
<li>Recursively apply Merge Sort to both halves.</li>
<li>Merge the two sorted halves by comparing elements and arranging them in order.</li>
</ol>
<h3><strong>Time Complexity</strong>:</h3>
<ul>
<li><strong>Best Case:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n \log n)</annotation></semantics></math></span></li>
<li><strong>Average Case:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n \log n)</annotation></semantics></math></span></li>
<li><strong>Worst Case:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n \log n)</annotation></semantics></math></span></li>
</ul>
<h3><strong>Space Complexity</strong>:</h3>
<ul>
<li><strong><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span></strong> (Extra memory is used for merging)</li>
</ul>
<h3><strong>Pros</strong>:</h3>
<p>✅ Much faster than Bubble Sort for large datasets<br>
✅ Guaranteed <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n \log n)</annotation></semantics></math></span> time complexity<br>
✅ Stable sort (maintains the relative order of equal elements)</p>
<h3><strong>Cons</strong>:</h3>
<p>❌ Uses extra memory for merging<br>
❌ Slower than <strong>Quick Sort</strong> in practice</p>
<hr>
<h2><strong>Comparison Table</strong></h2>

Feature | Bubble Sort | Merge Sort
-- | -- | --
Approach | Iterative (swapping) | Recursive (divide & conquer)
Best Case | O(n)O(n) | O(nlog⁡n)O(n \log n)
Worst Case | O(n2)O(n^2) | O(nlog⁡n)O(n \log n)
Space Complexity | O(1)O(1) | O(n)O(n)
Stability | ✅ Stable | ✅ Stable
Use Case | Small datasets | Large datasets


<hr>
<h2><strong>Conclusion</strong></h2>
<ul>
<li><strong>Use Bubble Sort</strong> only when working with very small arrays or as an educational tool.</li>
<li><strong>Use Merge Sort</strong> when sorting large datasets, as it is more efficient and scalable.</li>
</ul>
