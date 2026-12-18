# Susceptibility

The **electric susceptibility** is denoted as $\chi$ and is a complex quantity relating the electric field with the [Dielectric Polarization P](Dielectric%20Polarization%20P.md). It also defines the [Refractive Index](Refractive%20Index.md) of a medium.

Strictly speaking, $\chi(t, \vec{r})$ in the time domain is the *influence function* and only it's Fourier transform $\chi(\omega, \vec{r})$ is called *susceptibility*.

We can decompose $\underline{\chi}(\omega)$ into it's real and imaginary part.

$\underline{\chi}(\omega) = \chi_r(\omega) + \mathrm{j} \chi_i(\omega)$
The [Kramers-Kronig Relations](Kramers-Kronig%20Relations.md) describe how the real part can be calculated if the imaginary part is known and vice versa.









### Modelling the linear susceptibility

A simplified model for the susceptibility $\underline{\chi}(\omega)$ is derived through the Lorentz oscillator. We imagine how an electron that is bound to an atom's nucleus behaves under the influence of an externally applied electric field $E$ that we assume to be directed along the x-axis.
For small electric fields, the displacement increases linearly. The below equation follows from Newton's second law relating mass times acceleration on the left to the sum of all forces on the right. The forces are 1st the force of the external electric field on the electron, 2nd the restoring force from the nucleus and 3rd a term describing the damping of the oscillation.

$m_e \frac{\mathrm{d}^2x}{\mathrm{d}t^2} = -eE - m_e\omega_r^2x  -m_e\gamma_r \frac{\mathrm{d}x}{\mathrm{d}t}$
Assuming that $E$ has a harmonic time dependency and switching over to the Fourier spectra, a time derivative becomes a multiplication with $j\omega$ and we can solve for $\tilde x(\omega)$.

$\tilde x(\omega) = - \frac{e}{m_e} \cdot \frac{\tilde E(\omega)}{\omega_r^2-\omega^2 + j\gamma_r\omega}$
The electric polarization $\vec P$ is calculated as the individual atoms dipole moment $\vec p$ times the number of atoms (per unit volume) $N$, which in turn is calculated as charge times displacement, in this case $\vec p = - e \vec x$.

$\tilde P = \frac{e^2N}{m_e \omega_r^2} \cdot \frac{\omega_r^2}{\omega_r^2-\omega^2 + j\gamma_r\omega} \tilde E(\omega)$
Note that we expanded the fraction with $\omega_r^2$. We divide the the first fraction by $\varepsilon_0$ and define $\chi_0$ as

$\chi_0 = \frac{e^2N}{\varepsilon_0 m_e \omega_r^2}$
Going back to the susceptibility, we can separate real and imaginary part to obtain

$\chi_r(\omega) = \frac{(\omega_r^2 - \omega^2) \omega_r^2}{(\omega_r^2 - \omega^2)^2 + \omega^2\gamma_r^2} \chi_0
\qquad
\chi_r(\omega) = - \frac{\omega \gamma_r \omega_r^2}{(\omega_r^2 - \omega^2)^2 + \omega^2\gamma_r^2} \chi_0$
![image.png](Assets/Susceptibility.assets/image.png)

The above plots give a qualitative sketch of the real part (left) and the **negative** imaginary part (right) of $\underline\chi(\omega)$. The real part is $0$, whereas the imaginary part has a peak at the resonance frequency.
When taking into account more than one kinds of electrons in the medium, we find that there are multiple resonant frequencies. The susceptibility becomes a sum of the above terms where each summand marks the contribution of one of these resonant frequencies.

![image.png](Assets/Susceptibility.assets/image%20(2).png)



### Modelling the nonlinear susceptibility

When aiming to model the susceptibility more accurately, we consider a more detailed restoring for acting on the electron that is displaced by the incoming electric field.
So far, we assumed the restoring force between nucleus and electron to be

$F_r = - m_e\omega_r^2x$
This is because the potential $\phi(x)$ has a quadratic dependency on $x$ and the resulting force, being the gradient of $\phi(x)$, scales with $x$ linearly. However, this quadratic approximation of $\phi(x)$is only valid for small deviations from $x=0$ and higher order terms  become noticeable at larger displacements.

![image.png](Assets/Susceptibility.assets/image%20(3).png)

Considering these higher order terms, the equation of motion becomes:

$m_e \frac{\mathrm{d}^2x}{\mathrm{d}t^2} = -eE - m_e\gamma_r \frac{\mathrm{d}x}{\mathrm{d}t} - m_e\omega_r^2x - ax^2 - bx^3$
These nonlinear terms lead to nonlinear terms in the [Dielectric Polarization P](Dielectric%20Polarization%20P.md) and are one of the reasons (?) reason for the observation of nonlinear optical effects.


