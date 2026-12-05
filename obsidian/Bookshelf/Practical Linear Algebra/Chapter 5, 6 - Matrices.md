### Basic type of Matrices :
1. **Square** :  $\mathbb{R}^{N \times N}$
2. **Diagonal** **Matrix** : $\mathbb{R}^{N \times N}$ with just diagonal elements non-zero _==np.diag()==_
3. **Triangular Matrix** : A triangular matrix contains all zeros either above or below the main diagonal. The matrix is called _upper triangular_ if the nonzero elements are above the diagonal and _lower triangular_ if the nonzero elements are below the diagonal. _==np.triu()==_ for upper triangular and _==np.tril()_== for lower triangular
4. **Identity Matrix** : Diagonal Matrix with Diagonal elements 1. _==np.eye()==_
5. **Zeroes**: A Matrix with all elements 0. _==np.zeros()==_
6. **Ones**: Similar to zeroes but 1. _==np.ones()==_
7. **Symmetric Matrix**: $A^T = A$

### Matrix Math:
- **Addition and Subtraction**
	- Element wise operation if 2 matrix are of the same size
- **Shifting a matrix**
	- Shifting a Matrix is not element wise addition. This is adding constant value to the diagonal of A matrix
	- A + $\lambda I$
	- _==A + lambda * np.eye(len(A))_
- **Scaler multiplication**
	- Multiply each element by some scaler
	- $\lambda A$
- **Hadamard multiplication** 
	- Element wise multiplication of 2 Matrices, of same size
	- _==A*B==_ or _==np.multiply(A,B)==_
	- This is not _==A@B==_
- **Standard Matrix Multiplication** 
	- column for first matrix should be same as rows of second matrix
	- eg. N * K and K * M
- **Matrix Vector Multiplication**
	- mutliplying a matrix and a vector is simply matrix multiplication where one ==matrix== is a vector.
	- A matrix can be right-multiplied by a column vector
	- A matrix can be left-multiplied by a row vector
	- _==Av==_ and _==v$^T$A==_ are valid
	- The result of matrix-vector multiplication is always a vector

### Linear Weighted Combinations
In previous [[Chapter 2, 3, 4 - vector]] chapter, we calculated linear weighted combinations by having separate scalars and vectors, and then multiplying them individually. Another way of computing the same is put all the vectors in a Matrix and weights into elements of vector. 

$\lambda_1 v_1 + \lambda_2 v_2 + ... + \lambda_n v_n$ is equivalent to $Av$ . Let dim of each vector be $x$
where $A = [v_1 v_2 ... v_n]$ stacked column wise . Dimension of A will be $x * n$
and $v = [\lambda_1 \lambda_2 ... \lambda_n]^T$ and has dimension $n * 1$

### Geometric Transformation
matrix-vector multiplication becomes a way of rotating and scaling that vector. 
```
M  = np.array([ [2,3],[2,1] ])
x  = np.array([ [1,1.5] ]).T
Mx = M@x
```
As seen in [[Chapter 2, 3, 4 - vector]] chapter we have different basis. We can vizualize this as each column changing the basis of our original vector. More details https://youtu.be/kYB8IZa5AuE?si=LrmZ_IRmjkhAj14W 

$M = \begin{bmatrix} 2 & 3 \\ 2 & 1\end{bmatrix}$ and $x = \begin{bmatrix}1 \\ 1.5 \end{bmatrix}$

$Mx = 1\begin{bmatrix}2\\2\end{bmatrix}+1.5\begin{bmatrix}3\\1\end{bmatrix}=\begin{bmatrix}6.5\\3.5\end{bmatrix}$

I can visualize matrix–vector multiplication by watching what happens to the standard basis vectors. The first column tells me where $(1,0)$ goes, and the second tells me where $(0,1)$ goes. To find where $x$ goes, I combine those transformed basis vectors using the original coordinates of $x$ as weights.

### Transpose
$(a^T)_{i,j}$ = $a_{i,j}$
```
A = np.array([ [3,4,5],[1,2,3] ])
A_T1 = A.T # as method
A_T2 = np.transpose(A) # as function
```

