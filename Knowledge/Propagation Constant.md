# Propagation Constant

Not so sure if the information below aligns with the way the propagation is normally described in literature. Until this note is updated, refer to the article on [Chromatic Dispersion](Chromatic%20Dispersion.md) for the propagation constant (09.09.2024)



The propagation constant $\gamma$ of a propagating mode in a waveguide describes how amplitude and phase evolve. If the propagation is assumed in the direction of the z-axis, we can write

$A(z, t) = A(z=0) \mathrm{e}^{j\omega t - \gamma z}
\qquad \text{where} \quad
\gamma = \alpha + j \beta$
In lossless media, $\alpha = 0$ and $\gamma$ is purely imaginary. 

The phase constant $\beta$ is **sometimes also called propagation constant**. It is calculated as the product of the free space wavenumber $k_0$ and the mode's effective [index](Refractive%20Index.md) $n_\text{eff}$ and therefore contains information on the wavelength in the medium.

$\beta = k_z = k_0 n_ \text{eff} = \frac{\omega}{c_0} n_\text{eff}(\omega) % = n_1 k_0 \sin \vartheta_1 $