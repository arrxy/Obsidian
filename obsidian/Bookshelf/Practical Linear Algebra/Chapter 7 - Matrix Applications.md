### Multivariate Data Covariance Matrices
In [[Chapter 2, 3, 4 - vector]], we saw Pearson correlation coefficient = vector dot product between two data variables / the product of the vector norms
That formula was for two variables (e.g., height and weight); what if you have multiple variables (e.g., height, weight, age, weekly exercise…​)?

#### Covariance
Covariance is simply the numerator of the correlation equation - in other words, the dot product between two mean-centered variables.
$C_{a,b} = (n - 1)^{-1} \sum_{i=1}^{n}(x_i - \bar x)(y_i - \bar y)$
Covariance also has a normalization factor of _n_ − 1, where _n_ is the number of data points. 

1. Create a matrix in which each column corresponds to each variable. Matrix $X$
2. The matrix **$X^TX$** encodes ass pairwise covariance. 

The Matrix equation for Covariance Matrix 
$C = X^TX \frac{1}{n - 1}$ 
Matrix $C$ is **symmetric**

Code: 
```python
datamean = np.mean(dataMat,axis=0) # vector of feature means
dataMatM = dataMat - datamean      # mean-center using broadcasting
covMat   = dataMatM.T @ dataMatM   # data matrix times its transpose
covMat  /= (dataMatM.shape[0]-1)   # divide by N-1
```

or use ==***np.cov()***== or ==***np.corrcoef()***== 

### Geometric Transformations via Matrix-Vector Multiplication

##### Pure Rotation Matrix
rotates a vector while preserving its length.

$T(\theta) = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{bmatrix}$

The columns of T are orthogonal, also are unit vectors

### Image Feature Detection

We design a 2D kernel, and then create a new image comprising “dot products” between the kernel and overlapping windows of the image. Here the "dot product" is not actually a dot product, it is the implementation is Hadamard multiplication and sum over all matrix elements. 

#### 2D Gaussian Kernel

$G = exp(-(X^2 + Y^2)/\sigma)$
The _X_ and _Y_ are 2D grids of x,y coordinates on which to evaluate the function.
$\sigma$ is a parameter of the function that is often called the "shape" or "width": smaller values make the Gaussian narrower, while larger values make the Gaussian wider.

```python
Y,X    = np.meshgrid(np.linspace(-3,3,21),np.linspace(-3,3,21))
kernel = np.exp( -(X**2+Y**2) / 20 )
kernel = kernel / np.sum(kernel) # normalize
```
