## The Matrix Inverse

The inverse of $A$ is another Matrix $A^{-1}$ 
$A^{-1}A = I$ 
##### Use case
$Ax = b$
$A^{-1}Ax = A^{-1}b$
$Ix = A^{-1}b$
$x = A^{-1}b$

### Types of Inverses and Conditions for Invertibility

3 Different kind of Inverses : 
1. _Full Inverse_ : $A^{-1}A = AA^{-1} = I$.
   Two conditions for full inverse, Square and Full Rank Matrix
2. _One Sided Inverse_ : A one-sided inverse can transform a rectangular matrix into the identity matrix. A tall matrix $T$ can have a left inverse. $LT = I$ but $TL \neq I$. A Wide Matrix can have a right Inverse. $WR = I$, but $RW \neq I$
3. _Pseudo Inverse_ : Every matrix has a pseudo inverse, regardless of its shape and rank. A reduced-rank matrix still has a pseudo inverse, in which case the pseudo inverse transforms the singular matrix into another matrix that is close but not equal to the identity matrix.

Matrices that do not have a full or one-sided inverse are called _singular_ or _noninvertible_. That is the same thing as labeling a matrix _reduced-rank_ or _rank-deficient_.

#### Inverse of a Diagonal Matrix
A full rank diag matrix, just invert each element of it's diagonal
#### Algorithm to compute inverse of a full rank square Matrix
The algorithm to compute the inverse involves four intermediate matrices, called the **_minors_**, **_grid_**, **_cofactors**,_ and _**adjugate matrices**_:

##### The Minors Matrix
This matrix comprises determinants of submatrices. Each element of the minors matrix is the determinant of the submatrix created by excluding the $i^{th}$ row and the $j^{th}$ column

![[submatrix.png|348]]

##### The Grid Matrix
The grid matrix is a checkerboard of alternating +1s and −1s.
$g_{i, j} = -1^{i+j}$

##### The Cofactors Matrix
The cofactors matrix is the Hadamard multiplication of the minors matrix with the grid matrix.

##### The Adjugate Matrix
This is the transpose of the cofactors matrix, scalar multiplied by the inverse of the determinant of the original matrix (the matrix you are computing the inverse of, not the cofactors matrix).
![[inverse viz.png|554]]

#### One-Sided Inverses
