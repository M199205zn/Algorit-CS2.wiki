### **Explanation of Examples**

Example 1: Iterative Algorithm (Finding Max Element)

### **Code:**
```python
def find_max(arr):
    max_val = arr[0]
    for num in arr:
        if num > max_val:
            max_val = num
    return max_val
```

### **Purpose:**
This function **finds the maximum value** in an array (list) of numbers.

---

### **Step-by-Step Explanation:**

1. **Function Definition:**
   - `def find_max(arr):`
   - The function `find_max` accepts a single parameter `arr`, which is a list of numbers.

2. **Initialize the Maximum Value:**
   ```python
   max_val = arr[0]
   ```
   - The variable `max_val` is initialized to the first element of the list (`arr[0]`).
   - This assumes the first element is the largest until proven otherwise.

3. **Iterate Through the Array:**
   ```python
   for num in arr:
   ```
   - A `for` loop iterates through each element (`num`) in the list `arr`.

4. **Compare Each Element:**
   ```python
   if num > max_val:
       max_val = num
   ```
   - Inside the loop, each element (`num`) is compared to the current value of `max_val`.
   - If `num` is greater than `max_val`, the value of `max_val` is updated to `num`.

5. **Return the Maximum Value:**
   ```python
   return max_val
   ```
   - After the loop has finished, the function returns `max_val`, which now holds the maximum value in the array.

---

### **Example Execution:**

#### **Input:**
```python
arr = [3, 1, 4, 1, 5, 9]
result = find_max(arr)
print(result)
```

#### **Execution Steps:**
1. `max_val` is initialized to `3` (the first element of `arr`).
2. The loop starts:
   - `num = 3`: `max_val` remains `3` (no change).
   - `num = 1`: `max_val` remains `3` (no change).
   - `num = 4`: `max_val` is updated to `4` (since `4 > 3`).
   - `num = 1`: `max_val` remains `4` (no change).
   - `num = 5`: `max_val` is updated to `5` (since `5 > 4`).
   - `num = 9`: `max_val` is updated to `9` (since `9 > 5`).
3. The loop ends, and the function returns `9`.

#### **Output:**
```
9
```

---

### **Key Points:**

- **Time Complexity**: \( O(n) \), where \( n \) is the length of the array. The loop runs once for each element.
- **Space Complexity**: \( O(1) \), as the function only uses a single variable (`max_val`) regardless of the input size.
- **Limitations**: The function assumes the input array is not empty. If it’s empty, it will raise an **IndexError** when accessing `arr[0]`.

