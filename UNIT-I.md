# UNIT - I: NUMPY 

NumPy (Numerical Python) is a numerical array library used for efficient manipulation of structured numeral data in python. Python already provides list to store multiple values however Python lists are not designed specifically for numerical computations. 

## Features 

* An array stores multiple values in an organized structure. 
* NumPy arrays can be 1D, 2D or Multi-D
* NumPy arrays are homogeneous: The elements normally have a common datatype.
* Performs numerical Operations faster than ordinary python lists in many numerical workloads
* Array Operations can be performed element-wise using concise expressions. 
* Vectorized operations and Universal Functions(ufuncs) reduce the need for explicit Python loops
* Broadcasting allows arithmetic operations between arrays of compatible shapes. 

## Importing NumPy

```py
import numpy as np

print(np.__version__)
```

## Applications of NumPy

* Data Science and Data Analytics
* Machine Learning
* Artificial Intelligence.
* Scientific Computing
* Mathematical and Matrix Computations. 

### <strong>Note </strong>
NumPy is preferred over Python lists because it provides faster numerical operations, better memory efficiency, vectorized computations and built-in mathematical functions.


## What to write

* Creation of Numpy Array
* Comparision with Python List
* MultiD Array
* Mixed Data type (Auto type casting or promote)
* Specifying dtype

```py
x = np.array([1, 2, 3, 4], dtype="float32")
print(x)
print(type(x))
print(x.dtype)

```

## Creating Arrays from Scratch

|   Routine     |           Purpose                              | Example                           | 
| -----------   | ---------------------------------------------- | -------------------------         |
| np.zeros()    | Creates an array filled with zeros             | np.zeros(10, dtype="int")         |
| np.ones()     | Creates an array of elements filled with 1     | np.ones(10, dtype="int")          |  
| np.full()     | Creates am array filled with a specified value | np.full((3, 4), 3.13)         
| np.arrange()  | Creates a sequence with a step value           | np.arrange(0, 20, 2)             |
| np.linespace() |  Create an array of five values evenly spaced between 0 and 1| np.linespace(0, 1, 5)|
| np.random.random()| Creates uniformly distributed random values| np.random.random((3, 3)) |
| np.random.normal()| Crates normally distributed random values uses mean and standard deviation| np.random.normal(0, 1, (3, 3))|
| np.random.randint()| Creates array of random integers | np.randint(0, 10, (3, 3))|
| np.eye()| Creates an identity matrix| np.eye(3) |

## NumPy Datatypes

### Boolean 
* bool_

### Signed Integer
* int8
* int16
* int32
* int64 (by default NumPy arrays are of int64 format means 8 bytes for element)

### Unsigned Integer
* uint8
* uint16
* uint32
* uint64

### Floating point 

* float16
* float32
* float64

### Complex

* complex64
* complex128

## NumPy Attributes

| Attribute |  Meaning | 
| --------- | -------- |
| dtype | Data type of the array elements |
| itemsize | Number of bytes used by each element |
| nbytes (size x itemsize) | Total number of bytes used by the array data |
| size | Total number of elements in the array
| shape | Size of the array along each dimension
| ndim  | Number of dimensions

### Example: 

```py
import numpy as np

x = np.random.randint(0, 10, size=6)
y = np.random.randint(0, 10, size=(3, 4))
z = np.random.randint(0, 10, size=(3, 4, 5))

print(x)
print(y)
print(z)

```

```output
3, 5, 1, 3, 4, 5

array(
    [2, 1, 3, 4],
    [9, 8, 1, 2],
    [7, 3, 2, 1]
)
```

<br>

## Array Indexing
```py
print(x[1])
print(x[-1])
print(y[0][1])
```
<br>

## Array Slicing and Subarrays

Array slicing extracts a range of elements. The general syntax is: 

X[start: stop: step]

Expression | Meaning for x = np.arange(10)
---------  | -----------------------------
x[:5] | First five elements
x[4:7] | Elements at indices 4, 5 and 6
x[5:] | Elements from index 5 to the end
x[::2] | Every other element, beginning at index 0
x[1::2] | Every other element, beginning at index 1
x[::-1] | Array reversed
x[5::-2] | Every second element backwards starting at index 5

<br>

## Multidimensional Slicing

The colon ':' means 'take the whole dimension' when used without explicit start/stop values.


array([
[12, 5, 2, 4],
[7, 6, 8, 8],
[1, 6, 7, 7]]
)

Syntax:

x[row_start:row_end, column_start:column_end]

<br>

## Subarrays as no-copy views
When we create a subarray using slicing in NumPy, it usually creates a view of the original array rather than creating a completely new copy. A view is a new way of accessing the existing array's data without creating a separate copy of that data.

```py 
import numpy as np

x = np.array([
    [12, 5, 2, 4],
    [7, 6, 8, 8],
    [1, 6, 7, 7]
])

sub = x[:2, :2]

print(sub)
```

```output
[[12  5]
 [ 7  6]]
```

Here, sub is a view of the original array x.


Changing the view also changes the original array so we use .copy() to the sub

print(np.shares_memory(x, sub)) would give boolean expression

<br>

## Reshaping Arrays
reshape() chages the shape or dimensions of an array without changing the underlying sequence of the data. the total number of elements must remain the same. Important rule is that we cannot reshape an array into a shape that requires different no. of elements. 

new_rows x new_columns = No. of elements

```py
x = np.array([1, 2, 3, 4, 5, 6])

x1 = np.reshape(2, 3) # 2 x 3 = 6 valid
x2 = np.reshape(3, 2) # 3 x 2 = 6 valid
x3 = np.reshape(3, 3) # 3 x 3 = 9, not valid and gives error

row = x.reshape(1, 3)
column = x.reshape(3, 1)


#using np.newaxis

rows = x[np.newaxis, :]
columns = x[:, np.newaxis]
```

Newaxis is useful when we want to add a dimension without explicitily specifying the complete new shape. 

<br>

## Concatenation and Stacking
Concatenation combines arrays along with an existing axis. We will look into np.concatenate(), np.vstack(), np.hstack(), and np.dstack(). <code>axis</code> attribute tells where to join, either row or column side with values for row is 0, for column is 1

### Concatenating 1d is simple:

```py
x = np.array([1, 2, 3])
y = np.array([2, 1, 1])

print(np.concatenate([x, y]))

```

### 1. Vertical Stack
Similar to axis = 0
result = np.vstack((a, b))

### 2. Horizonatal Stack
Similar to axis = 1
result = np.hstack((a, b))

### 3. Depth Stack
combines arrays in third axis for suitable arrays.
result = np.dstack((a, b))


<br>
## Spliting Arrays
Dividing a singal array into multiple smaller arrays.

### 1. np.split()

np.split(array, indices_or_sections, axis)

ex: 

```py
x = np.array([1, 2, 3, 4, 5, 6])
result = np.split(x, 3)

```

```output
[1, 2], [3, 4], [5, 6]
```

### Splitting at specific positions

Types: 

1. Simple split
2. Vertical split
3. Horizontal split

rules: No of elements = split equal size
```py
x = np.array([10, 20, 30, 40, 50, 60])

result = np.split(x, [2, 4])

print(result)
```

```output
[10, 20],
[30]
```

## Universal 