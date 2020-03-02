## Sampling Model Parameters & Estimates
* The task of statistical inference is to estimate an unknown population parameter using observed data from a sample.
* In a sampling model, the collection of elements in the urn is called the population.
* A _parameter_ is a number that summarizes data for an entire population.
* A _sample_ is observed data from a subset of the population.
* An _estimate_ is a summary of the observed data about a parameter that we believe is informative. It is a data-driven guess of the population parameter.
* We want to predict the proportion of the blue beads in the urn, the parameter **p**. The proportion of red beads in the urn is **1−p** and the spread is **2p−1**.
* The sample proportion is a random variable. Sampling gives random results drawn from the population distribution.

### Code: Function for random draw from an urn
```r
#The dslabs package includes a function for taking a random draw of size n
library(tidyverse)
library(dslabs)
take_poll(25)    # draw 25 beads
```
## The Sample Average
* Many common data science tasks can be framed as estimating a parameter from a sample.
* From the estimate of **p**, we can easily calculate an estimate of the spread, **2p−1**.
* Consider the random variable **X** that is 1 if a blue bead is chosen and 0 if a red bead is chosen. The proportion of blue beads in **N** draws is the average of the draws **X1,...,Xn**.
* **X** is the sample average. In statistics, a bar on top of a symbol denotes the average. **X** is a random variable because it is the average of random draws - each time we take a sample, **X** is different.
X = (X1+X2+...+Xn)/N
* The number of blue beads drawn in N draws, N*X, is N times the proportion of values in the urn. However, we do not know the true proportion: we are trying to estimate this parameter **p**.

## Side Note: Polling vs Forecasting
* A poll taken in advance of an election estimates **p** for that moment, not for election day.
* In order to predict election results, forecasters try to use early estimates of **p**
to predict **p** on election day.

## Properties of Sampling Estimates
 * When interpreting values of **X**, it is important to remember that **X** is a random variable with an expected value and standard error that represents the sample proportion of positive events.
* The expected value of **X** is the parameter of interest **p**. This follows from the fact that **X** is the sum of independent draws of a random variable times a constant **1/N**.
* As the number of draws **N** increases, the standard error of our estimate **X** decreases. The standard error of the average of **X** over **N** draws is: <br/>
**SE(X) = sqrt(p(1-p)/N)**
  * In theory, we can get more accurate estimates of **p** by increasing **N**. In practice, there are limits on the size of **N** due to costs, as well as other factors.
  * We can also use other random variable equations to determine the expected value of the sum of draws **E(S)** and standard error of the sum of draws **SE(S)**. <br/>
**E(S) = Np** <br/>
**SE(S) = sqrt(Np(1-p))**
 