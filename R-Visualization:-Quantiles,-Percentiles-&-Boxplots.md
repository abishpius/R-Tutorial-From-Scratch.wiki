## Introduction to Quantiles
### Definition of quantiles
_Quantiles_ are cutoff points that divide a dataset into intervals with set probabilities. The _q_th quantile is the value at which _q_% of the observations are equal to or less than that value.
### Using the quantile function
Given a dataset data and desired quantile q, you can find the qth quantile of data with:
```r
quantile(data,q)
```
### Percentiles
Percentiles are the quantiles that divide a dataset into 100 intervals each with 1% probability. You can determine all percentiles of a dataset data like this:
```r
p <- seq(0.01, 0.99, 0.01)
quantile(data, p)
```
### Quartiles
Quartiles divide a dataset into 4 parts each with 25% probability. They are equal to the 25th, 50th and 75th percentiles. The 25th percentile is also known as the 1st quartile, the 50th percentile is also known as the median, and the 75th percentile is also known as the 3rd quartile. <br/>

The **summary()** function returns the minimum, quartiles and maximum of a vector.

### Code:Examples
```r
#Load the heights dataset from the dslabs package:
library(dslabs)
data(heights)
#Use summary() on the heights$height variable to find the quartiles:
summary(heights$height)
#Find the percentiles of heights$height:
p <- seq(0.01, 0.99, 0.01)
percentiles <- quantile(heights$height, p)
#Confirm that the 25th and 75th percentiles match the 1st and 3rd quartiles. 
#Note that quantile() returns a named vector. You can access the 25th and 75th
#percentiles like this (adapt the code for other percentile values):
percentiles[names(percentiles) == "25%"]
percentiles[names(percentiles) == "75%"]
```
## Finding quantiles with qnorm
### Definition of qnorm
The **qnorm()** function gives the theoretical value of a quantile with probability **p** of observing a value equal to or less than that quantile value given a normal distribution with mean **mu** and standard deviation **sigma**:
```r
qnorm(p, mu, sigma)
```
By default, mu=0 and sigma=1. Therefore, calling **qnorm()** with no arguments gives quantiles for the standard normal distribution. <br/>
**NOTE:** Quantiles are defined such that p is the probability of a random observation less than or equal to the quantile.
### Relation to pnorm
The **pnorm()** function gives the probability that a value from a standard normal distribution will be less than or equal to a z-score value z. Consider: <br/>
pnorm(-1.96) ≈0.025 <br/>
The result of **pnorm()** is the quantile. Note that: <br/>
qnorm(0.025) ≈−1.96 <br/>
**qnorm()** and **pnorm()** are inverse functions:<br/>
pnorm(qnorm(0.025)) =0.025
### Theoretical quantiles
You can use **qnorm()** to determine the theoretical quantiles of a dataset: that is, the theoretical value of quantiles assuming that a dataset follows a normal distribution. Run the **qnorm()** function with the desired probabilities p, mean mu and standard deviation sigma. 
<br/>
Suppose male heights follow a normal distribution with a mean of 69 inches and standard deviation of 3 inches. The theoretical quantiles are:
```r
p <- seq(0.01, 0.99, 0.01)
theoretical_quantiles <- qnorm(p, 69, 3)
```
Theoretical quantiles can be compared to sample quantiles determined with the quantile function in order to evaluate whether the sample follows a normal distribution.

## Quantile-Quantile Plots
* Quantile-quantile plots, or QQ-plots, are used to check whether distributions are well-approximated by a normal distribution.
* Given a proportion **p** , the quantile **q** is the value such that the proportion of values in the data below **q** is **p**.
* In a QQ-plot, the sample quantiles in the observed data are compared to the theoretical quantiles expected from the normal distribution. If the data are well-approximated by the normal distribution, then the points on the QQ-plot will fall near the identity line (sample = theoretical).
* Calculate sample quantiles (observed quantiles) using the quantile() function.
* Calculate theoretical quantiles with the qnorm() function. qnorm() will calculate quantiles for the standard normal distribution (**μ=0,σ=1**) by default, but it can calculate quantiles for any normal distribution given mean() and sd() arguments. We will learn more about qnorm() in the probability course.

### Code: Quantile Quantile Plots
```r
# define x and z
library(tidyverse)
library(dslabs)
data(heights)
index <- heights$sex=="Male"
x <- heights$height[index]
z <- scale(x)

# proportion of data below 69.5
mean(x <= 69.5)

# calculate observed and theoretical quantiles
p <- seq(0.05, 0.95, 0.05)
observed_quantiles <- quantile(x, p)
theoretical_quantiles <- qnorm(p, mean = mean(x), sd = sd(x))

# make QQ-plot
plot(theoretical_quantiles, observed_quantiles)
abline(0,1)

# make QQ-plot with scaled values
observed_quantiles <- quantile(z, p)
theoretical_quantiles <- qnorm(p)
plot(theoretical_quantiles, observed_quantiles)
abline(0,1)
```
## Percentiles
* Percentiles are the quantiles obtained when defining **p** as 0.01,0.02,...,0.99.They summarize the values at which a certain percent of the observations are equal to or less than that value.
* The 50th percentile is also known as the _median_.
* The quartiles are the 25th, 50th and 75th percentiles.

## Boxplot Background
* When data do not follow a normal distribution and cannot be succinctly summarized by only the mean and standard deviation, an alternative is to report a five-number summary: range (ignoring outliers) and the quartiles (25th, 50th, 75th percentile).
* In a boxplot, the box is defined by the 25th and 75th percentiles and the median is a horizontal line through the box. The whiskers show the range excluding outliers, and outliers are plotted separately as individual points.
* The interquartile range is the distance between the 25th and 75th percentiles.
* Boxplots are particularly useful when comparing multiple distributions.
