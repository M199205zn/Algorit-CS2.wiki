**Bubble Sort** and **Merge Sort**:

---

### **Bubble Sort Implementation**
```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n - 1):
        swapped = False
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:  # Swap if the element is greater than the next
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:  # If no swaps were made, the array is already sorted
            break

# Example usage:
arr1 = [64, 34, 25, 12, 22, 11, 90]
bubble_sort(arr1)
print("Sorted array using Bubble Sort:", arr1)
```

---

### **Merge Sort Implementation**
```python
def merge_sort(arr):
    if len(arr) > 1:
        mid = len(arr) // 2  # Find the middle point
        left_half = arr[:mid]
        right_half = arr[mid:]

        merge_sort(left_half)  # Recursively sort the left half
        merge_sort(right_half)  # Recursively sort the right half

        i = j = k = 0

        # Merge the two halves
        while i < len(left_half) and j < len(right_half):
            if left_half[i] < right_half[j]:
                arr[k] = left_half[i]
                i += 1
            else:
                arr[k] = right_half[j]
                j += 1
            k += 1

        # Copy any remaining elements
        while i < len(left_half):
            arr[k] = left_half[i]
            i += 1
            k += 1

        while j < len(right_half):
            arr[k] = right_half[j]
            j += 1
            k += 1

# Example usage:
arr2 = [64, 34, 25, 12, 22, 11, 90]
merge_sort(arr2)
print("Sorted array using Merge Sort:", arr2)
```

---

### **Key Differences in Implementation**
- **Bubble Sort** is an **in-place** algorithm (modifies the original list) and repeatedly swaps adjacent elements.
- **Merge Sort** uses **recursion** and extra memory to split and merge sorted subarrays.
---
