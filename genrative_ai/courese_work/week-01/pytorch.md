<div align="center">
  <h1>Pytorch</h1>
</div>

## **2. Environment Setup and Library Imports**
### **2.1 Installation Requirements**

**Local Installation Prerequisites:**
Before executing code in this tutorial locally, ensure PyTorch is properly installed following the [official PyTorch installation guide](https://pytorch.org/get-started/locally/). The installation process varies based on your operating system, Python version, and desired CUDA support.

**Cloud Environment:**
For **Google Colab** users, PyTorch and associated libraries are pre-installed and ready for use.

### **2.2 Compatibility Notes**

- **Python Version**: Python 3.7 or higher recommended
- **CUDA Support**: Optional but recommended for GPU acceleration
- **Memory Requirements**: Minimum 4GB RAM for basic operations
- **Dependencies**: NumPy, Matplotlib (for visualization examples)

### **2.3 Library Import and Version Verification**

We begin by importing the PyTorch library and verifying the installed version. This step ensures compatibility and helps with debugging potential version-specific issues.

code:
```python
# Import the PyTorch library
# PyTorch is the primary library for tensor operations and deep learning
import torch

# Display the PyTorch version
# This is crucial for ensuring compatibility with code examples
# Different PyTorch versions may have slight API differences
print(f"PyTorch Version: {torch.__version__}")
```
output:
```
PyTorch Version: 2.11.0+cu130
```

### **2.4 Additional Libraries**

For this tutorial, we may need additional libraries for data manipulation and visualization. Let's import them as well:

```python
# Import NumPy for numerical operations and interoperability
import numpy as np

# Import Matplotlib for visualization
import matplotlib.pyplot as plt
import matplotlib

# Display the versions for reference
print(f"NumPy Version: {np.__version__}")
print(f"Matplotlib Version: {matplotlib.__version__}")
```

### **2.5 Check for GPU Availability**

Let's check if a CUDA-capable GPU is available for PyTorch to use. This will be important for accelerating computations later in the tutorial:
```python
# Check if CUDA (GPU support) is available
print(f"CUDA available: {torch.cuda.is_available()}")

# If CUDA is available, display information about the GPU
if torch.cuda.is_available():
    print(f"Current CUDA device: {torch.cuda.current_device()}")
    print(f"Device name: {torch.cuda.get_device_name(0)}")
    print(f"Device capabilities: CUDA {torch.cuda.get_device_capability(0)}")
    print(f"Device properties: {torch.cuda.get_device_properties(0)}")
```
## **3. Introduction to Tensors: Mathematical Foundations**
### **3.1 Theoretical Background**

**Tensors constitute the fundamental building blocks of machine learning computations.** In the context of deep learning, tensors serve as the primary data structure for representing:

- **Input data**: Images, text sequences, audio signals, and tabular data
- **Model parameters**: Weights and biases in neural networks
- **Intermediate computations**: Activations and gradients during training
- **Output predictions**: Classification probabilities and regression values

### **3.2 Mathematical Definition**

A tensor **T** of rank **n** (or order **n**) is a mathematical object with **n** indices, where each index can range over a specific dimension. Formally:

**T** ∈ ℝᵈ¹ˣᵈ²ˣ...ˣᵈⁿ

Where:
- **d₁, d₂, ..., dₙ** represent the size of each dimension
- **n** is the rank/order of the tensor
- **ℝ** denotes the set of real numbers (though tensors can contain other data types)

### **3.3 Computational Significance**

Tensors enable efficient computation through:

1. **Vectorization**: Operations on entire arrays rather than individual elements
2. **Parallelization**: GPU acceleration for simultaneous computations
3. **Automatic Differentiation**: Gradient computation for optimization algorithms
4. **Memory Efficiency**: Optimized storage and access patterns

### **3.4 Data Representation Through Tensors**

**Tensors provide a unified mathematical framework for representing diverse data types in numerical form.** This numerical representation is essential because machine learning algorithms operate exclusively on numerical data.

#### **3.4.1 Image Representation Example**

Consider a color image representation as a 3-dimensional tensor with shape `[channels, height, width]`:

- **Channels (C)**: Color information (typically 3 for RGB: Red, Green, Blue)
- **Height (H)**: Vertical resolution in pixels  
- **Width (W)**: Horizontal resolution in pixels

For example, a standard image might have shape `[3, 224, 224]`, representing:
- **3 color channels** (RGB)
- **224 pixels** in height
- **224 pixels** in width
- **Total elements**: 3 × 224 × 224 = 150,528 numerical values

![Tensor representation of an image showing the breakdown into color channels and spatial dimensions](https://raw.githubusercontent.com/mrdbourke/pytorch-deep-learning/main/images/00-tensor-shape-example-of-image.png)

*Figure 3.1: Transformation of visual data into tensor representation for computational processing.*
*Source: learnpytorch.io*

#### **3.4.2 Data Type Implications**

The choice of tensor dimensions and data organization significantly impacts:
- **Memory consumption**: Higher dimensions require more storage
- **Computational complexity**: More dimensions increase operation costs
- **Model architecture design**: Network layers must match tensor shapes
- **Training efficiency**: Optimal batch sizes depend on tensor dimensions

## 4 Tensor creation and intialization 
```python
# Import the PyTorch library
import torch

import numpy as np

# Display the PyTorch version
print(f"PyTorch Version: {torch.__version__}")
```
### 4.1 Theoretical Framework

Tensor creation forms the foundation of any deep learning workflow, providing mechanisms to:

1. Initialize data structures for inputs, parameters, and outputs
2. Control numerical precision through data type specification
3. Optimize memory usage through appropriate tensor sizing
4. Ensure model reproducibility through deterministic initialization

### 4.2 Creating Tensors from Python Data Structures

The most direct method to create tensors is from Python data structures like lists:
```python
# Create tensors from Python data structures

# Scalar (0-dimensional tensor)
scalar_tensor = torch.tensor(7)

# Vector (1-dimensional tensor)
vector_tensor = torch.tensor([1, 2, 3, 4, 5])

# Matrix (2-dimensional tensor)
matrix_tensor = torch.tensor([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])

# 3-dimensional tensor
tensor_3d = torch.tensor([
    [[1, 2], [3, 4]],
    [[5, 6], [7, 8]]
])

# Print tensor properties
print(f"Scalar: {scalar_tensor}, shape: {scalar_tensor.shape}, dimensions: {scalar_tensor.dim()}")
print(f"Vector: {vector_tensor}, shape: {vector_tensor.shape}, dimensions: {vector_tensor.dim()}")
print(f"Matrix:\n{matrix_tensor}\nshape: {matrix_tensor.shape}, dimensions: {matrix_tensor.dim()}")
print(f"3D Tensor:\n{tensor_3d}\nshape: {tensor_3d.shape}, dimensions: {tensor_3d.dim()}")
```
### 4.3 Data Type Specification

PyTorch tensors can be created with specific data types using the `dtype` parameter:[cite: 10]

code :
```python
# Create tensors with specified data types

# Float tensor (default is float32)
float_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.float32)

# Double-precision float tensor
double_tensor = torch.tensor([1.0, 2.0, 3.0], dtype=torch.float64)

# Integer tensor
int_tensor = torch.tensor([1, 2, 3], dtype=torch.int32)

# Long integer tensor
long_tensor = torch.tensor([1, 2, 3], dtype=torch.int64)

# Boolean tensor
bool_tensor = torch.tensor([True, False, True], dtype=torch.bool)

# Print data types and memory usage
print(f"Float32 tensor: {float_tensor.dtype}, bytes per element: {float_tensor.element_size()}")
print(f"Float64 tensor: {double_tensor.dtype}, bytes per element: {double_tensor.element_size()}")
print(f"Int32 tensor: {int_tensor.dtype}, bytes per element: {int_tensor.element_size()}")
print(f"Int64 tensor: {long_tensor.dtype}, bytes per element: {long_tensor.element_size()}")
print(f"Boolean tensor: {bool_tensor.dtype}, bytes per element: {bool_tensor.element_size()}")
```
output :
```
Float32 tensor: torch.float32, bytes per element: 4
Float64 tensor: torch.float64, bytes per element: 8
Int32 tensor: torch.int32, bytes per element: 4
Int64 tensor: torch.int64, bytes per element: 8
Boolean tensor: torch.int32, bytes per element: 1
```
### 4.4 Creating Tensors from NumPy Arrays

PyTorch integrates seamlessly with NumPy, allowing conversion between tensors and NumPy arrays:

code :
```python
# Create a NumPy array
np_array = np.array([[1, 2, 3], [4, 5, 6]])

# Convert NumPy array to PyTorch tensor
tensor_from_numpy = torch.from_numpy(np_array)

# Print original array and converted tensor
print(f"NumPy array:\n{np_array}\ndtype: {np_array.dtype}")

print(f"\nPyTorch tensor from NumPy:\n{tensor_from_numpy}\ndtype: {tensor_from_numpy.dtype}")

# Demonstrate shared memory (changes to one affect the other)
np_array[0, 0] = 100
print(f"\nAfter modifying NumPy array:")
print(f"NumPy array:\n{np_array}")
print(f"PyTorch tensor:\n{tensor_from_numpy}")
```
output :
```
NumPy array:
[[1 2 3]
 [4 5 6]]
dtype: int64

PyTorch tensor from NumPy:
tensor([[1, 2, 3],
        [4, 5, 6]])
dtype: torch.int64

After modifying NumPy array:
NumPy array:
[[100   2   3]
 [  4   5   6]]
PyTorch tensor:
tensor([[100,   2,   3],
        [  4,   5,   6]])
```
### 4.5 Creating Empty, Ones, and Zeros Tensors

PyTorch provides factory functions to create tensors with specific fill values:

code : 
```python
# Create tensors with specific values

# Zeros tensor (3x3 matrix filled with zeros)
zeros_tensor = torch.zeros(3, 3)

# Ones tensor (2x4 matrix filled with ones)
ones_tensor = torch.ones(2, 4)

# Empty tensor (uninitialized memory, values are whatever was in memory)
empty_tensor = torch.empty(2, 2)

# Tensor filled with a specific value (3x2 matrix filled with 42)
filled_tensor = torch.full((3, 2), 42)

# Print created tensors
print(f"Zeros tensor:\n{zeros_tensor}")

print(f"\nOnes tensor:\n{ones_tensor}")

print(f"\nEmpty tensor (uninitialized values):\n{empty_tensor}")

print(f"\nTensor filled with 42:\n{filled_tensor}")
```
output : 
```
Zeros tensor:
tensor([[0., 0., 0.],
        [0., 0., 0.],
        [0., 0., 0.]])

Ones tensor:
tensor([[1., 1., 1., 1.],
        [1., 1., 1., 1.]])

Empty tensor (uninitialized values):
tensor([[0.0000e+00, 1.5554e-43],
        [1.0267e-08, 1.3310e+22]])

Tensor filled with 42:
tensor([[42, 42],
        [42, 42],
        [42, 42]])
```
### 4.6 Creating Tensors with Sequential Values

PyTorch provides functions to create tensors with sequential or evenly spaced values:

code : 
```python
# Create sequential tensors

# Arrange values from 0 to 9
range_tensor = torch.arange(0, 10)

# Arrange values from 0 to 9 with step
step_tensor = torch.arange(0, 10, 2)

# Linear spacing: 5 values evenly spaced between 0 and 1
linear_tensor = torch.linspace(0, 1, 5)

# Logarithmic spacing: 5 values logarithmically spaced between 10^1 and 10^4
log_tensor = torch.logspace(1, 4, 5)

# Print sequential tensors
print(f"Range tensor: {range_tensor}")
print(f"Step tensor: {step_tensor}")
print(f"Linear spacing: {linear_tensor}")
print(f"Logarithmic spacing: {log_tensor}")
```
output:
```
Range tensor: tensor([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
Step tensor: tensor([0, 2, 4, 6, 8])
Linear spacing: tensor([0.0000, 0.2500, 0.5000, 0.7500, 1.0000])
Logarithmic spacing: tensor([   10.0000,    56.2341,   316.2278,  1778.2794, 10000.0000])
```
### 4.7 Creating Identity Matrices

The identity matrix is an important concept in linear algebra and neural networks:

code:
```python
# Create identity matrices

# 3x3 identity matrix (ones on the diagonal, zeros elsewhere)
identity_matrix = torch.eye(3)

# 2x4 identity-like matrix (non-square)
non_square_identity = torch.eye(2, 4)

# Print identity matrices
print(f"3x3 Identity matrix:\n{identity_matrix}")
print(f"\n2x4 Identity-like matrix:\n{non_square_identity}")
```
output : 
```
3x3 Identity matrix:
tensor([[1., 0., 0.],
        [0., 1., 0.],
        [0., 0., 1.]])

2x4 Identity-like matrix:
tensor([[1., 0., 0., 0.],
        [0., 1., 0., 0.]])
```
### 4.8 Creating Diagonal Matrices

PyTorch allows creation of diagonal matrices from vectors:

code : 
```python
# Create a diagonal matrix from a vector
vector = torch.tensor([1, 2, 3])

diagonal_matrix = torch.diag(vector)

# Extract the diagonal from a matrix
matrix = torch.tensor([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

extracted_diagonal = torch.diag(matrix)

# Print results
print(f"Vector: {vector}")
print(f"Diagonal matrix from vector:\n{diagonal_matrix}")
print(f"\nMatrix:\n{matrix}")
print(f"Extracted diagonal: {extracted_diagonal}")
```
output : 
```
Vector: tensor([1, 2, 3])
Diagonal matrix from vector:
tensor([[1, 0, 0],
        [0, 2, 0],
        [0, 0, 3]])

Matrix:
tensor([[1, 2, 3],
        [4, 5, 6],
        [7, 8, 9]])
Extracted diagonal: tensor([1, 5, 9])
```
