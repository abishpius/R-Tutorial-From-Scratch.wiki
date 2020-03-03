## The Central Limit Theorem in Practice
* Because **X** is the sum of random draws divided by a constant, the distribution of **X** is approximately normal.
* We can convert **X** to a standard normal random variable **Z**: <br/>
**Z= (x-E(x))/SE(x)** <br/>
* The probability that **X** is within .01 of the actual value of _p_ is: <br/>
**Pr(Z<=.01/sqrt(p(1-p)/N))-Pr(Z<=-.01/sqrt(p(1-p)/N))**
* The Central Limit Theorem (CLT) still works if **X** is use in place of _p_. This is called a plug-in estimate. Hats over values denote estimates. Therefore: <br/>
**SE(X) = sqrt(X(1-X)/N)**
* Using the CLT, the probability that **X** is within .01 of the actual value of _p_ is: <br/>
**Pr(Z<=.01/sqrt(X(1-X)/N))-Pr(Z<=-.01/sqrt(X(1-X)/N))**

### Code: Computing the probability of X being within .01 of p
```r
X_hat <- 0.48
se <- sqrt(X_hat*(1-X_hat)/25)
pnorm(0.01/se) - pnorm(-0.01/se)
```
