# Kramers-Kronig Relations

The Kramers-Kronig relations describe how the real- and imaginary part of the [Susceptibility](Susceptibility.md) are related.
One can be calculated if the other one is known.

$\chi_r(\omega) = - \frac{2}{\pi} \mathcal{P} \int_{0}^{\infty} \frac{\omega_0\chi_i(\omega_0)}{\omega_0^2-\omega^2} \mathrm{d\omega_0}$
$\chi_i(\omega) = \frac{2}{\pi} \mathcal{P} \int_{0}^{\infty} \frac{\omega\chi_r(\omega_0)}{\omega_0^2-\omega^2} \mathrm{d\omega_0}$