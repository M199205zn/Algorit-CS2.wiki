<html><head></head><body><h3><strong>Recurrences in Algorithm Analysis (With Python Examples)</strong></h3>
<p>A <strong>recurrence relation</strong> expresses a problem in terms of its <strong>smaller subproblems</strong>. These relations are commonly found in divide-and-conquer algorithms, dynamic programming, and recursion.</p>
<hr>
<h2><strong>1. Common Recurrences and Their Solutions</strong></h2>
<h3><strong>1.1 Linear Recurrence</strong></h3>
<p>A <strong>linear recurrence</strong> has the form:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n - 1) + O(1)</annotation></semantics></math></span>
<h4><strong>Example: Factorial</strong></h4>
<p>The recurrence for factorial is:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n - 1) + O(1)</annotation></semantics></math></span>
<p>which expands as:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mo>⋯</mo><mo>=</mo><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n-1) + O(1) = T(n-2) + O(1) + O(1) = \dots = O(n)</annotation></semantics></math></span>
<p>Thus, factorial runs in <strong>O(n) time</strong>.</p>
<h5><strong>Python Code:</strong></h5>
<pre><code class="language-python">def factorial(n):
    if n == 0 or n == 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))  # Output: 120
</code></pre>
<p>📌 <strong>Recurrence:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n-1) + O(1)</annotation></semantics></math></span><br>
📌 <strong>Time Complexity:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span></p>
<hr>

Why the outputs **120**?

### **Understanding Factorial**
The **factorial** of a number \( n \) (denoted as \( n! \)) is calculated as:

\[
n! = n x (n-1) x (n-2) x ... x 1
\]

For example:
\[
5! = 5 x 4 x 3 x 2 x 1 = 120
\]

---

### **Step-by-Step Execution of `factorial(5)`**
The function is **recursive**, meaning it calls itself until it reaches the **base case** (`n == 0` or `n == 1`).

#### **Recursive Calls Breakdown**
```python
factorial(5) = 5 * factorial(4)
factorial(4) = 4 * factorial(3)
factorial(3) = 3 * factorial(2)
factorial(2) = 2 * factorial(1)
factorial(1) = 1   # Base case (stops recursion)
```
Now, let's substitute values step by step:

1. `factorial(1) = 1`
2. `factorial(2) = 2 * 1 = 2`
3. `factorial(3) = 3 * 2 = 6`
4. `factorial(4) = 4 * 6 = 24`
5. `factorial(5) = 5 * 24 = 120`

Thus, the final output is **120**.

---

### **Visualizing the Call Stack**
Each recursive call gets **pushed** onto the stack and **resolved in reverse order**:

```
factorial(5)
    factorial(4)
        factorial(3)
            factorial(2)
                factorial(1)  # Base case
            return 2
        return 6
    return 24
return 120
```
Once the base case is reached, the function starts returning values back up the stack, multiplying as it goes.

---

### **Final Output**
```python
print(factorial(5))  # Output: 120
```

### **Complexity Analysis**
- The function makes **n** recursive calls.
- Each call does **O(1)** work.
- So, the **time complexity** is **O(n)**.

---

### **Alternative: Iterative Factorial**
A non-recursive approach can also be used:
```python
def factorial_iterative(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

print(factorial_iterative(5))  # Output: 120
```
---
<h3><strong>1.2 Divide and Conquer Recurrence</strong></h3>
<p>Divide and conquer algorithms often follow the recurrence:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>a</mi><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mi mathvariant="normal">/</mi><mi>b</mi><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mi>f</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = aT(n/b) + O(f(n))</annotation></semantics></math></span>
<p>where:</p>
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>a</mi></mrow><annotation encoding="application/x-tex">a</annotation></semantics></math></span> = number of subproblems</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>b</mi></mrow><annotation encoding="application/x-tex">b</annotation></semantics></math></span> = factor by which the problem size is reduced</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>f</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">f(n)</annotation></semantics></math></span> = work done outside recursion</li>
</ul>
<h4><strong>Example: Merge Sort</strong></h4>
<p>The recurrence for Merge Sort is:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mi mathvariant="normal">/</mi><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = 2T(n/2) + O(n)</annotation></semantics></math></span>
<p>Solving using the <strong>Master Theorem</strong>, we get:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = O(n \log n)</annotation></semantics></math></span>
<h5><strong>Python Code:</strong></h5>
<pre><code class="language-python">def merge_sort(arr):
    if len(arr) &lt;= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i &lt; len(left) and j &lt; len(right):
        if left[i] &lt; right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result

