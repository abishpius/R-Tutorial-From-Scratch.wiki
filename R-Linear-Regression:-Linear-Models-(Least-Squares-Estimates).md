## Least Squares Estimates (LSE)
* For regression, we aim to find the coefficient values that minimize the distance of the fitted model to the data.
* Residual sum of squares (RSS) measures the distance between the true value and the predicted value given by the regression line. The values that minimize the RSS are called the least squares estimates (LSE).
* We can use partial derivatives to get the values for **β0** and **β1** in Galton's data.

### Code: LSE
```R
# compute RSS for any pair of beta0 and beta1 in Galton's data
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
rss <- function(beta0, beta1, data){
    resid <- galton_heights$son - (beta0+beta1*galton_heights$father)
    return(sum(resid^2))
}

# plot RSS as a function of beta1 when beta0=25
beta1 = seq(0, 1, len=nrow(galton_heights))
results <- data.frame(beta1 = beta1,
                      rss = sapply(beta1, rss, beta0 = 25))
results %>% ggplot(aes(beta1, rss)) + geom_line() + 
  geom_line(aes(beta1, rss))
```
## The lm Function
* When calling the **lm()** function, the variable that we want to predict is put to the left of the ~ symbol, and the variables that we use to predict is put to the right of the ~ symbol. The intercept is added automatically.
* LSEs are random variables.
### Code: lm Function
```R
# fit regression line to predict son's height from father's height
fit <- lm(son ~ father, data = galton_heights)
fit

# summary statistics
summary(fit)
```
## LSE are Random Variables
* Because they are derived from the samples, LSE are random variables. 
* **β0** and **β1** appear to be normally distributed because the central limit theorem plays a role.
* The t-statistic depends on the assumption that **ϵ** follows a normal distribution.