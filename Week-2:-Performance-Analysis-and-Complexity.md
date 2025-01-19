
## **Lesson Plan: Performance Analysis - Space Complexity**

### **Learning Objectives:**
1. Understand the concept of space complexity and its significance in algorithm design.
2. Analyze and calculate the space complexity of algorithms.
3. Differentiate between auxiliary and total space.
4. Apply space complexity analysis to real-world algorithms.

---

### **1. Lecture Content**

#### **Introduction to Space Complexity**
- **Definition**: The total amount of memory an algorithm uses during execution.
- **Components of Space Complexity**:
  1. **Fixed Part**: Constant space required (e.g., input, constants, variables).
  2. **Variable Part**: Space required during execution (e.g., recursion stack, dynamic memory allocation).
- **Why Analyze Space Complexity?**
  - To ensure the algorithm runs efficiently on devices with limited memory.
  - To identify memory bottlenecks in an application.

#### **Key Concepts**
- **Auxiliary Space**: Additional space used by an algorithm, excluding the input size.
- **Space Complexity Representation**: Typically expressed as \( O(f(n)) \), where \( n \) is the size of the input.

#### **Common Examples**
1. **Iterative vs Recursive Algorithms**:
   - Iterative algorithms often use \( O(1) \) auxiliary space.
   - Recursive algorithms include stack space for function calls.

2. **Space Complexity of Data Structures**:
   - Arrays: \( O(n) \)
   - Linked Lists: \( O(n) \)
   - Trees: \( O(n) \)
   - Hash Tables: \( O(n) \)

---

#### **Examples**
1. **Example 1: Iterative Algorithm (Finding Max Element)**
   ```python
   def find_max(arr):
       max_val = arr[0]
       for num in arr:
           if num > max_val:
               max_val = num
       return max_val
   ```
   - Space Complexity: \( O(1) \) (only one variable `max_val` is used).

2. **Example 2: Recursive Algorithm (Factorial Calculation)**
   ```python
   def factorial(n):
       if n == 0:
           return 1
       return n * factorial(n - 1)
   ```
   - Space Complexity: \( O(n) \) (stack space for recursive calls).

3. **Example 3: Dynamic Programming (Fibonacci)**
   ```python
   def fibonacci(n):
       dp = [0] * (n + 1)
       dp[1] = 1
       for i in range(2, n + 1):
           dp[i] = dp[i - 1] + dp[i - 2]
       return dp[n]
   ```
   - Space Complexity: \( O(n) \) (array `dp`).

---

### **2. Laboratory Activities**

#### **Activity 1: Analyze Space Complexity**
- **Objective**: Calculate the space complexity of given algorithms.
- **Task**: Provide students with the following algorithms:
  1. Linear Search
  2. Binary Search
  3. Merge Sort
- **Instructions**: Analyze the space complexity for each algorithm and identify fixed vs variable parts.

#### **Activity 2: Optimize Recursive Function**
- **Objective**: Reduce the auxiliary space used in a recursive function.
- **Task**: Convert the following recursive Fibonacci function into an iterative version.
  ```python
  def fibonacci_recursive(n):
      if n <= 1:
          return n
      return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2)
  ```
- **Expected Output**: Demonstrate reduced space complexity from \( O(n) \) to \( O(1) \).

#### **Activity 3: Implement Dynamic Programming**
- **Objective**: Practice using additional space to optimize algorithms.
- **Task**: Write a program to compute the minimum number of coins needed for a given amount using dynamic programming.
  - Input: Array of coin denominations and a target amount.
  - Output: Minimum number of coins required.
- **Expected Complexity**:
  - Time Complexity: \( O(n \times k) \), where \( n \) is the number of denominations and \( k \) is the target amount.
  - Space Complexity: \( O(k) \).

---

### **3. Assessment and Reflection**

#### **Quiz Questions**
1. Define space complexity and its importance in algorithm analysis.
2. What is the space complexity of the following code snippet?
   ```python
   def sum_array(arr):
       total = 0
       for num in arr:
           total += num
       return total
   ```
   - \( O(1) \).

3. How does the space complexity of merge sort compare to quicksort?

#### **Reflection Questions**
- Why is space complexity critical in memory-constrained environments?
- How does analyzing space complexity help in selecting the appropriate data structure for a problem?

---

This structure ensures both theoretical understanding and hands-on practice to reinforce learning. Would you like additional details or variations?