# Digital Backpropagation

**Digital backpropagation (DBP)** can be used to compensate deterministic effects of, for example, a communication channel. The idea is to model the channel but with inverse parameters, and equalize the received signal by passing it through this inverse model. If no stochastic effects are present, DBP can exactly invert the response of the channel.

#### Sources

- Ip, Ezra - Compensation of Dispersion and Nonlinear Impairments Using Digital Backpropagation

    Ezra Ip has published multiple works on compensation of NL impairments, including DPB

- Chapter 11.8 of  Kumar, Deen - Fiber optic communications: fundamentals and applications



#### DBP for multi span optical fiber links

From Ip, Kahn section III, see also [Split Step Fourier Method](../Notes/Publications/Interesting%20References.md#split-step-fourier-method) (SSFM)

The [Nonlinear Schrödinger Equation](Nonlinear%20Schro%CC%88dinger%20Equation.md) describes signal propagation in optical fibers and is formulated as

$\frac{\partial E}{\partial z} = (\hat N + \hat D) E$    where    $\hat N = j\gamma |E|^2$    and    $\hat D = -j \frac{\beta_2}{2}\frac{\partial^2}{\partial t^2} - \frac{\alpha}{2}$

In the absence of noise, the channel's influence on the signal can be inverted exactly by applying

$\frac{\partial E}{\partial z} = (\hat N^{-1} + \hat D^{-1}) E$

which is equivalent to passing the signal through a fiber with inverted parameters.

When applying the inverse nonlinear operator, a parameter $\varepsilon$ should be considered as in 

$E_{z+\Delta z} = E_{z}  \text{e}^{\varepsilon \hat N^{-1}}$

This parameter lies in the range $[0, 1]$ and has to be optimized for the specific set of parameters (link length, optical power etc.).

When simulating a multi span fiber link using the SSFM, we can implement DBP by changing the sign of the steps $\Delta z$. This way, the attenuation becomes a gain, the dispersion is inverted and the nonlinear operator behaves inversely. Also, the gain of the EDFAs has to be inverted.

![image.png](Assets/Digital%20Backpropagation.assets/image.png)
