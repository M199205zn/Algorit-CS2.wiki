### Asymptotic Notation: Big \( O \) Notation

Asymptotic notation is used in computer science to describe the performance or complexity of an algorithm in terms of input size (\( n \)). Specifically, **Big \( O \) Notation** is a mathematical way to describe the upper bound of an algorithm's growth rate, providing a worst-case scenario for time or space complexity.

---

### Key Characteristics of Big \( O \) Notation:
1. **Describes Growth Rate**: It expresses how the runtime or space requirement grows as the size of the input (\( n \)) increases.
2. **Focuses on Dominant Terms**: Big \( O \) ignores constants and non-dominant terms since they become negligible as \( n \) grows.
3. **Worst-Case Analysis**: It provides an upper limit, ensuring the algorithm won't perform worse than the given complexity.

---

### Definition of Big \( O \):
An algorithm is said to have a time complexity \( O(f(n)) \) if there exist positive constants \( c \) and \( n_0 \) such that:
\[
T(n) \leq c \cdot f(n), \quad \text{for all } n \geq n_0
\]
Where:
- \( T(n) \) = Actual time complexity of the algorithm.
- \( f(n) \) = A function that approximates the growth of \( T(n) \).
- \( c \) = A constant multiplier.
- \( n_0 \) = A threshold after which \( f(n) \) bounds \( T(n) \).

---

![image](https://github.com/user-attachments/assets/60f9b513-e194-4411-aa93-37b63bb21af6)


### Common Big \( O \) Complexity Classes:
1. **Constant Time: \( O(1) \)**  
   The algorithm takes the same time regardless of input size.  
   Example: Accessing an element in an array by index.

2. **Logarithmic Time: \( O(\log n) \)**  
   The algorithm reduces the problem size by a constant factor at each step.  
   Example: Binary search.

3. **Linear Time: \( O(n) \)**  
   The algorithm's runtime grows proportionally with the input size.  
   Example: Iterating through an array.

4. **Linearithmic Time: \( O(n \log n) \)**  
   Often seen in efficient sorting algorithms.  
   Example: Merge sort, heapsort.

5. **Quadratic Time: \( O(n^2) \)**  
   The runtime grows as the square of the input size, often seen in nested loops.  
   Example: Bubble sort.

6. **Cubic Time: \( O(n^3) \)**  
   Growth rate is proportional to the cube of the input size.  
   Example: Algorithms with triple nested loops.

7. **Exponential Time: \( O(2^n) \)**  
   Runtime doubles with each additional input, very inefficient.  
   Example: Solving the Traveling Salesman Problem using brute force.

8. **Factorial Time: \( O(n!) \)**  
   Runtime grows extremely fast, usually impractical.  
   Example: Generating all permutations of a set.

---

### Examples:
1. **Constant Time \( O(1) \):**
   ```python
   def constant_algo(arr):
       return arr[0]  # Always takes one step, irrespective of array size.
   ```

2. **Linear Time \( O(n) \):**
   ```python
   def linear_algo(arr):
       for x in arr:
           print(x)  # Iterates through all elements.
   ```

3. **Quadratic Time \( O(n^2) \):**
   ```python
   def quadratic_algo(arr):
       for i in arr:
           for j in arr:
               print(i, j)  # Nested loops over the same array.
   ```

---

### Simplification Rules:
1. **Ignore Constants**: \( O(2n) \) → \( O(n) \).  
2. **Drop Non-Dominant Terms**: \( O(n^2 + n) \) → \( O(n^2) \).  
3. **Focus on Growth Rate**: A large input makes the dominant term the most significant.

---

### Why Big \( O \) Matters:
- **Scalability**: Helps assess how well an algorithm handles large datasets.
- **Comparison**: Enables comparing algorithms to choose the most efficient one.
- **Performance Guarantees**: Ensures no surprises for worst-case scenarios.