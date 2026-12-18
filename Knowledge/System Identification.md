# System Identification

[Structrual Identifiability](../Unsortiert/Structrual%20Identifiability.md)



### Sources

[1] Lennart Ljung - *System identification: theory for the user*, Prentice Hall 1999 (2nd edition)

[2] Matlab Tech Talks - *[Yoututbe Playlist on System Identification](https://www.youtube.com/playlist?list=PLn8PRpmsu08p5KkY8_P8G6fJhelUHHi6b)*

[3] Arun K. Tangirala - *Principles of System Identification*, CRC Press 2015

+ ### Notation

![image.png](Assets/System%20Identification.assets/image.png)

### Notes from reading [3]

**Chapter 21 - Identification of Parametric Input-Output Models**

Does a true model actually exist? In 21.3, a discussion termed *model mis-specification* states that two models are equal only if their frequency response functions (FRFs) are identical.

Recall (1) the model structure $\mathcal M$ and (2) the true system $\mathcal S$ (data generation process)

(1) $\mathcal M: y[k] = G(q^{-1}, \theta) u[k]+ H(q^{-1}, \theta) e[k]$

(2) $\mathcal S: y[k] = G_0(q^{-1}) u[k]+ H_0(q^{-1}) e_0[k]$

If theC model structure contains the true system, we can write $\mathcal S \in \mathcal M(\theta)$ and

$\exists \theta \in \mathcal{D}_\mathcal{M}$ such that $G_0(e^{j\omega}) = G(e^{j\omega}, \theta)$, $H_0(e^{j\omega}) = H(e^{j\omega}, \theta)$

**Chapter 22  Statistical and Practical Elements of Model Building**

This chapter promises to close the gap between theory and practice, by talking about *input design*, *model selection* and *methods for evaluating model performance*.

### Notes from reading [1]

**Chapter 2 - Time-Invariant Linear Systems**

- input signal $u(t)$, output signal $y(t)$
- Impulse response $g(\tau)$, which allows us to completely characterise the system. Also sometimes written in the book as $\{ g(\tau) \}_{\tau=0}^{\infty}$.
    $y(t) = \int_{\tau=0}^{\infty} g(\tau)u(t-\tau)d\tau$
- In discrete time, we define the systems **impulse response** $\{ g_T(l) \}_{l=1}^{\infty}$ and calculate the output by using
    $y(kT) = \sum_{l=1}^{\infty} g_T(l)u_{k-l}$ **(2.4)**
- They introduce a forward and a backward shift operator, $q$ and $q^{-1}$
    $qu(t)=u(t+1)$, $q^{-1}u(t)=u(t-1)$
- This can be used to rewrite eq. (2.6) like this:
    $y(t) = \sum_{k=1}^{\infty} g(k)u(t-k) = G(q)u(t)$
    with $G(q) = \sum_{k=1}^{\infty} g(k)q^{-k}$

**Chapter 4 - Models of Linear Time-Invariant Systems**

- Using the notations from chapter 2, a LTI system that has an additive disturbance is completely modelled using the impulse response $\{g(k)\}_1^\infty$, the spectrum of the disturbance $\Phi_v(\omega) = \lambda | H(e^{j\omega}) |^2$ and the probability density function $f_e(\cdot)$ of $e(t)$, see (4.1), (4.2).
    $y(t) = G(q)u(t)+H(q) e(t)$ with 
        $    G(q) = \sum_{k=1}^{\infty} g(k)q^{-k}$ and $H(q) =1+ \sum_{k=1}^{\infty} h(k)q^{-k}$
- Linear difference equation modelling
    $y(t) + a_1y(t-1)+ \dots + a_{n_a}y(t-n_a) = b_1u(t-1) + \dots + b_{n_b}u(t-n_b)+e(t)$
We call this model an ARX model (auto-regressive with Xtra input).
In the case where $n_a=0$, we end up with an FIR filter.
- If we write the previous inputs and outputs into a vector $\varphi(t)$ (4.11) and the $a_n$, $b_n$ into a parameter vector $\theta$ (4.8), we can write
    $\hat y (t|\theta) = \theta^T\varphi(t) = \varphi^T(t)\theta$
- "*The basic disadvantage with this simple model is the lack of adequate freedom in describing the properties of the disturbance term.*"
We therefore can introduce filter coefficients $c_i$ to the model. The linear difference equation from above becomes
$y(t) + a_1y(t-1)+ \dots + a_{n_a}y(t-n_a) = b_1u(t-1) + \dots + b_{n_b}u(t-n_b)+e(t)+c_1e(t-1)+\dots+c_{n_c} e(t-n_c)$
We could interpret the convolution of the noise with the weights $c_i$ as a moving average, which is why this model family is also called ARMAX.



### Notes from watching [2]

- Gray box (using some physical knowledge) vs black box

**Video 2 - Linear System Identification**

- There is some info on using the residuals (the difference between prediction and target at each time step) to validate the model
- If the residuals have some autocorrelation, that indicates that we could have predicted these dynamics using a better model. If the residuals are purely random, we are doing a pretty good job. We can also look at the correlation between residuals and input.

**Video 3 - Nonlinear System Identification**

- When writing the past input and output samples as a vector like above: $\hat y (t|\theta) = \theta^T\varphi(t) = \varphi^T(t)\theta$, we call the elements of $\varphi(t)$ the regressors. That gives us a linear equation which we can solve easily for $\theta$. Even if we use additional, nonlinear regressors like $\sqrt{y(t-1)}$ or $u(t)^3$, the problem of fitting the parameters $\theta$ still is a linear one
- We can then also add a nonlinear combination of those regressors to give the model further capabilities.

![image.png](Assets/System%20Identification.assets/image%20(2).png)

### State Space Equations ([YouTube video from Matlab series](https://www.youtube.com/watch?v=hpeKrMG-WP0&list=PLn8PRpmsu08podBgFw66-IavqU2SqPg_w))

- The state space representation is a re-packaging of higher order differential equation into a linear combination of first order differential equations.
- The state vector $\hat x(t)$ is the minimum set of variables the fully describe the system. This also means that we have enough information to describe the system's future behaviour
- The order of the system is the number of state variable that we need 
