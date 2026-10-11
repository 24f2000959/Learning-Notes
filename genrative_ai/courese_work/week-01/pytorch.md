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
## **5. Specialized Tensor Initialization Methods**
### **5.1 Zero and One Initialization**

**Theoretical Background:**
Zero and one tensors serve crucial roles in deep learning applications:

#### **5.1.1 Zero Tensors**
- **Mathematical representation**: **0** ∈ ℝᵈ¹ˣᵈ²ˣ...ˣᵈⁿ where all elements equal 0
- **Applications**:
  - **Bias initialization**: Starting with zero bias in neural networks
  - **Padding operations**: Adding zero-valued boundaries to tensors
  - **Masking**: Creating attention masks or sequence padding
  - **Memory allocation**: Pre-allocating tensors before filling with computed values

#### **5.1.2 One Tensors**  
- **Mathematical representation**: **1** ∈ ℝᵈ¹ˣᵈ²ˣ...ˣᵈⁿ where all elements equal 1
- **Applications**:
  - **Identity operations**: Creating identity matrices for linear algebra
  - **Normalization**: Serving as multiplicative identity elements
  - **Template creation**: Base tensors for subsequent operations
  - **Testing**: Simplified computations for debugging and validation

code :
```python
  # Create a tensor filled with zeros using torch.zeros()
# The size parameter determines the tensor dimensions
# This is essential for initializing tensors before computation

zeros = torch.zeros(size=(3, 4))  # Create a 3x4 matrix of zeros

print(f"Zero tensor:\n{zeros}")
print(f"Shape: {zeros.shape}")
print(f"Data type: {zeros.dtype}")  # Default is torch.float32
print(f"Device: {zeros.device}")    # Default is CPU
print(f"Total elements: {zeros.numel()}")

# Memory and computational considerations:
print(f"\nTensor properties:")
print(f"Memory usage (bytes): {zeros.element_size() * zeros.numel()}")
print(f"Is contiguous in memory: {zeros.is_contiguous()}")
print(f"Requires gradient: {zeros.requires_grad}")

# Common use cases for zero tensors:
# 1. Neural network bias initialization: bias = torch.zeros(output_features)
# 2. Attention masks: mask = torch.zeros(seq_len, seq_len)
# 3. Gradient accumulation: grad_accumulator = torch.zeros_like(parameter)
# 4. Batch processing placeholders: batch_data = torch.zeros(batch_size, features)

# Mathematical verification:
print(f"\nMathematical properties:")
print(f"Sum of all elements: {torch.sum(zeros).item()}")
print(f"Mean of all elements: {torch.mean(zeros).item()}")
print(f"Standard deviation: {torch.std(zeros).item()}")

zeros, zeros.dtype
```
output : 
```
Zero tensor:
tensor([[0., 0., 0., 0.],
        [0., 0., 0., 0.],
        [0., 0., 0., 0.]])
Shape: torch.Size([3, 4])
Data type: torch.float32
Device: cpu
Total elements: 12

Tensor properties:
Memory usage (bytes): 48
Is contiguous in memory: True
Requires gradient: False

Mathematical properties:
Sum of all elements: 0.0
Mean of all elements: 0.0
Standard deviation: 0.0
(tensor([[0., 0., 0., 0.],
         [0., 0., 0., 0.],
         [0., 0., 0., 0.]]),
 torch.float32)
```
code :
```python
# Create a tensor filled with ones using torch.ones()
# Similar to zeros, but all elements are initialized to 1.0
# Useful for multiplicative identity operations and normalization

ones = torch.ones(size=(3, 4))  # Create a 3x4 matrix of ones

print(f"Ones tensor:\n{ones}")
print(f"Shape: {ones.shape}")
print(f"Data type: {ones.dtype}")  # Default is torch.float32
print(f"Device: {ones.device}")

# Mathematical properties of ones tensor:
print(f"\nMathematical analysis:")
print(f"Sum of all elements: {torch.sum(ones).item()}")  # Should equal total elements
print(f"Product of all elements: {torch.prod(ones).item()}")  # Should equal 1.0
print(f"Mean of all elements: {torch.mean(ones).item()}")  # Should equal 1.0
print(f"L2 norm: {torch.norm(ones).item():.4f}")  # Square root of number of elements

# Practical applications:
# 1. Identity matrix creation: I = torch.eye(n) or torch.ones(n,n) with modifications
# 2. Masking operations: valid_mask = torch.ones(sequence_length)
# 3. Weight initialization scaling: weights = torch.ones(shape) * init_scale
# 4. Attention mechanisms: attention_weights = torch.ones(num_heads, seq_len, seq_len)

# Computational efficiency note:
# Both zeros() and ones() are optimized operations that don't require
# element-by-element assignment, making them very fast for large tensors

ones, ones.dtype
```
output :
```
Ones tensor:
tensor([[1., 1., 1., 1.],
        [1., 1., 1., 1.],
        [1., 1., 1., 1.]])
Shape: torch.Size([3, 4])
Data type: torch.float32
Device: cpu

Mathematical analysis:
Sum of all elements: 12.0
Product of all elements: 1.0
Mean of all elements: 1.0
L2 norm: 3.4641
(tensor([[1., 1., 1., 1.],
         [1., 1., 1., 1.],
         [1., 1., 1., 1.]]),
 torch.float32)
```
### **5.2 Random Tensor Generation**

