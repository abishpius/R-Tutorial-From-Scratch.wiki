## Objects

* To define a variable, we may use the assignment symbol, **<-**.
* There are two ways to see the value stored in a variable: (1) type the variable name into the console and hit Return, or (2) use the **print()** function by typing **print(variable_name)** and hitting Return.
* Objects are things that are stored in named containers in R.  They can be variables, functions, etc.
The **ls()** function shows the names of the objects saved in your workspace.

### Example Code: Quadratic Equation
```r
# assigning values to variables
a <-1
b <-1
c <-1

# solving the quadratic equation
(-b + sqrt(b^2 - 4*a*c))/(2*a)
(-b - sqrt(b^2 - 4*a*c))/(2*a)
```

## Functions
* In general, to evaluate a function we need to use parentheses. If we type a function without parenthesis, R shows us the code for the function. Most functions also require an argument, that is, something to be written inside the parenthesis.
* To access help files, we may use the help function, **help(function_name)**, or write the question mark followed by the function name, **?function_name**.
* The help file shows you the arguments the function is expecting, some of which are required and some are optional. If an argument is optional, a default value is assigned with the equal sign. The **args()** function also shows the arguments a function needs.
* To specify arguments, we use the equals sign. If no argument name is used, R assumes you’re entering arguments in the order shown in the help file.
* Creating and saving a script makes code much easier to execute.
* To make your code more readable, use intuitive variable names and include comments (using the “#” symbol) to remind yourself why you wrote a particular line of code.

### Example Code: Pre-Built Function
```r
mean(c(4,5,6)) #Mean Function takes the average of numbers in the vector.
```

## Data Types
* The function **class()** helps us determine the type of an object.
* Data frames can be thought of as tables with rows representing observations and columns representing different variables.
* To access data from columns of a data frame, we use the dollar sign symbol, $, which is called the accessor.
* A vector is an object consisting of several entries and can be a numeric vector, a character vector, or a logical vector.
* Quotes distinguish between variable names and character strings.
* Factors are useful for storing categorical data, and are more memory efficient than storing characters.

### Code: Data Types Examples
```r
# loading the dslabs package and the murders dataset
library(dslabs)
data(murders)

# determining that the murders dataset is of the "data frame" class
class(murders)
# finding out more about the structure of the object
str(murders)
# showing the first 6 lines of the dataset
head(murders)

# using the accessor operator to obtain the population column
murders$population
# displaying the variable names in the murders dataset
names(murders)
# determining how many entries are in a vector
pop <- murders$population
length(pop)
# vectors can be of class numeric and character
class(pop)
class(murders$state)

# logical vectors are either TRUE or FALSE
z <- 3 == 2
z
class(z)

# factors are another type of class
class(murders$region)
# obtaining the levels of a factor
levels(murders$region)
```