arr = [5, 3, 8, 6, 2, 7]
print(merge_sort(arr))  # Output: [2, 3, 5, 6, 7, 8]
</code></pre>
<p>📌 <strong>Recurrence:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mi mathvariant="normal">/</mi><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = 2T(n/2) + O(n)</annotation></semantics></math></span><br>
📌 <strong>Time Complexity:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n \log n)</annotation></semantics></math></span></p>
<hr>

Let's go step by step to understand how this **Merge Sort** implementation works.  

---

## **1. What is Merge Sort?**
Merge Sort is a **divide and conquer** algorithm that:
1. **Divides** the array into two halves recursively.
2. **Sorts** each half.
3. **Merges** the sorted halves back together.

📌 **Time Complexity:**  
- **Best, Worst, and Average Case:** \( O(n \log n) \)  
- **Space Complexity:** \( O(n) \) (requires extra space for merging)

---

## **2. Breakdown of the Code**
We have two functions:  
- `merge_sort(arr)`: Recursively divides the array and sorts each half.
- `merge(left, right)`: Merges two sorted arrays.

---

### **Step 1: Recursive Division (`merge_sort`)**
```python
def merge_sort(arr):
    if len(arr) <= 1:  # Base case: If array has 0 or 1 element, return as is (already sorted)
        return arr

    mid = len(arr) // 2  # Find the middle index
    left = merge_sort(arr[:mid])  # Recursively sort left half
    right = merge_sort(arr[mid:])  # Recursively sort right half

    return merge(left, right)  # Merge sorted halves
```
🔹 **Base Case:** If the array has **one or zero** elements, it is already sorted, so return it.  
🔹 **Recursive Case:** The array is divided into two halves, sorted recursively, and then merged.

---

### **Step 2: Merging Two Sorted Halves (`merge`)**
```python
def merge(left, right):
    result = []  # Final merged sorted array
    i = j = 0  # Pointers for left and right arrays

    # Compare elements and merge in sorted order
    while i < len(left) and j < len(right):
        if left[i] < right[j]:  # Pick smaller element
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    # Add any remaining elements from left or right
    result.extend(left[i:])  
    result.extend(right[j:])  
    return result
```
🔹 **Two pointers (`i`, `j`)** keep track of elements in `left` and `right` arrays.  
🔹 **Smaller element** from `left` or `right` is added to `result`.  
🔹 **Remaining elements** are added when one sub-array is exhausted.

---

## **3. Example Execution**
Let's take the input:  
```python
arr = [5, 3, 8, 6, 2, 7]
print(merge_sort(arr))  # Output: [2, 3, 5, 6, 7, 8]
```

### **Step-by-Step Execution**
#### **Step 1: Recursive Division**
```
merge_sort([5, 3, 8, 6, 2, 7])

# Split into two halves
merge_sort([5, 3, 8])      merge_sort([6, 2, 7])

# Further splitting
merge_sort([5]) merge_sort([3, 8])    merge_sort([6]) merge_sort([2, 7])

merge_sort([3]) merge_sort([8])       merge_sort([2]) merge_sort([7])
```
#### **Step 2: Merge Process**
```
merge([3], [8]) => [3, 8]
merge([2], [7]) => [2, 7]

merge([5], [3, 8]) => [3, 5, 8]
merge([6], [2, 7]) => [2, 6, 7]

merge([3, 5, 8], [2, 6, 7]) => [2, 3, 5, 6, 7, 8]
```

