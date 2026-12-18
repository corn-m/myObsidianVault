# Dielectric Polarization P

In **linear media**, the relationship between electric field $\vec{E}$ and dielectric polarization (or el. dipole moment per unit volume) $\vec{P}$ is linear:

$\vec{P}(t) = \epsilon_0 \chi^{(1)} \vec{E}(t)$
Here, $\chi^{(1)}$ is the [Susceptibility](Susceptibility.md). It can be a function of both time and space.

In **nonlinear media**, the same relationship is expressed in a more generalized way (for lossless and dispersionless media):

$\vec{P}(t) = \epsilon_0 \chi^{(1)} \vec{E}(t) + \epsilon_0 \chi^{(2)} \vec{E}^2(t) + \epsilon_0 \chi^{(3)} \vec{E}^3(t) + \dots \\
\qquad \equiv \vec{P}^{(1)}(t) + \vec{P}^{(2)}(t) + \vec{P}^{(3)}(t) + \dots$




### Polarization of two monochromatic waves in a second-order nonlinear medium

The electric field, consisting of two monochromatic waves propagating along z, reads:

$E(z, t) = \frac{1}{2} \Bigl( \underline E(\omega_1) \exp(j(\omega_1t-k_1z)) + \underline E(\omega_2) \exp(j(\omega_2t-k_2z)) + \text{c.c.} \Bigr)$
Inserting this electric field into the second order term of the polarization, which reads

$P_\text{NL}(z, t) = \varepsilon_0\chi^{(2)} E^2(z, t)$
and simplifying yields us

$P_\text{NL}(z, t) = \frac{1}{4} \varepsilon_0\chi^{(2)} \Bigl( \underline E_1^2 \exp(j2(\omega_1t-k_1z) + \text{c.c.}
\\ \hspace{2.8cm} + \underline E_2^2 \exp(j2(\omega_2t-k_2z) + \text{c.c.}
\\ \hspace{2.8cm} + 2\vert \underline E_1 \vert^2 + 2\vert \underline E_2 \vert^2
\\ \hspace{2.8cm} + 2 \underline E_1 \underline E_2 \exp \bigl(j((\omega_1+\omega_2)t-(k_1+k_2)z)\bigr) + \text{c.c.}
\\ \hspace{2.8cm} + 2 \underline E_1 \underline E_2^* \exp \bigl(j((\omega_1-\omega_2)t-(k_1-k_2)z) \bigr) + \text{c.c.}
\Bigr)$
Terms one and two in the brackets describe the effect of [Second Harmonic Generation](Second%20Harmonic%20Generation.md), terms three and four are what is called *Optical Rectification* and the last two terms describe the [Sum Frequency Generation](Sum%20Frequency%20Generation.md) and the [Difference Frequency Generation](Difference%20Frequency%20Generation.md).

### Polarization of three monochromatic waves in a third-order nonlinear medium

See [Third Order Nonlinearities](Third%20Order%20Nonlinearities.md).

### Frequency and wavenumber of polarization waves ($\omega_l, k_{p, l}$)

The [wave equation for isotropic homogeneous nonlinear media](Wave%20Equations.md#in-isotropic-homogeneous-nonlinear-media) reads:

$\frac{\partial \underline E'(z', t', \omega_l)}{\partial z'} = -j \frac{\omega_l}{2\varepsilon_0cn} \underline P_\text{NL}'(z', t', \omega_l) \mathrm{e}^{-j(k_{p,l}-k_l)z'}$
Note that on the right hand side, we see a frequency component $\omega_l$ which is a sum of both the positive and negative frequencies of the incoming electric field.
However, we also see an exponential term that is a function of both $k_l$ and $k_{p, l}$. The wavenumber $k_l$ is the one that corresponds to the frequency $\omega_l$. The wavenumber $k_{p, l}$ is the sum of the individual wavenumbers with the indices used to calculate $\omega_l$.
Since the wavenumber is generally a function of frequency, we have to consider that

$k(\omega_1) + k(\omega_2) \ne k(\omega_1 + \omega_2)$






Notes:

- Time varying polarization can act as the source of and electromagnetic field. It can therefore also annihilate and/or modulate existing frequency components. See [NL-wave equation](Wave%20Equations.md#in-isotropic-homogeneous-nonlinear-media).






