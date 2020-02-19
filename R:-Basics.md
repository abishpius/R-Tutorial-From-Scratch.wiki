## Objects

* To define a variable, we may use the assignment symbol, <-.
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