---
<html><head></head><body><p>Let's break down each of the examples you provided, focusing on how the code works and why the space complexity is <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span>.</p>
<hr>
<h2><strong>Example 2: Recursive Algorithm (Factorial Calculation)</strong></h2>
<h3><strong>Code:</strong></h3>
<pre><code class="language-python">def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)
</code></pre>
<h3><strong>Explanation:</strong></h3>
<ol>
<li>
<p><strong>What It Does:</strong></p>
<ul>
<li>This function computes the factorial of a number <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span>, defined as <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo stretchy="false">!</mo><mo>=</mo><mi>n</mi><mo>×</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>×</mo><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo>⋯</mo><mo>×</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">n! = n \times (n-1) \times (n-2) \dots \times 1</annotation></semantics></math></span>, with <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>0</mn><mo stretchy="false">!</mo><mo>=</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">0! = 1</annotation></semantics></math></span>.</li>
<li>It uses a <strong>recursive approach</strong>, where the function calls itself until the base case is reached.</li>
</ul>
</li>
<li>
<p><strong>How It Works:</strong></p>
<ul>
<li><strong>Base Case:</strong> If <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>=</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">n = 0</annotation></semantics></math></span>, the function returns <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>1</mn></mrow><annotation encoding="application/x-tex">1</annotation></semantics></math></span>.</li>
<li><strong>Recursive Case:</strong> If <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>&gt;</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">n &gt; 0</annotation></semantics></math></span>, the function calculates <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>×</mo><mtext>factorial</mtext><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">n \times \text{factorial}(n - 1)</annotation></semantics></math></span>.</li>
</ul>
</li>
<li>
<p><strong>Example Execution:</strong>
For <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>=</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">n = 4</annotation></semantics></math></span>:</p>
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>4</mn><mo stretchy="false">)</mo><mo>=</mo><mn>4</mn><mo>×</mo><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>3</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\text{factorial}(4) = 4 \times \text{factorial}(3)</annotation></semantics></math></span></li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>3</mn><mo stretchy="false">)</mo><mo>=</mo><mn>3</mn><mo>×</mo><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>2</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\text{factorial}(3) = 3 \times \text{factorial}(2)</annotation></semantics></math></span></li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>2</mn><mo stretchy="false">)</mo><mo>=</mo><mn>2</mn><mo>×</mo><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\text{factorial}(2) = 2 \times \text{factorial}(1)</annotation></semantics></math></span></li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>×</mo><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>0</mn><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">\text{factorial}(1) = 1 \times \text{factorial}(0)</annotation></semantics></math></span></li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>factorial</mtext><mo stretchy="false">(</mo><mn>0</mn><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">\text{factorial}(0) = 1</annotation></semantics></math></span> (base case)</li>
<li>Result: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>4</mn><mo>×</mo><mn>3</mn><mo>×</mo><mn>2</mn><mo>×</mo><mn>1</mn><mo>=</mo><mn>24</mn></mrow><annotation encoding="application/x-tex">4 \times 3 \times 2 \times 1 = 24</annotation></semantics></math></span>.</li>
</ul>
</li>
<li>
<p><strong>Space Complexity: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span>:</strong></p>
<ul>
<li>Each recursive call is stored in the <strong>call stack</strong> until the base case is reached.</li>
<li>For <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>=</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">n = 4</annotation></semantics></math></span>, there are 5 recursive calls (for <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>=</mo><mn>4</mn><mo separator="true">,</mo><mn>3</mn><mo separator="true">,</mo><mn>2</mn><mo separator="true">,</mo><mn>1</mn><mo separator="true">,</mo><mn>0</mn></mrow><annotation encoding="application/x-tex">n = 4, 3, 2, 1, 0</annotation></semantics></math></span>).</li>
<li>The stack space grows linearly with <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span>, resulting in a space complexity of <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span>.</li>
</ul>
</li>
</ol>
<hr>
<h2><strong>Example 3: Dynamic Programming (Fibonacci)</strong></h2>
<h3><strong>Code:</strong></h3>
<pre><code class="language-python">def fibonacci(n):
    def fibonacci(n):
    dp = [0] * (n + 1)  # Create an array of size n+1 initialized to 0
    dp[1] = 1           # Base case: F(1) = 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]

