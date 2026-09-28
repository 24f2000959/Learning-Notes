# 1 Tensor

<div align="center">
  <img src="image/image_1.png"> 
</div>

### Question: How to create a tensor?

- Using `torch.tensor(..., dtype)` and enter a list, or nested list, or NumPy array, or even a scalar to it
- `dtype` denotes the data type of the elements in the tensor
- If `dtype` is not entered by the user, then it is inferred automatically from the input

```python
import numpy as np 
import torch

# 0-dimensional tensor
a = torch.tensor(7)
b = torch.tensor(5.67)
c = torch.tensor(np.sqrt(2))
print(a, b, c, sep='\n')


# 1-dimensional tensor
# v = torch.tensor(np.array([1, 2, 3, 4, 5.6, np.sqrt(5)])) or
v = torch.tensor([1, 2, 3, 4, 5.6, np.sqrt(5)])
print(v)
print(v.ndim)


# 2-dimensional tensor
""" m = torch.tensor(np.array([[1, np.sqrt(2)],
                               [3, 4.56]])) """
m = torch.tensor([[1, np.sqrt(2)],
                  [3, 4.56]])
print(m)
print(m.ndim)


# 3-dimensional tensor
t = torch.tensor([[[1, 7],
                   [3, 4]],

                  [[2, 5],
                   [4, 8]]])
print(t)
print(t.ndim)


# 4-dimensional tensor
t = torch.tensor([[[[1, 2],
                    [7, 4]],

                   [[2, 5],
                    [9, 8]],

                  [[[4, 6],
                    [7, 2]],

                   [[5, 9],
                    [2, 5]]]])

print(t)
print(t.ndim)
```
output:
```text
---0-dimensional tensor---
tensor(7)
tensor(5.6700)
tensor(1.4142, dtype=torch.float64)


---1-dimensional tensor---
tensor([1.0000, 2.0000, 3.0000, 4.0000, 5.6000, 2.2361], dtype=torch.float64)
1


---2-dimensional tensor---
tensor([[1.0000, 1.4142],
        [3.0000, 4.5600]], dtype=torch.float64)
2


---3-dimensional tensor---
tensor([[[ 1.0000,  1.4142],
         [ 3.0000,  4.5600]],

        [[ 2.0000,  1.4142],
         [34.0000,  8.5400]]], dtype=torch.float64)
3


---4-dimensional tensor---
t = torch.tensor([[[[1, 2],
                    [7, 4]],

                   [[2, 5],
                    [9, 8]],

                  [[[4, 6],
                    [7, 2]],

                   [[5, 9],
                    [2, 5]]]])

4
```

### Question: How to check the data type of the tensor?

```python
print(a.dtype, b.dtype, c.dtype, sep='\n')
```
output:
```
torch.int64
torch.float32
torch.float64
```

### Question: How to know the dimension and shape of the tensor?

