# Summary

- Scalars are 0-dimensional tensors: A single numerical value, for example $7$ or $5.14$ or $\sqrt{2}$. Mathematically $x \in \mathbb{R}$.

- Vectors are 1-dimensional tensors: A 1D array of numbers for example $[1, 2, 3, 5.6, \sqrt{5}]$. Mathematically, $\mathbf{v} \in \mathbb{R}^n$.

- Matrices are 2-dimensional tensors: A 2D array arranged in rows and columns for example

  $$
  \begin{bmatrix}
  1 & 2 & 3 \\
  4 & 5 & 6
  \end{bmatrix}
  $$

  Mathematically, $M \in \mathbb{R}^{m \times n}$.

- Higher-Order Tensor (Rank $\geq 3$): An $n$-dimensional array. For example,

  $$
  \begin{bmatrix}
  1 & 2 & 3 \\
  4 & 5 & 6
  \end{bmatrix},
  \begin{bmatrix}
  7 & 8 & 9 \\
  10 & 11 & 12
  \end{bmatrix},
  \begin{bmatrix}
  13 & 14 & 15 \\
  16 & 17 & 18
  \end{bmatrix}
  $$

  a 3D tensor $\mathcal{T} \in \mathbb{R}^{c \times h \times w}$ naturally represents an image with channels, height, and width.