</code></pre>
<h3><strong>Explanation:</strong></h3>
<ol>
<li>
<p><strong>What It Does:</strong></p>
<ul>
<li>This function calculates the <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span>-th Fibonacci number using <strong>dynamic programming</strong>.</li>
<li>Fibonacci numbers follow the recurrence:
<span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mrow><mi>F</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo><mo>=</mo><mi>F</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>1</mn><mo stretchy="false">)</mo><mo>+</mo><mi>F</mi><mo stretchy="false">(</mo><mi>n</mi><mo>−</mo><mn>2</mn><mo stretchy="false">)</mo><mo separator="true">,</mo><mspace width="1em"></mspace><mtext>with&nbsp;</mtext><mi>F</mi><mo stretchy="false">(</mo><mn>0</mn><mo stretchy="false">)</mo><mo>=</mo><mn>0</mn><mtext>&nbsp;and&nbsp;</mtext><mi>F</mi><mo stretchy="false">(</mo><mn>1</mn><mo stretchy="false">)</mo><mo>=</mo><mn>1.</mn></mrow><annotation encoding="application/x-tex">F(n) = F(n-1) + F(n-2), \quad \text{with } F(0) = 0 \text{ and } F(1) = 1.</annotation></semantics></math></span>
</li>
</ul>
</li>
<li>
<p><strong>How It Works:</strong></p>
<ul>
<li>An array <code inline="">dp</code> of size <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>+</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">n+1</annotation></semantics></math></span> is created to store Fibonacci numbers up to <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">F(n)</annotation></semantics></math></span>.</li>
<li><strong>Base Cases:</strong> <code inline="">dp[0] = 0</code> and <code inline="">dp[1] = 1</code>.</li>
<li>A loop computes Fibonacci numbers iteratively:
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>dp</mtext><mo stretchy="false">[</mo><mn>2</mn><mo stretchy="false">]</mo><mo>=</mo><mtext>dp</mtext><mo stretchy="false">[</mo><mn>1</mn><mo stretchy="false">]</mo><mo>+</mo><mtext>dp</mtext><mo stretchy="false">[</mo><mn>0</mn><mo stretchy="false">]</mo></mrow><annotation encoding="application/x-tex">\text{dp}[2] = \text{dp}[1] + \text{dp}[0]</annotation></semantics></math></span>.</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mtext>dp</mtext><mo stretchy="false">[</mo><mn>3</mn><mo stretchy="false">]</mo><mo>=</mo><mtext>dp</mtext><mo stretchy="false">[</mo><mn>2</mn><mo stretchy="false">]</mo><mo>+</mo><mtext>dp</mtext><mo stretchy="false">[</mo><mn>1</mn><mo stretchy="false">]</mo></mrow><annotation encoding="application/x-tex">\text{dp}[3] = \text{dp}[2] + \text{dp}[1]</annotation></semantics></math></span>, and so on.</li>
</ul>
</li>
<li>The value of <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>F</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">F(n)</annotation></semantics></math></span> is returned as <code inline="">dp[n]</code>.</li>
</ul>
</li>
<li>
<p><strong>Example Execution:</strong>
For <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>=</mo><mn>5</mn></mrow><annotation encoding="application/x-tex">n = 5</annotation></semantics></math></span>:</p>
<ul>
<li>Initial array: <code inline="">dp = [0, 1, 0, 0, 0, 0]</code>.</li>
<li>Iterations:
<ul>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mo>=</mo><mn>2</mn></mrow><annotation encoding="application/x-tex">i = 2</annotation></semantics></math></span>: <code inline="">dp[2] = dp[1] + dp[0] = 1 + 0 = 1</code>.</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mo>=</mo><mn>3</mn></mrow><annotation encoding="application/x-tex">i = 3</annotation></semantics></math></span>: <code inline="">dp[3] = dp[2] + dp[1] = 1 + 1 = 2</code>.</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mo>=</mo><mn>4</mn></mrow><annotation encoding="application/x-tex">i = 4</annotation></semantics></math></span>: <code inline="">dp[4] = dp[3] + dp[2] = 2 + 1 = 3</code>.</li>
<li><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>i</mi><mo>=</mo><mn>5</mn></mrow><annotation encoding="application/x-tex">i = 5</annotation></semantics></math></span>: <code inline="">dp[5] = dp[4] + dp[3] = 3 + 2 = 5</code>.</li>
</ul>
</li>
<li>Final array: <code inline="">dp = [0, 1, 1, 2, 3, 5]</code>.</li>
<li>Result: <code inline="">dp[5] = 5</code>.</li>
</ul>
</li>
<li>
<p><strong>Space Complexity: <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span>:</strong></p>
<ul>
<li>The array <code inline="">dp</code> uses <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi><mo>+</mo><mn>1</mn></mrow><annotation encoding="application/x-tex">n+1</annotation></semantics></math></span> memory cells, which is proportional to <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>n</mi></mrow><annotation encoding="application/x-tex">n</annotation></semantics></math></span>.</li>
<li>Therefore, the space complexity is <span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>O</mi><mo stretchy="false">(</mo><mi>n</mi><mo stretchy="false">)</mo></mrow><annotation encoding="application/x-tex">O(n)</annotation></semantics></math></span>.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>Comparison: Recursive Factorial vs Dynamic Programming Fibonacci</strong></h3>

Feature | Recursive Factorial | Dynamic Programming Fibonacci
-- | -- | --
Approach | Recursive | Iterative
Space Complexity | O(n)O(n) (stack space) | O(n)O(n) (array for DP table)
Time Complexity | O(n)O(n) | O(n)O(n)
Drawbacks | Can cause stack overflow for large nn | Requires extra space for the array


<hr>
<p>Would you like additional examples or further clarification on either algorithm?</p></body></html>