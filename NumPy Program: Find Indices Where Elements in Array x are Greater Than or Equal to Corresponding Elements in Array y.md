# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
<img width="671" height="623" alt="image" src="https://github.com/user-attachments/assets/ae32c99d-9c7a-41e0-b703-22be8304cd2d" />


## Output
<img width="461" height="258" alt="image" src="https://github.com/user-attachments/assets/f8bf4f68-03c0-4c01-8c3d-fed58fc3c26e" />


## Result
Thus, the Python program using NumPy to find the indices where elements in array x are greater than or equal to their corresponding elements in array y using boolean indexing and np.where() was written and executed successfully.
