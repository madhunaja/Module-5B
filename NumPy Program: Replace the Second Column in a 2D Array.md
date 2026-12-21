# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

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

# Get the new column from the user
new_col = np.array(list(map(int, input("Enter the new column elements (space-separated): ").split())))

# Delete the second column (index 1)
arr_deleted = np.delete(arr, 1, axis=1)

# Insert the new column at index 1
updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

# Display the results
print("\nOriginal 2D Array:")
print(arr)

print("\nArray after replacing the second column:")
print(updated_arr)

```

## Output

```text
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements row-wise (space-separated):
Row 1: 1 2 3
Row 2: 4 5 6
Row 3: 7 8 9
Enter the new column elements (space-separated): 10 20 30

Original 2D Array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]

Array after replacing the second column:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]

```

## Result

Thus, a NumPy program to delete the second column from a given 2D array and insert a new column at the same position was written, executed, and verified successfully.
