# Split Step Fourier Method

The **split step Fourier Method (SSFM)** is an iterative method that can be used to solve the [Nonlinear Schrödinger Equation](Nonlinear%20Schro%CC%88dinger%20Equation.md). It takes into account the effects of attenuation, [Chromatic Dispersion](Chromatic%20Dispersion.md) and [Fiber Nonlinearities](Fiber%20Nonlinearities.md).

## Resources

Not yet read: Application of multiple-length-scale methods to the study of optical fiber transmission

[Application of multiple-length-scale methods to the study of optical fiber transmission](https://link.springer.com/article/10.1023/A:1017255407404)

**General idea**

- Agrawal Nonlinear Fiber Optics Chapter 2.4.1
- Youtube Series on scientific computing [Part 1](https://www.youtube.com/watch?v=x8CogyXkdO4) [Part 2](https://www.youtube.com/watch?v=XnxeQfmCEgA)

**Accuracy**

The paper *G. Bosco - Suppression of Spurious Tones Induced by the Split-Step Method in Fiber Systems Simulation* proposes **using non-uniform step sizes in order to improve the accuracy** of the method.

The step size seems to play an important role. In *O. Sinkin - Suppression of Spurious Tones Induced by the Split-Step Method in Fiber Systems Simulation* a whole study of this is presented.

## 4 Steps

1. Apply the nonlinear effect of one dz step in the time domain
2. Convert signal to the freq. domain via the FFT
3. Apply dispersion and attenuation in the frequency domain
4. Go back to the time domain via IFFT, repeat

## Step size selection

The following information is based on

- [1] O.V. Sinkin - Optimization of the split-step Fourier method in modeling optical-fiber communications systems
- [2] Ezra Ip - Nonlinear Impairment Compensation Using Backpropagation

An approach to determine a suitable step size is to ask: what are the characteristic lengths of the fiber, i.e. *what is the distance over which the impairment induces one radian of phase distortion*? [2, 2.2]

For chromatic dispersion and Kerr nonlinearity, those lengths are:

$l_{CD} \sim 2/\beta_2\omega_{max}^2$, where $\omega_{max}$ is the highest freq. component of the signal and

$l_{NL} \sim 1/\gamma P_{tx}$

To determine a suitable step size, we calculate $h=\min \bigl( \Phi_{CD}l_{CD}, \Phi_{NL}l_{NL} \bigr)$ where we set $\Phi$ to our maximum tolerable phase increment.

## Explanation from Agrawal - Nonlinear Fiber Optics

Chapter 2.4.1

The nonlinear Schrödinger equation is defined in eq. (2.3.43) as

$\frac{\partial A}{\partial z} + \frac{\alpha}{2} A + \frac{j \beta_2}{2} \frac{\partial^2 A}{\partial T^2} - \frac{\beta_3}{6} \frac{\partial^3 A}{\partial T^3}
= j\gamma \biggl( |A|^2A + \frac{j}{\omega_0} \frac{\partial }{\partial T} (|A|^2A) - T_R A \frac{\partial |A|^2}{\partial T}   \biggr)$
It can be separated into a differential operator $\hat D$ which includes the attenuation and the dispersion and a nonlinear operator $\hat N$ which describes the effect of the fiber nonlinearities. We then write

$\frac{\partial A}{\partial z} = (\hat D + \hat N)A
\\ \text{with} \qquad
\hat D = -\frac{\alpha}{2} - \frac{j \beta_2}{2} \frac{\partial^2}{\partial T^2} + \frac{\beta_3}{6} \frac{\partial^3 }{\partial T^3}
\\ \text{and} \qquad
\hat N = j\gamma \biggl( |A|^2 + \frac{j}{\omega_0} \frac{1}{A} \frac{\partial }{\partial T} (|A|^2A) - T_R \frac{\partial |A|^2}{\partial T}   \biggr)$
The SSFM assumes, that the linear and the nonlinear effects act independently over a small propagation distance $h$. Over the first half of this distance, only the nonlinearity is present and $\hat D = 0$. In the second step, only dispersion and attenuation are applied and $\hat N =0$.

In an optical fiber, the NLSE is written as

$\frac{\partial A}{\partial z} = - j \frac{\beta_2}{2} \frac{\partial^2 A}{\partial t^2} - \frac{\alpha}{2} A + j\gamma|A|^2A$
Which translates to

$\frac{\partial A}{\partial z} = (\hat D + \hat N)A
\\ \text{with} \qquad
\hat D = - j \frac{\beta_2}{2} \frac{\partial^2}{\partial t^2} -\frac{\alpha}{2}
\\ \text{and} \qquad
\hat N = j\gamma |A|^2$
Treating the differential part $\hat D$ and the nonlinear part $\hat N$ separately, we find that there are exact solutions to the differential equations. Let's look at them one by one.

**Differential part**

$\frac{\partial A}{\partial z} = - j \frac{\beta_2}{2} \frac{\partial^2}{\partial t^2} A - \frac{\alpha}{2} A$


**Nonlinear part** 

$\frac{\partial A}{\partial z} = j\gamma |A|^2 A$
## Implementation

An implementation of SSFM in Julia for single mode fibers can be found on [Github](https://github.com/lorenzifrancesco/nonlinear-pulse/blob/main/Ssfm.jl).

![image.png](Assets/Split%20Step%20Fourier%20Method.assets/image.png)

Implementation found in OptiCommPy

![image.png](Assets/Split%20Step%20Fourier%20Method.assets/image%20(2).png)

## Reducing the complexity of the symmetric SSFM

From Agrawal, Nonlinear fiber optics, page 48

![image.png](Assets/Split%20Step%20Fourier%20Method.assets/image%20(3).png)
