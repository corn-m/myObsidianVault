# Maximum Likelihood

*A technique to estimate the parameters of a probability distribution, given some datapoints that were sampled from this parametrized distribution.*

### Sources

[1] Steve Brunton: [Maximum Likelihood Estimation](https://www.youtube.com/watch?v=rCdxlN6Ph14) (Youtube)



### Definition (from [1])

Let the **samples** $X_1, X_2, \dots, X_n$ be the samples of a distribution with a joint probability function:

$f(x_1, x_2, \dots x_n | \theta ) = P(X_1=x_1, X_2=x_2, \dots X_n=x_n | \theta )$

"The probability of our samples $X_i$ having the exact values $x_i$, given the probability function is parametrized by $\mathbf{\theta}$."

If the samples $X_i$ are independent and identically distributed (i.i.d.), then

$f(x_1, x_2, \dots x_n | \theta ) = \sum_{i=1}^n f(x_i | \theta )$

We define the **likelihood function** (which is a function of $\theta$ only) as the measure of "*how likely was it to observe our samples* $X_i$*, assuming the probability function* $f$*, parametrized by* $\theta$*?*"

$\text{lik}(\theta) = f( X_1, X_2, \dots X_n | \theta)$

The **maximum likelihood estimate** maximises the likelihood function (in practice, the log-likelihood function $l(\theta)$is commonly used, since it is easier to optimize)

$\hat \theta = \arg \max_\theta \text{lik}(\theta) = \arg \max_\theta \text{l}(\theta)= \arg \max_\theta \log(\text{lik}(\theta) )$

Note that by applying the $\log$, the product of the joint distribution turns into a sum of $\log$s.



### Example (from [1])

We observed some samples $X_i$ that follow a Poisson distribution: $X_i \sim \text{Poisson}(\lambda)$. The distribution is parametrized by $\theta = \lambda$. The observations are i.i.d., so

$f(x_1, x_2, \dots x_n | \lambda ) = \prod_{i=1}^n f(x_i | \lambda) = \prod_{i=1}^n \frac{\lambda^{x_i}e^{-\lambda}}{x_i!}$

To get the log-likelihood, we plug in the observations $X_i$ and apply the log-function.

$l(\lambda) = \log  \prod_{i=1}^n \frac{\lambda^{X_i}e^{-\lambda}}{X_i!}$= \sum_{i=1}^n \bigl[ X_i \log(\lambda) - \lambda - \log({X_i!}) \bigr]$

 We are trying to maximise the likelihood, in order to find the $\lambda$ that best fits the distribution to our observed data. We therefore take the derivative of $l(\lambda)$ and set it to zero (note that the $X_i$ are constants in this expression, $l$ is a function of $\lambda$ only). 

$l'(\lambda) = 1/\lambda \sum X_i -n \overset{!}{=} 0$

We then find $\hat \lambda = 1/n \sum X_i$, which is the maximum likelihood estimate.
