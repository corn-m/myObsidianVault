# Autocorrelation

The **autocorrelation function** of a time domain function $x(t)$ is defined as the expected value of the product of the function with a time delayed version of itself and is a function of the absolute time and the time delay $\tau$.

$R_x(t, \tau) = \operatorname{E} \bigl[ x(t)x^*(t+\tau) \bigr]$
For wide-sense stationary processes, the autocorrelation becomes independent of the absolute time and can be written as a time average:

$R_x(\tau) = \lim_{T \to \infty} \frac{1}{T} \int_{-T/2}^{T/2} x(t)x^*(t-\tau) dt$