- The rank/dimension of the tensor can be known by using `.ndim` attribute . eg : `print(a.ndim, b.ndim, c.ndim)`
- The shape of the tensor can be known by using `.shape` attribute
- count square brackets`[` to know the dimenstion
```python
  eg1: tensor([[[ 1.0000,  1.4142],
                [ 3.0000,  4.5600]],
      
               [[ 2.0000,  1.4142],
                [34.0000,  8.5400]]],)
#`[[[` --> its 3-dimensional tensor

eg2: torch.tensor([[[[1, 2],
                     [7, 4]],

                    [[2, 5],
                     [9, 8]],

                   [[[4, 6],
                     [7, 2]],

                    [[5, 9],
                     [2, 5]]]])
#`[[[[` --> its 4-dimensional tensor
```

## summary
<h3>1.) 2-dimensional tensor = matrix</h3>
<div align="center">
      <img src="image/image_2.png">
</div>
<h3>2.) 3-dimensional tensor = multiple-matrix</h3>
<div align="center">
      <img src="image/image_3.png">
</div>
<h3>3.) 4-dimensional tensor = multiple-tensor-multiple-matrix</h3>
<div align="center">
      <img src="image/image_4.png">
</div>
<h3>4.) tricks to find dimension </h3>
<div align="center">
      <img src="image/image_5.png">
</div>



## 1.2 Tensor(indexing or slicing)  and flip(), clone() methods
### 1.2.1 slicing/indexing 3-dimensional tensor 
```python
t = torch.tensor([[[1, 2, 3],
                   [3, 4, 6]],

                  [[1, 2, 5],
                   [3, 4, 9]]], dtype=torch.float64)

print(t[0, 0, 1])
    """
        0 --> first matrix
        0 --> first raw
        1 --> 2nd column
    """


print(t[1, 1, -1].item())
    """
        1 --> 2nd matrix
        1 --> 2nd raw
        -1 --> last column
        .items() --> prints only number
    """
```
output :
```text
tensor(2., dtype=torch.float64)
9.0
```
### 1.2.2 slicing/indexing two 3-dimensional tensor (or 4-dimensinal tensor)
```python
t = torch.tensor([[[[1, 2, 3],
                    [2, 4, 1]],

                   [[6, 5, 8],
                    [4, 7, 3]],

                  [[[6, 5, 3],
                    [3, 6, 3]],

                   [[1, 2, 5],
                    [3, 4, 9]]], dtype=torch.float64)


print(t[0, 1, 0, 0])
  """
      0 --> firts tensor
      1 --> 2nd matrix
      0 --> first row
      0 --> first column
  """


print(t[-1, 1, 0, -1])
  """
      -1 --> last tensor
      1 --> 2nd matrix
      0 --> first row
      -1 --> last column
  """
```
output :
```
tensor(6., dtype=torch.float64)
tensor(5., dtype=torch.float64)
```

### 1.2.3 slicing/indexing 2-dimensional tensor
- `t[row_slice, column_slice]`
- In general `start:stop:step`
```python
# slicing on a 2D tensor
t = torch.tensor([[0, 1, 2, 3],
                   [4, 5, 6, 7],
                   [8, 9, 10, 11]])

# select 2nd row to last row, all columns
print(t[1:, :])

# select 2nd row to last row, all column except last column
#similar to python **start:stop:step** is excluded 
print(t[1:, :-1])

# select 1st and 3rd row, 2nd and 4th column
print(t[::2, 1::2])
```
output :
```
# select 2nd row to last row, all columns
t = torch.tensor([[4, 5, 6, 7],
                  [8, 9, 10, 11]])


# select 2nd row to last row, all column except last column
t = torch.tensor([[4, 5, 6],
                  [8, 9, 10]])


# select 1st and 3rd row, 2nd and 4th column
t = torch.tensor([[1, 3],
                  [9, 11]])
```

### 1.2.3 flip() --> flipping rows and columns
- **column flip -->** last column comes first and first column goes last
- **row flip -->** last row comes first and first row goes last

```python
t = torch.tensor([[0, 1, 2, 3],
                   [4, 5, 6, 7],
                   [8, 9, 10, 11]])


# row flip
print(t.flip(dims=[0]))

# columns flip
print(t.flip(dims=[1]))

# Both rows and columns flip
print(t.flip(dims=[0, 1]))
```
output :
```
# row flip
tensor([[ 8,  9, 10, 11],
        [ 4,  5,  6,  7],
        [ 0,  1,  2,  3]])


# columns flip
tensor([[ 3,  2,  1,  0],
        [ 7,  6,  5,  4],
        [11, 10,  9,  8]])

# Both rows and columns flip
tensor([[11, 10,  9,  8],
        [ 7,  6,  5,  4],
        [ 3,  2,  1,  0]])
```

### 1.2.4 Clone
**why do we need clone ?**
- sliced tensors share same storage storage
- eg:
```python
# sliced tensors share storage
t = torch.tensor([[0, 1, 2, 3],
                   [4, 5, 6, 7],
                   [8, 9, 10, 11]])

s = t[0::2, 1::2]

s[0, 1] = 999

print(s)
print(t)
```
output : 
```
tensor([[  1, 999],
        [  9,  11]])

tensor([[  0,   1,   2, 999],
        [  4,   5,   6,   7],
        [  8,   9,  10,  11]])
```
**- so clone method create a deep copy of the tensor .**
**- so to prevent this we use .clone() method**
```python
s = t[0::2, 1::2].clone()
```

### 1.2.5 another method of slicing/indexing of 3-d tensor 
```python
t = torch.tensor([[[[1, 2, 3],
                    [2, 4, 1]],

                   [[6, 5, 8],
                    [4, 7, 3]]],

                  [[[6, 5, 3],
                    [3, 6, 3]],

                   [[1, 2, 5],
                    [3, 4, 9]]]], dtype=torch.float64)

# How to extract all 2's from tensor ?
# lets first know all the position of 2's using basic method  
# (0, 0, 0, 1), (0, 0, 1, 0), (1, 1, 0, 1)


a1 = [0, 0, 1]
a2 = [0, 0, 1]
a3 = [0, 1, 0]
a4 = [1, 0, 1]

print([a1, a2, a3, a4])

# indexing using list/1D array/1D tensor always returns a 1D tensor
```
output :
```
tensor([2., 2., 2.], dtype=torch.float64)
```
```text
a1, a2, a3, a4 --> means 4 dimensional tensor

a1 = [0, 0, 1]
a2 = [0, 0, 1]
a3 = [0, 1, 0]
a4 = [1, 0, 1]

a1 = 0 dimension
a2 = 1 dimension
a3 = 2 dimension
a4 = 4 dimension

a1[0] = 0 -> first tensor
a2[0] = 0 -> first matrix
a3[0] = 0 -> first row
a4[0] = 1 -> 2nd column

its same as t[0,0,0,1]


a1[1] = 0 -> first tensor
a2[1] = 0 -> first matrix
a3[1] = 1 -> 2nd row
a4[1] = 0 -> first column

its same as t[0,0,1,0]
```

## 1.3 Masking
### Question: How does masking work in PyTorch?

- A boolean tensor is called a `mask`.
- Only elements corresponding to `True` in the mask are selected.
- After masking, the result is always a 1D tensor.
- We can change the elements of the tensor based on the mask.
- Masking returns a copy, but in-place modification can be done.

```python
b = torch.tensor([[True, False],
                  [True, False]])
b.dtype
```
Output :
```
torch.bool
```

### 1.3.1 clipping 
- whatever is bigger than 1, make them 1
- and whatever is smaller than -1, make them -1
```python
torch.manual_seed(22)     # to get same output every time in randn function we use manual_seed()

t = torch.randn(2, 4)
print(t)


# mask
mask = t > 1
print(mask)
print(t[mask])


# clipping to 1 
t[mask] = 1                # Wherever mask is True, replace the corresponding value in t with 1.
print(t)
```
Output:
```
tensor([[ 1.0302, -0.5073, -0.1017,  1.3587],
        [-3.0745, -0.7659,  0.7240,  0.2416]])


----------mask-----------
tensor([[ True, False, False,  True],
        [False, False, False, False]])

tensor([1.0302, 1.3587])    # only prints true value for condition t > 1


------------clipping to 1 ----------------
tensor([[ 1.0000, -0.5073, -0.1017,  1.0000],
        [-3.0745, -0.7659,  0.7240,  0.2416]])      # replace true value for condition t > 1 to 1
```

> clipping more than 2 condition as same time .

```python
torch.manual_seed(22) 
t = torch.randn(2, 4)
print(t)


# clipping both condition  
mask_n = (t < -1)
mask_p = (t > 1)

t[mask_p] = 1
t[mask_n] = -1

print(t)
```
output :
```
tensor([[ 1.0302, -0.5073, -0.1017,  1.3587],
        [-3.0745, -0.7659,  0.7240,  0.2416]])


--------------clipping both condition------------------
tensor([[ 1.0000, -0.5073, -0.1017,  1.0000],
        [-1.0000, -0.7659,  0.7240,  0.2416]])
```