📌 **Final Sorted Output:** `[2, 3, 5, 6, 7, 8]`

---
<h3><strong>1.3 Logarithmic Recurrence</strong></h3>
<p>Logarithmic recurrences arise in <strong>binary search-like algorithms</strong>, where the problem size reduces exponentially.</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mi mathvariant="normal">/</mi><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n/2) + O(1)</annotation></semantics></math></span>
<p>Using the recursion tree method, we get:</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>O</mi><mo stretchy="false">(</mo><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = O(\log n)</annotation></semantics></math></span>
<h4><strong>Example: Binary Search</strong></h4>
<h5><strong>Python Code:</strong></h5>
<pre><code class="language-python">def binary_search(arr, target, low, high):
    if low &gt; high:
        return -1  # Element not found

    mid = (low + high) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] &lt; target:
        return binary_search(arr, target, mid + 1, high)
    else:
        return binary_search(arr, target, low, mid - 1)

arr = [1, 3, 5, 7, 9, 11]
target = 7
print(binary_search(arr, target, 0, len(arr) - 1))  # Output: 3
</code></pre>
<p>📌 <strong>Recurrence:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mi mathvariant="normal">/</mi><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n/2) + O(1)</annotation></semantics></math></span><br>
📌 <strong>Time Complexity:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>log</mi><mo>⁡</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(\log n)</annotation></semantics></math></span></p>
<hr>
<h3><strong>1.4 Exponential Recurrence</strong></h3>
<p>Exponential recurrences appear in <strong>recursive brute-force algorithms</strong>, like <strong>Fibonacci</strong>.</p>
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n-1) + T(n-2) + O(1)</annotation></semantics></math></span>
<p>This results in <strong>O(2ⁿ) complexity</strong>, which is very inefficient.</p>
<h4><strong>Example: Fibonacci (Brute Force)</strong></h4>
<h5><strong>Python Code:</strong></h5>
<pre><code class="language-python">def fibonacci(n):
    if n &lt;= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print(fibonacci(5))  # Output: 5
</code></pre>
<p>📌 <strong>Recurrence:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n-1) + T(n-2) + O(1)</annotation></semantics></math></span><br>
📌 <strong>Time Complexity:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><msup><mn>2</mn><mi>n</mi></msup><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(2^n)</annotation></semantics></math></span> (exponential)</p>
<h4><strong>Optimized Fibonacci using Dynamic Programming (O(n))</strong></h4>
<pre><code class="language-python">def fibonacci_dp(n, memo={}):
    if n &lt;= 1:
        return n
    if n not in memo:
        memo[n] = fibonacci_dp(n - 1, memo) + fibonacci_dp(n - 2, memo)
    return memo[n]

print(fibonacci_dp(5))  # Output: 5
</code></pre>
<p>📌 <strong>Recurrence:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>T</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo>+</mo><mi>O</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">T(n) = T(n-1) + T(n-2) + O(1)</annotation></semantics></math></span><br>
📌 <strong>Time Complexity:</strong> <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span> (using memoization)</p>
<hr>
<h2><strong>Summary of Recurrence Patterns</strong></h2>

Recurrence Form | Example | Complexity
-- | -- | --
T(n)=T(n−1)+O(1)T(n) = T(n-1) + O(1) | Factorial | O(n)O(n)
T(n)=2T(n/2)+O(n)T(n) = 2T(n/2) + O(n) | Merge Sort | O(nlog⁡n)O(n \log n)
T(n)=T(n/2)+O(1)T(n) = T(n/2) + O(1) | Binary Search | O(log⁡n)O(\log n)
T(n)=T(n−1)+T(n−2)+O(1)T(n) = T(n-1) + T(n-2) + O(1) | Fibonacci | O(2n)O(2^n)
