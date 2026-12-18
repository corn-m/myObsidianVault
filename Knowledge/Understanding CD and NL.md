# Understanding CD and NL

This note is based on *Agrawal - Fiber-Optic Communication Systems*, chapter 2.

The [Nonlinear Schrödinger Equation](Nonlinear%20Schro%CC%88dinger%20Equation.md) reads:

$\frac{\partial A}{\partial z} + j \frac{\beta_2}{2} \frac{\partial^2 A}{\partial t^2} + \frac{\alpha}{2} A - j\gamma|A|^2A = 0$
### Chromatic Dispersion

Our signal is $a(z, t)$. It is a slowly varying amplitude, modulated onto an optical carrier. The signals propagation in a (linear) fiber is described by the fibers frequency response $H(\omega)$. At a point z along the fiber, the signal is

$A(z, \omega) = H(z, \omega) \cdot A(z=0, \omega)
\\
H(z, \omega) = \operatorname{e}^{-\gamma(\omega)}
\quad \text{   where   } \quad
\gamma(\omega) = \alpha/2 + j\beta(\omega)$
We epxress $\beta(\omega)$ around the frequency of interest $\omega_\text{ref}$ by using the Taylor approximation (see [Chromatic Dispersion](Chromatic%20Dispersion.md)) and ignore all terms but the one with $\beta_2$.

$A(z, w) = \operatorname{e}^{-j\frac{\beta_2}{2} \omega^2 z} \cdot A(z=0, \omega)
\\
\frac{\partial A}{\partial z} = -j \frac{\beta_2}{2} \omega^2 A$
Since we assume that the envelope of $a(z, t)$ changes only slowly with time but it is a signal modulated to a carrier frequency, we write $\omega^2A$ as the second derivative of $a$ with respect to time and get the term for CD as in the NLSE:

$\frac{\partial A}{\partial z} = - j \frac{\beta_2}{2} \frac{\partial^2 A}{\partial t^2}$
More terms from the Taylor approximation can be included. This leads to additional $\beta_n$ terms in the NLSE and describes the propagation more accurately.

### Nonlinear Phase Noise

When considering a frequency independent refractive index $n$, we write the propagation constant as

$\beta = k_z = k_0 n$
Using first order pertubation theory, we extend the refractive index with the [Kerr Coefficient](Kerr%20Coefficient.md) $n_2$ and thereby include a power dependency into $\beta$. The [Optical Intensity](Optical%20Intensity.md) $I$ is the power per unit area.

$n = n_0 + n_2 I
\newline 
\beta = \beta_0 + k_0 n_2 P/A_\text{eff} = \beta_0 + \gamma P$
Above, we defined $\gamma = k_0 n_2 / A_\text{eff} = 2\pi n_2 /( A_\text{eff} \lambda)$ as the **nonlinear coefficient**. It has the unit $1/(\text{W} \cdot \text{m})$ and a typical value could be $1.3 \cdot 1/(\text{W} \cdot \text{km})$.

A signal propagating in a fiber accumulates a phase shift that increases linearly with $z$. The amount of phase shift, which is accumulated due to the nonlinear refractive index, is calculated as

$\phi_\text{NL} = \int_0^L (\beta - \beta_0) dz = \int_0^L \gamma P(z) dz = \gamma P_\text{in} L_\text{eff}$
Here, we used the effective length $L_\text{eff}$, which is defined as $L_\text{eff} = \frac{1-\exp(-\alpha L)}{\alpha}$ and can in most cases of transmission be approximated via $L_\text{eff} = 1/\alpha$ since $\alpha L >> 1$.


