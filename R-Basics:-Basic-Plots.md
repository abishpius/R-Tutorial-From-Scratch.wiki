## Basic Plots
* We can create a simple scatterplot using the function **plot()**.
* Histograms are graphical summaries that give you a general overview of the types of values you have.  In R, they can be produced using the **hist()** function.
Boxplots provide a more compact summary of a distribution than a histogram and are more useful for comparing distributions. They can be produced using the **boxplot()** function.
### Code: Basic Plots
```r
# a simple scatterplot of total murders versus population
x <- murders$population /10^6
y <- murders$total
plot(x, y)

# a histogram of murder rates
hist(murders$rate)

# boxplots of murder rates by region
boxplot(rate~region, data = murders)
```