## Vectors
* The function **c()**, which stands for concatenate, is useful for creating vectors.
* Another useful function for creating vectors is the **seq()** function, which generates sequences.
* Subsetting lets us access specific parts of a vector by using square brackets to access elements of a vector.

### Code: Vector Examples
```r
# We may create vectors of class numeric or character with the concatenate function
codes <- c(380, 124, 818)
country <- c("italy", "canada", "egypt")

# We can also name the elements of a numeric vector
# Note that the two lines of code below have the same result
codes <- c(italy = 380, canada = 124, egypt = 818)
codes <- c("italy" = 380, "canada" = 124, "egypt" = 818)

# We can also name the elements of a numeric vector using the names() function
codes <- c(380, 124, 818)
country <- c("italy","canada","egypt")
names(codes) <- country

# Using square brackets is useful for subsetting to access specific elements of a vector
codes[2]
codes[c(1,3)]
codes[1:2]

# If the entries of a vector are named, they may be accessed by referring to their name
codes["canada"]
codes[c("egypt","italy")]
```
## Vector Coercion
* In general, coercion is an attempt by R to be flexible with data types by guessing what was meant when an entry does not match the expected. For example, when defining x as
```r
x <- c(1, "canada", 3)
```
+ R coerced the data into characters. It guessed that because you put a character string in the vector, you meant the 1 and 3 to actually be character strings, "1" and "3".
* The function **as.character()** turns numbers into characters.
* The function **as.numeric()** turns characters into numbers.
* In R, missing data is assigned the value **NA**.
## Vector Arithmetic
* In R, arithmetic operations on vectors occur element-wise.
### Code: Vector Arithmetic
```r
# The name of the state with the maximum population is found by doing the following
murders$state[which.max(murders$population)]

# how to obtain the murder rate
murder_rate <- murders$total / murders$population * 100000

# ordering the states by murder rate, in decreasing order
murders$state[order(murder_rate, decreasing=TRUE)]
```