**Theoretical Foundation:**
Random tensors are fundamental in machine learning for:

1. **Parameter Initialization**: Breaking symmetry in neural networks
2. **Stochastic Processes**: Modeling uncertainty and variability  
3. **Data Augmentation**: Creating synthetic training examples
4. **Monte Carlo Methods**: Approximating complex probability distributions

#### **5.2.1 Uniform Random Distribution**

The [`torch.rand()`](https://pytorch.org/docs/stable/generated/torch.rand.html) function generates tensors with values sampled from a uniform distribution over the interval [0, 1):

**Mathematical representation**: X ~ U(0,1)
- **Probability density function**: f(x) = 1 for x ∈ [0,1), 0 otherwise
- **Mean**: μ = 0.5
- **Variance**: σ² = 1/12 ≈ 0.083

code :
```python
# Create a tensor with random values from uniform distribution [0, 1)
# Random tensors are crucial for neural network weight initialization
# They help break symmetry and enable effective learning

random_tensor = torch.rand(size=(3, 4))  # 3x4 matrix with random values

print(f"Random tensor:\n{random_tensor}")
print(f"Shape: {random_tensor.shape}")
print(f"Data type: {random_tensor.dtype}")

# Statistical analysis of the random tensor:
print(f"\nStatistical properties:")
print(f"Minimum value: {torch.min(random_tensor).item():.6f}")
print(f"Maximum value: {torch.max(random_tensor).item():.6f}")
print(f"Mean value: {torch.mean(random_tensor).item():.6f}")  # Should be ~0.5
print(f"Standard deviation: {torch.std(random_tensor).item():.6f}")  # Should be ~0.289

# Theoretical vs. empirical comparison:
# For uniform distribution U(0,1): theoretical_mean = 0.5, theoretical_std = 1/√12 ≈ 0.289
theoretical_std = 1.0 / (12**0.5)
print(f"Theoretical std for U(0,1): {theoretical_std:.6f}")

# Applications in deep learning:
# 1. Weight initialization: weights = torch.rand(input_size, output_size) * scale
# 2. Dropout simulation: dropout_mask = (torch.rand(size) > dropout_rate).float()
# 3. Data augmentation: noise = torch.rand(data.shape) * noise_level
# 4. Monte Carlo sampling: samples = torch.rand(num_samples, dimensions)

# Note: Each execution will produce different values due to randomness
# This is essential for stochastic training processes in machine learning

random_tensor, random_tensor.dtype
```
output :
```
Random tensor:
tensor([[0.5607, 0.0444, 0.4183, 0.7015],
        [0.4447, 0.5234, 0.1832, 0.2898],
        [0.5075, 0.8066, 0.1623, 0.8025]])
Shape: torch.Size([3, 4])
Data type: torch.float32

Statistical properties:
Minimum value: 0.044396
Maximum value: 0.806584
Mean value: 0.453747
Standard deviation: 0.248735
Theoretical std for U(0,1): 0.288675
(tensor([[0.5607, 0.0444, 0.4183, 0.7015],
         [0.4447, 0.5234, 0.1832, 0.2898],
         [0.5075, 0.8066, 0.1623, 0.8025]]),
 torch.float32)
```
code: 
```python
# Create a random tensor with image-like dimensions
# Common computer vision tensor shape: (height, width, channels)
# This simulates a standard 224x224 RGB image used in many CV models

random_image_size_tensor = torch.rand(size=(224, 224, 3))

print(f"Image tensor shape: {random_image_size_tensor.shape}")
print(f"Number of dimensions: {random_image_size_tensor.ndim}")
print(f"Total elements: {random_image_size_tensor.numel():,}")  # Format with commas

# Memory analysis for large tensors:
element_size = random_image_size_tensor.element_size()  # Bytes per element
total_memory = random_image_size_tensor.numel() * element_size
print(f"\nMemory analysis:")
print(f"Bytes per element: {element_size}")
print(f"Total memory usage: {total_memory:,} bytes ({total_memory/1024/1024:.2f} MB)")

# Dimension interpretation for computer vision:
height, width, channels = random_image_size_tensor.shape
print(f"\nImage properties:")
print(f"Height: {height} pixels")
print(f"Width: {width} pixels")
print(f"Channels: {channels} (RGB color channels)")
print(f"Total pixels: {height * width:,}")

# Standard image formats in deep learning:
# - ImageNet standard: 224x224x3 (this example)
# - CIFAR-10: 32x32x3
# - MNIST: 28x28x1 (grayscale)
# - High-resolution: 512x512x3 or larger

# Note: In practice, we often use (C, H, W) format for PyTorch models
# This tensor uses (H, W, C) format, which is common for data loading

random_image_size_tensor.shape, random_image_size_tensor.ndim
```
output :
```
Image tensor shape: torch.Size([224, 224, 3])
Number of dimensions: 3
Total elements: 150,528

Memory analysis:
Bytes per element: 4
Total memory usage: 602,112 bytes (0.57 MB)

Image properties:
Height: 224 pixels
Width: 224 pixels
Channels: 3 (RGB color channels)
Total pixels: 50,176
(torch.Size([224, 224, 3]), 3)
```
### **5.3 Creating a range and tensors like**

Sometimes you might want a range of numbers, such as 1 to 10 or 0 to 100.

`torch.arange(start, end, step)`

Where:
* `start` = start of range (e.g. 0)
* `end` = end of range (e.g. 10)
* `step` = how many steps in between each value (e.g. 1)

code :
```python
# Create a range of values 0 to 10
zero_to_ten = torch.arange(start=0, end=10, step=1)
zero_to_ten
```
output :
```
tensor([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```
Sometimes you might want one tensor of a certain type with the same shape as another tensor.

For example, a tensor of all zeros with the same shape as a previous tensor.

To do so you can use [`torch.zeros_like(input)`](https://pytorch.org/docs/stable/generated/torch.zeros_like.html) or [`torch.ones_like(input)`](https://pytorch.org/docs/1.9.1/generated/torch.ones_like.html) which return a tensor filled with zeros or ones in the same shape as the `input` respectively.

code :
```python
# Can also create a tensor of zeros similar to another tensor
ten_zeros = torch.zeros_like(input=zero_to_ten) # will have same shape
ten_zeros
```
output :
```
tensor([0, 0, 0, 0, 0, 0, 0, 0, 0, 0])
```
### **5.4 Tensor datatypes**

There are many different [tensor datatypes available in PyTorch](https://pytorch.org/docs/stable/tensors.html#data-types).

Generally if you see `torch.cuda` anywhere, the tensor is being used for GPU (since Nvidia GPUs use a computing toolkit called CUDA).

The most common type (and generally the default) is `torch.float32` or `torch.float`. But there's also 16-bit floating point (`torch.float16` or `torch.half`) and 64-bit floating point (`torch.float64` or `torch.double`). There's also 8-bit, 16-bit, 32-bit and 64-bit integers.

**Note:** An integer is a flat round number like `7` whereas a float has a decimal `7.0`.


**Resources:**
  * See the [PyTorch documentation for a list of all available tensor datatypes](https://pytorch.org/docs/stable/tensors.html#data-types).
  * Read the [Wikipedia page for an overview of what is precision in computing](https://en.wikipedia.org/wiki/Precision_(computer_science)).

Let's see how to create some tensors with specific datatypes. We can do so using the `dtype` parameter.

code :
```
# Default datatype for tensors is float32
float_32_tensor = torch.tensor([3.0, 6.0, 9.0],
                               dtype=None, # defaults to None, which is torch.float32 or whatever datatype is passed
                               device=None, # defaults to None, which uses the default tensor type
                               requires_grad=False) # if True, operations performed on the tensor are recorded

float_32_tensor.shape, float_32_tensor.dtype, float_32_tensor.device
```
output :
```
(torch.Size([3]), torch.float32, device(type='cpu'))
```
## **6 Manipulating tensors**
In deep learning, data (images, text, video, audio, protein structures, etc) gets represented as tensors.

A model learns by investigating those tensors and performing a series of operations on tensors to create a representation of the patterns in the input data.

These operations are often a wonderful dance between:
* Addition
* Subtraction
* Multiplication (element-wise)
* Division
* Matrix multiplication

### **6.1 Basic operations**

Let's start with a few of the fundamental operations, addition (`+`), subtraction (`-`), mutliplication (`*`).
