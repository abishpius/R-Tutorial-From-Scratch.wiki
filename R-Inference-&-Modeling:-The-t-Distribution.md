## The t-Distribution
* In models where we must estimate two parameters, **p** and **σ**, the Central Limit Theorem can result in overconfident confidence intervals for sample sizes smaller than approximately 30.
* If the population data are known to follow a normal distribution, theory tells us how much larger to make confidence intervals to account for estimation of **σ**.
* Given **s** as an estimate of **σ**, then **Z = (X-d)/(s/sqrt(N))** follows a t-distribution with **N-1** degrees of freedom
* Degrees of freedom determine the weight of the tails of the distribution. Small values of degrees of freedom lead to increased probabilities of extreme values.
* We can determine confidence intervals using the t-distribution instead of the normal distribution by calculating the desired quantile with the function **qt()**.

### Code: Calculating 95% confidence intervals with the t-distribution
```R
z <- qt(0.975, nrow(one_poll_per_pollster) - 1)
one_poll_per_pollster %>%
    summarize(avg = mean(spread), moe = z*sd(spread)/sqrt(length(spread))) %>%
    mutate(start = avg - moe, end = avg + moe)

# quantile from t-distribution versus normal distribution
qt(0.975, 14)    # 14 = nrow(one_poll_per_pollster) - 1
qnorm(0.975)
```
![t-Distribution](https://accendoreliability.com/wp-content/uploads/2017/10/t-Distributions.png)