<html><head></head><body><h3><strong>Step-by-Step Explanation of Bubble Sort and Merge Sort in Python</strong></h3>
<p>Both <strong>Bubble Sort</strong> and <strong>Merge Sort</strong> are sorting algorithms used to arrange elements in a list in ascending or descending order. Let's break down their working mechanisms with step-by-step explanations.</p>
<hr>
<h2><strong>1. Bubble Sort - Step by Step</strong></h2>
<p>Bubble Sort is a <strong>simple sorting algorithm</strong> that repeatedly swaps adjacent elements if they are in the wrong order. It <strong>"bubbles"</strong> the largest value to the end of the list in each pass.</p>
<h3><strong>Example Input:</strong></h3>
<pre><code class="language-plaintext">arr = [64, 34, 25, 12, 22, 11, 90]
</code></pre>
<h3><strong>Step-by-Step Execution</strong></h3>
<h4><strong>First Pass (i = 0)</strong></h4>
<ul>
<li>Compare <strong>64</strong> and <strong>34</strong> → Swap → <code inline="">[34, 64, 25, 12, 22, 11, 90]</code></li>
<li>Compare <strong>64</strong> and <strong>25</strong> → Swap → <code inline="">[34, 25, 64, 12, 22, 11, 90]</code></li>
<li>Compare <strong>64</strong> and <strong>12</strong> → Swap → <code inline="">[34, 25, 12, 64, 22, 11, 90]</code></li>
<li>Compare <strong>64</strong> and <strong>22</strong> → Swap → <code inline="">[34, 25, 12, 22, 64, 11, 90]</code></li>
<li>Compare <strong>64</strong> and <strong>11</strong> → Swap → <code inline="">[34, 25, 12, 22, 11, 64, 90]</code></li>
<li>Compare <strong>64</strong> and <strong>90</strong> → No Swap → <code inline="">[34, 25, 12, 22, 11, 64, 90]</code></li>
</ul>
<p>After <strong>first pass</strong>, the largest element <code inline="">90</code> is placed at the last position.</p>
<h4><strong>Second Pass (i = 1)</strong></h4>
<ul>
<li>Compare <strong>34</strong> and <strong>25</strong> → Swap → <code inline="">[25, 34, 12, 22, 11, 64, 90]</code></li>
<li>Compare <strong>34</strong> and <strong>12</strong> → Swap → <code inline="">[25, 12, 34, 22, 11, 64, 90]</code></li>
<li>Compare <strong>34</strong> and <strong>22</strong> → Swap → <code inline="">[25, 12, 22, 34, 11, 64, 90]</code></li>
<li>Compare <strong>34</strong> and <strong>11</strong> → Swap → <code inline="">[25, 12, 22, 11, 34, 64, 90]</code></li>
<li>Compare <strong>34</strong> and <strong>64</strong> → No Swap</li>
</ul>
<p>After <strong>second pass</strong>, <code inline="">64</code> is placed at its correct position.</p>
<h4><strong>Subsequent Passes</strong></h4>
<p>The process continues until the array is fully sorted.</p>
<h3><strong>Final Sorted Array</strong></h3>
<pre><code class="language-plaintext">[11, 12, 22, 25, 34, 64, 90]
</code></pre>
<h3><strong>Bubble Sort Code</strong></h3>
<pre><code class="language-python">def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):  # Outer loop for passes
        swapped = False
        for j in range(n - i - 1):  # Inner loop for comparing adjacent elements
            if arr[j] &gt; arr[j + 1]:  # Swap if necessary
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:  # If no swaps, the array is already sorted
            break

arr1 = [64, 34, 25, 12, 22, 11, 90]
bubble_sort(arr1)
print("Sorted array using Bubble Sort:", arr1)
</code></pre>
<hr>
