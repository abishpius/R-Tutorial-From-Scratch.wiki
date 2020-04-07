## Generative Models 
* **Discriminative approaches** estimate the conditional probability directly and do not consider the distribution of the predictors. 
* **Generative models** are methods that model the joint distribution and **X** (we model how the entire data, **X** and **Y** , are generated).

## Naive Bayes
* Bayes' rule: <br/>
**p(x)=Pr(Y=1|X=x)= (fX|Y=1(X)Pr(Y=1))/(fX|Y=0(X)Pr(Y=0)+fX|Y=1(X)Pr(Y=1))** <br/>
with **fX|Y=1** and **fX|Y=0** representing the distribution functions of the predictor **X** for the two classes **Y=1** and **Y=0**. 
* The **Naive Bayes** approach is similar to the logistic regression prediction mathematically. However, we leave the demonstration to a more advanced text, such as The Elements of Statistical Learning by Hastie, Tibshirani, and Friedman.

### Code: Naive Bayes
```R
# Generating train and test set
library("caret")
data("heights")
y <- heights$height
set.seed(2)
test_index <- createDataPartition(y, times = 1, p = 0.5, list = FALSE)
train_set <- heights %>% slice(-test_index)test_set <- heights %>% slice(test_index)

# Estimating averages and standard deviations
params <- train_set %>%
 group_by(sex) %>%
 summarize(avg = mean(height), sd = sd(height))
params

# Estimating the prevalence
pi <- train_set %>% summarize(pi=mean(sex=="Female")) %>% pull(pi)
pi

# Getting an actual rule
x <- test_set$height
f0 <- dnorm(x, params$avg[2], params$sd[2])
f1 <- dnorm(x, params$avg[1], params$sd[1])
p_hat_bayes <- f1*pi / (f1*pi + f0*(1 - pi))
```
## Controlling Prevalence
* The Naive Bayes approach includes a **parameter to account for differences in prevalence** **π=Pr(Y=1)**. If we use hats to denote the estimates, we can write **p(x)^** as: <br/>
**p^(x)=Pr(Y=1|X=x)=(f^X|Y=1(x)π^/(f^X|Y=0(x)(1−π^)+f^X|Y=1(x)Pr(Y=1))** <br/>
* The Naive Bayes approach gives us a direct way to correct the imbalance between sensitivity and specificity by simply forcing **π^** to be whatever value we want it to be in order to better **balance specificity and sensitivity**. 