### LIVE EVIL Rule
$(LIVE)^T = E^T V^T I^T L^T$ 
### Creating Symmetric Matrices from Non-symmetric Matrices 
$A^TA$ and $AA^T$ is symmetrical even if $A$ is not symmetrical.
### Matrix Norms (Element Wise)
- **Frobenius norm** : $\lVert M \rVert_{\mathrm{F}}= \sqrt{\sum_{i=1}^{m}\sum_{j=1}^{n} \lvert M_{ij}\rvert^2}$
- This is $l2$ norm of a Matrix
### Matrix Trace and Frobenius Norm
- The _trace_ of a matrix is the sum of its diagonal elements $tr(A)$, exists only for square Matrix
- $$
\lVert A \rVert_{\mathrm{F}}
= \sqrt{\sum_{i=1}^{M} \sum_{j=1}^{N} a_{ij}^{2}}
= \sqrt{\operatorname{tr}\!\left(A^{\top}A\right)}
$$
### Matrix Spaces
Matrix spaces are essentially just linear weighted combinations of different features of a matrix.
#### Column Space
Conceptualize Matrix as a set of column vectors.
We consider the infinity of real-valued scalars instead of working with a specific set of scalars. An infinite number of scalars gives an infinite number of ways to combine a set of vectors. (Give each column a real-valued weight. The column space is the set of vectors you can produce by trying every possible choice of weights)

##### Example 1 - All of $\mathbb{R}^2$

$$
A=\begin{bmatrix}1&1\\3&2\end{bmatrix},
\qquad
\lambda_1\begin{bmatrix}1\\3\end{bmatrix}
+\lambda_2\begin{bmatrix}1\\2\end{bmatrix}
=\begin{bmatrix}\lambda_1+\lambda_2\\3\lambda_1+2\lambda_2\end{bmatrix}.
$$

The two columns point in different directions, so they are **linearly independent**. To see that we can reach any vector $(x,y)$, so x = $\lambda_1 + \lambda_2$ and $y = 3\lambda_1 + 2\lambda_2$, choose $\lambda_1=y-2x$ and $\lambda_2=3x-y$. Substituting these weights gives $(x,y)$.

**Column space:** all of $\mathbb{R}^2$. Its dimension is **2**.

![[column-space-r2-plot.png|423]]

##### Example 2 - A line in $\mathbb{R}^2$

$$
A=\begin{bmatrix}1&2\\3&6\end{bmatrix},
\qquad
\lambda_1\begin{bmatrix}1\\3\end{bmatrix}
+\lambda_2\begin{bmatrix}2\\6\end{bmatrix}
=(\lambda_1+2\lambda_2)\begin{bmatrix}1\\3\end{bmatrix}.
$$

The second column is twice the first, so the columns are **linearly dependent**. Both weights combine into a single scalar $t=\lambda_1+2\lambda_2$. As $t$ varies over all real numbers, the output $(t,3t)$ traces a line.

**Column space:** the line $y=3x$ through the origin. Its dimension is **1**.![[column-space-line-plot.png|360]]
##### Example 3 - A plane in $\mathbb{R}^3$

$$
A=\begin{bmatrix}3&0\\5&2\\1&2\end{bmatrix},
\qquad
\lambda_1\begin{bmatrix}3\\5\\1\end{bmatrix}
+\lambda_2\begin{bmatrix}0\\2\\2\end{bmatrix}
=\begin{bmatrix}3\lambda_1\\5\lambda_1+2\lambda_2\\\lambda_1+2\lambda_2\end{bmatrix}.
$$

Each column has three entries, so the output lives in $\mathbb{R}^3$. The two columns are **linearly independent**, giving two directions of movement. Together, they span a plane through the origin.

From the output coordinates, $x=3\lambda_1$ and $y-z=4\lambda_1$. Eliminating $\lambda_1$ gives the equation of the plane.

**Column space:** the plane $4x=3(y-z)$ in $\mathbb{R}^3$. Its dimension is **2**.
![[column-space-plane-plot.png|366]]
The **number of rows** tells you how many coordinates each output vector has. The **number of linearly independent columns** tells you the dimension of the column space. The ***column space*** is the set of vectors you can reach by combining the columns. Its ***dimension*** is the number of independent directions you need to reach every vector in that set.

#### Row Space
Row space is same as Column space, instead of column vectors we consider the Matrix as stacked up row vectors.

