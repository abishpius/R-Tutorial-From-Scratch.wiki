## Matrices
* The main reason for using matrices is that certain mathematical operations needed to develop efficient code can be performed using techniques from a branch of mathematics called **linear algebra**.
* **Linear algebra** and **matrix notation** are key elements of the language used in academic papers describing machine learning techniques. 

### Code: Matrix
```R
library(tidyverse)
library(dslabs)
if(!exists("mnist")) mnist <- read_mnist()

class(mnist$train$images)

x <- mnist$train$images[1:1000,] 
y <- mnist$train$labels[1:1000]
```
## Matrix Notation
* In matrix algebra, we have three main types of objects: scalars, vectors, and matrices.
* In R, we can extract the dimension of a matrix with the function **dim()**. We can convert a vector into a matrix using the function **as.matrix()**.

### Code: Matrix Notation
```R
length(x[,1])
x_1 <- 1:5
x_2 <- 6:10
cbind(x_1, x_2)
dim(x)
dim(x_1)
dim(as.matrix(x_1))
dim(x)
```

## Converting a Vector to a Matrix
* In R, we can **convert a vector into a matrix** with the **matrix()** function. The matrix is filled in by column, but we can fill by row by using the byrow argument. The function **t()** can be used to directly transpose a matrix. 
* Note that the matrix function **recycles values in the vector** without warning if the product of columns and rows does not match the length of the vector.

### Code: Vector to Matrix
```R
my_vector <- 1:15

# fill the matrix by column
mat <- matrix(my_vector, 5, 3)
mat

# fill by row
mat_t <- matrix(my_vector, 3, 5, byrow = TRUE)
mat_t
identical(t(mat), mat_t)
matrix(my_vector, 5, 5)
grid <- matrix(x[3,], 28, 28)
image(1:28, 1:28, grid)

# flip the image back
image(1:28, 1:28, grid[, 28:1])
```
## Row and Column Summaries and Apply
* The function **rowSums()** computes the sum of each row.
* The function **rowMeans()** computes the average of each row.
* We can compute the column sums and averages using the functions **colSums()** and **colMeans()**.
* The **matrixStats** package adds functions that performs operations on each row or column very efficiently, including the functions **rowSds()** and **colSds()**.
* The **apply()** function lets you apply any function to a matrix. The first argument is the **matrix**, the second is the **dimension** (1 for rows, 2 for columns), and the third is the **function**. 

### Code: Row and Column Summaries
```R
sums <- rowSums(x)
avg <- rowMeans(x)

data_frame(labels = as.factor(y), row_averages = avg) %>%
    qplot(labels, row_averages, data = ., geom = "boxplot")

avgs <- apply(x, 1, mean)
sds <- apply(x, 2, sd)
```
## Filtering Columns Based on Summaries
* The operations used to extract columns: x[,c(351,352)].
* The operations used to extract rows: x[c(2,3),].
* We can also use logical indexes to determine which columns or rows to keep:  new_x <- x[ ,colSds(x) > 60].
* **Important note**: if you select only one column or only one row, the result is no longer a matrix but a **vector**. We can **preserve the matrix class** by using the argument drop=FALSE. 

### Code: Filtering Columns Based on Summaries
```R
library(matrixStats)

sds <- colSds(x)
qplot(sds, bins = "30", color = I("black"))
image(1:28, 1:28, matrix(sds, 28, 28)[, 28:1])

#extract columns and rows
x[ ,c(351,352)]
x[c(2,3),]
new_x <- x[ ,colSds(x) > 60]
dim(new_x)
class(x[,1])
dim(x[1,])

#preserve the matrix class
class(x[ , 1, drop=FALSE])
dim(x[, 1, drop=FALSE])
```
## Indexing with Matrices and Binarizing the Data
* We can use logical operations with matrices:
```R
mat <- matrix(1:15, 5, 3)
mat[mat > 6 & mat < 12] <- 0
```
* We can also binarize the data using just matrix operations:
```R
bin_x <- x
bin_x[bin_x < 255/2] <- 0 
bin_x[bin_x > 255/2] <- 1
```
### Code: Index with Matricies
```R
#index with matrices
mat <- matrix(1:15, 5, 3)
as.vector(mat)
qplot(as.vector(x), bins = 30, color = I("black"))
new_x <- x
new_x[new_x < 50] <- 0

mat <- matrix(1:15, 5, 3)
mat[mat < 3] <- 0
mat

mat <- matrix(1:15, 5, 3)
mat[mat > 6 & mat < 12] <- 0
mat

#binarize the data
bin_x <- x
bin_x[bin_x < 255/2] <- 0
bin_x[bin_x > 255/2] <- 1
bin_X <- (x > 255/2)*1
```
## Vectorization for Matrices and Matrix Algebra Operations
* We can scale each row of a matrix using this line of code:
```R
(x - rowMeans(x)) / rowSds(x)
```
* To scale each column of a matrix, we use this code:
```R
t(t(X) - colMeans(X))
```
* We can also use a function called **sweep()** that works similarly to **apply()**. It takes each entry of a vector and subtracts it from the corresponding row or column:
```R
X_mean_0 <- sweep(x, 2, colMeans(x))
```
* Matrix multiplication: t(x) %*% x
* The cross product: crossprod(x)
* The inverse of a function: solve(crossprod(x))
* The QR decomposition: qr(x)

### Code: Matrix Algebra
```R
#scale each row of a matrix
(x - rowMeans(x)) / rowSds(x)

#scale each column
t(t(x) - colMeans(x))

#take each entry of a vector and subtracts it from the corresponding row or column
x_mean_0 <- sweep(x, 2, colMeans(x))

#divide by the standard deviation
x_mean_0 <- sweep(x, 2, colMeans(x))
x_standardized <- sweep(x_mean_0, 2, colSds(x), FUN = "/")
```