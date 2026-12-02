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
In previous [[Chapter 3, 4, 5 - vector]] chapter, we calculated linear weighted combinations by having separate scalars and vectors, and then multiplying them individually. Another way of computing the same is put all the vectors in a Matrix and weights into elements of vector. 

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
As seen in [[Chapter 3, 4, 5 - vector]] chapter we have different basis. We can vizualize this as each column changing the basis of our original vector. More details https://youtu.be/kYB8IZa5AuE?si=LrmZ_IRmjkhAj14W 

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
- 