#### Null Space
The column space can be summarized as the following equation.
$Ax = b$
$x$ supplies the weights and $b$ is the vector those weights produce.
The **null** space can be summarized as : 
$Ay = 0$
***Can we find some set of coefficients in such that the weighted combination of columns in produces the zeros vector, not all of which are 0 ?***

**Full-rank** and **full column-rank matrices** have **empty null spaces**, whereas reduced-rank matrices have nonempty (nontrivial) null spaces.

Row Space is orthogonal to Null Space

### Rank
There are several equivalent interpretations and definitions of matrix rank. Those include:
1. The largest number of columns (or rows) that form a linearly independent set.
2. The dimensionality of the column space (which is the same as the dimensionality of the row space).
3. The number of dimensions containing information in the matrix. This is not the same as the total number of columns or rows in the matrix, because of possible linear dependencies.
4. The number of nonzero singular values of the matrix.

#### Rank of Special Matrices
1. ***Vectors***: All vectors have rank 1. The only exception is the zeros vector.
2. ***Zeros** **matrices***: 0
3. ***Identity matrices***: The rank of the identity matrix equals the number of rows (which equals the number of columns)
4. ***Diagonal matrices***: The rank of a diagonal matrix equals the number of nonzero diagonal elements
5. ***Triangular matrices***: A triangular matrix is full rank only if there are nonzero values in all diagonal elements. A triangular matrix with at least one zero in the diagonal will be reduced rank (the exact rank will depend on the numerical values in the matrix).
6. ***Rank-1 matrices***: A rank-1 matrix has—​you guessed it—​a rank of 1. This means that there is actually only one column’s worth of information (alternatively: there is only one row’s worth of information) in the matrix, and all other columns (or rows) are simply linear multiples. 
#### Rank of Added or multiplied Matrices
1. $rank(A + B) \leq rank(A) + rank(B)$
2. $rank(AB) \leq min\{rank(A), rank(B)\}$

#### Rank of shifted Matrices
Simply put: shifted matrices have full rank. In fact, one of the primary goals of shifting a square matrix is to increase its rank from _r_ < _M_ to _r_ = _M_.
An obvious example is shifting the zeros matrix by the identity matrix. The rank of $0 + I$ the resulting sum is a full-rank matrix.

### Rank Applications ?
1. $v \in C(A)$
	**_augmenting_ a Matrix**
	To augment a matrix means to add extra columns to the right-hand side of the matrix. You start with a ***base*** Matrix $M * N$, and an extra $M * K$, matrix. The augmented matrix is of size $M * (N + K)$ 

	**Algorithm** for determining whether a vector is in the column space of a matrix:
	- **Augment the matrix with the vector**. Let’s call the original matrix $A$ and the augmented matrix $\tilde A$.
	- **Compute the ranks of the two matrices**.
	- **Compare the two ranks**.
		1. $rank(A) = rank(\tilde A)$ $=>$ Vector $v$ is in the column space of $A$
		2. $rank(A) < rank(\tilde A)$ $=>$ Vector $v$ is not in column space of A

### Linear Independence of a Vector Set
Algorithm for determining whether a set of vectors is linearly independent:
1. Put the vectors into a Matrix
2. Compute the rank of the Matrix, compare that rank to the maximum possible rank of that matrix. 
	1. r = M, vector set is linearly independent
	2. r < M, vector set is linearly dependent

### Determinant
Important rules: 
1. it is defined only for square matrices
2. it is zero for singular (reduced-rank) matrices.
The determinant has a geometric interpretation, which is related to how much the matrix stretches vectors during matrix-vector multiplication. 

#### Computing determinant
2 x 2
$$
\det\left(\begin{bmatrix} a & b \\ c & d \end{bmatrix}\right)
= \begin{vmatrix} a & b \\ c & d \end{vmatrix}
= ad - bc
$$
4 x 4 is really complex. 
if you ever need to compute the determinant, you use
_==np.linalg.det()==_

### The characteristic polynomial of the matrix
$$
\det(\mathbf{A} - \lambda\mathbf{I}) = \Delta
$$
**subtract $\lambda$ from every diagonal entry of $A$, then take the determinant**. Since $\lambda$ is a variable, the result $\Delta (\lambda)$ is a polynomial called the **characteristic polynomial**.
