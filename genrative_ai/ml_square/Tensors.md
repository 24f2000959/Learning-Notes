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


# high-dimensional tensor
t = torch.tensor([[[1, np.sqrt(2)],
                   [3, 4.56]],

                  [[2, np.sqrt(2)],
                   [34, 8.54]]])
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


---high-dimensional tensor---
tensor([[[ 1.0000,  1.4142],
         [ 3.0000,  4.5600]],

        [[ 2.0000,  1.4142],
         [34.0000,  8.5400]]], dtype=torch.float64)
3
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
  eg : tensor([[[ 1.0000,  1.4142],
               [ 3.0000,  4.5600]],
      
              [[ 2.0000,  1.4142],
               [34.0000,  8.5400]]],)
#`[[[` --> its 3-dimensional tensor 
```

## 1.2 Tensor(indexing and slicing) 
