# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## Program

```python
import numpy as np

# Get the dimensions of the 2D array from the user
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

# Get array elements from the user
elements = []
print("Enter the elements row-wise (space-separated):")
for i in range(rows):
    row = list(map(int, input(f"Row {i + 1}: ").split()))
    elements.append(row)

# Create a 2D NumPy array
arr = np.array(elements)

# Sort each column in ascending order (axis=0)
sorted_arr = np.sort(arr, axis=0)

# Display the results
print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array:")
print(sorted_arr)

```

## Output

```text
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements row-wise (space-separated):
Row 1: 9 2 7
Row 2: 4 8 1
Row 3: 6 5 3

Original 2D Array:
[[9 2 7]
 [4 8 1]
 [6 5 3]]

Column-wise Sorted 2D Array:
[[4 2 1]
 [6 5 3]
 [9 8 7]]

```

## Result

Thus, a NumPy program to sort the elements in each column of a given 2D array in ascending order was written, executed, and verified successfully.
