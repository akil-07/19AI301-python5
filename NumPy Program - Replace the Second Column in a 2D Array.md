# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```python
import numpy as np

rows = int(input("Enter number of rows: "))
elements = [list(map(int, input(f"Enter row {i+1}: ").split())) for i in range(rows)]
arr = np.array(elements)
new_col = np.array(list(map(int, input("Enter new column elements: ").split())))

arr_deleted = np.delete(arr, 1, axis=1)
updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

print("Original array:")
print(arr)
print("Updated array:")
print(updated_arr)
```

## Output
```text
Enter number of rows: 3
Enter row 1: 1 2 3
Enter row 2: 4 5 6
Enter row 3: 7 8 9
Enter new column elements: 10 20 30
Original array:
[[1 2 3]
 [4 5 6]
 [7 8 9]]
Updated array:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]
```

## Result
Thus, the NumPy program to delete the second column from a 2D array and insert a new column at the same position was executed successfully, and the output was verified.
