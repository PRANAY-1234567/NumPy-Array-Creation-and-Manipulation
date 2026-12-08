# NumPy – Array Creation and Manipulation

## Overview
This repository contains Python code for practising NumPy array creation and manipulation. It covers different NumPy functions used to create arrays, generate numerical sequences, work with diagonals, repeat elements, and change array shapes.

## Technologies Used
- Python
- NumPy

## Topics Covered


### 1. `np.arange()`
Creates an array containing evenly spaced values within a given range.

**Syntax:**
```python
np.arange(start, stop, step)
```

**Examples:**
```python
np.arange(1, 5, 1)
np.arange(0, 11, 2)
np.arange(1.1, 6.1, 1.1)
```

### 2. `np.linspace()`
Generates a specified number of equally spaced values between a starting and ending point.

**Example:**
```python
np.linspace(1, 10, 5, retstep=True)
```

`retstep=True` returns both the array and the spacing between values.

### 3. `np.zeros()`
Creates an array filled with zeros.

**Examples:**
```python
np.zeros(5)
np.zeros(5, dtype=int)
np.zeros(5, dtype=complex)
np.zeros(5, dtype=bool)
np.zeros((3, 3), dtype=int)
```

Also practised:
- Different data types.
- One-dimensional arrays.
- Two-dimensional arrays.
- Checking dimensions using `ndim`.

### 4. `np.ones()`
Creates an array filled with ones.

**Example:**
```python
np.ones((5, 5), dtype=int)
```

### 5. `np.full()`
Creates an array filled with a specified value.

**Examples:**
```python
np.full((2, 3), 50)
np.full((2, 3), "Python")
```

### 6. `np.eye()`
Creates a two-dimensional array with ones on a specified diagonal and zeros elsewhere.

**Examples:**
```python
np.eye(4)
np.eye(4, k=1)
np.eye(4, k=-1)
```

- `k=0`: Main diagonal.
- `k=1`: Diagonal above the main diagonal.
- `k=-1`: Diagonal below the main diagonal.

### 7. `np.identity()`
Creates a square identity matrix with ones on the main diagonal.

**Example:**
```python
np.identity(4)
```

### 8. `repeat()`
Repeats each element of an array a specified number of times.

**Example:**
```python
a = np.array([1, 2, 3])
a.repeat(3)
```

### 9. `np.tile()`
Repeats an entire array multiple times.

**Example:**
```python
a = np.array([1, 2, 3])
np.tile(a, 2)
```

### 10. `np.diag()`
Extracts diagonal elements from an existing array or creates a diagonal matrix from a list of values.

**Examples:**
```python
a = np.array([[1, 2, 3, 4],
              [5, 6, 7, 8],
              [10, 11, 12, 13]])

np.diag(a)
np.diag([1, 2, 3, 4])
np.diag([1, 2, 3, 4], k=1)
np.diag([1, 2, 3, 4], k=-1)
```

### 11. Array Shape – `shape`
Returns the dimensions of an array.

**Example:**
```python
a = np.array([[1, 2, 3, 4],
              [5, 6, 7, 8],
              [10, 11, 12, 13],
              [14, 15, 16, 17]])

print(a.shape)
```

### 12. `reshape()`
Changes the shape of an array without changing its elements.

**Example:**
```python
a.reshape(4, 4)
```

## Learning Outcomes
After completing this practice, I learned:

- How to create NumPy arrays using different functions.
- How to generate numerical sequences.
- How to create zero, one, and custom-value arrays.
- How to work with identity matrices and diagonal elements.
- The difference between `repeat()` and `tile()`.
- How to check array dimensions and shapes.
- How to reshape arrays into different dimensions.
- How to work with different NumPy data types.

## Purpose
This practice is part of my Python and NumPy learning journey, focusing on array operations and concepts used in data analysis.
