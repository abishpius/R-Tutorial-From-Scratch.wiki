## Correlation
* Galton tried to predict sons' heights based on fathers' heights.
* The mean and standard errors are insufficient for describing an important characteristic of the data: the trend that the taller the father, the taller the son.
* The correlation coefficient is an informative summary of how two variables move together that can be used to predict one variable using the other.
### Code: Correlation
```R
# create the dataset
library(tidyverse)
library(HistData)
data("GaltonFamilies")
set.seed(1983)
galton_heights <- GaltonFamilies %>%
  filter(gender == "male") %>%
  group_by(family) %>%
  sample_n(1) %>%
  ungroup() %>%
  select(father, childHeight) %>%
  rename(son = childHeight)

# means and standard deviations
galton_heights %>%
    summarize(mean(father), sd(father), mean(son), sd(son))

# scatterplot of father and son heights
galton_heights %>%
    ggplot(aes(father, son)) +
    geom_point(alpha = 0.5)
```

## Correlation Coefficient
* The correlation coefficient is defined for a list of pairs **(x1,y1),...,(xn,yn)** as the product of the standardized values: **(xi-μx)/σx * (yi-μy)/σy**
* The correlation coefficient essentially conveys how two variables move together.
* The correlation coefficient is always between -1 and 1.
### Code: Correlation Coefficient
```R
rho <- mean(scale(x)*scale(y))
galton_heights %>% summarize(r = cor(father, son)) %>% pull(r)
```

## Sample Correlation is a Random Variable
* The correlation that we compute and use as a summary is a random variable.
* When interpreting correlations, it is important to remember that correlations derived from samples are estimates containing uncertainty.
* Because the sample correlation is an average of independent draws, the central limit theorem applies. 
### Code: Sample Correlation
```R
# compute sample correlation
R <- sample_n(galton_heights, 25, replace = TRUE) %>%
    summarize(r = cor(father, son)
R

# Monte Carlo simulation to show distribution of sample correlation
B <- 1000
N <- 25
R <- replicate(B, {
    sample_n(galton_heights, N, replace = TRUE) %>%
    summarize(r = cor(father, son)) %>%
    pull(r)
})
qplot(R, geom = "histogram", binwidth = 0.05, color = I("black"))

# expected value and standard error
mean(R)
sd(R)

# QQ-plot to evaluate whether N is large enough
data.frame(R) %>%
    ggplot(aes(sample = R)) +
    stat_qq() +
    geom_abline(intercept = mean(R), slope = sqrt((1-mean(R)^2)/(N-2)))
```