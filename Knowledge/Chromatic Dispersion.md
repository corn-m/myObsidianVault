# Chromatic Dispersion

Also named **Group Velocity Dispersion**.

See also [Dispersion](Dispersion.md).

In photonics, the term **dispersion** relates to the frequency dependence of the refractive index.

> The chromatic dispersion of an optical material describes the phenomenon that the phase velocity and group velocity of light propagating in a transparent medium depend on the optical frequency.

from [RP Photonics](https://www.rp-photonics.com/chromatic_dispersion.html)

To quantize the effect of chromatic dispersion, we look at the Taylor approximation of the propagation constant of a waveguide, see below.

### Frequency dependent propagation

The complex amplitude $\underline{A}(z, t)$ describes the propagation of light in an optical waveguide. At the end ($z = L$) of the waveguide, the signal becomes

$\underline{A}(z=L, t) = \underline{A}(z=0, t) \ast \underline{h}_\text{f}(t) \qquad \text{(time domain)}\\
\underline{\tilde{A}} (z=L, \omega) = \underline{\tilde{A}}(z=0, \omega) \cdot \underline{H}_\text{f}(\omega) \qquad \text{(freq. domain)}$
where $\underline{h}_\text{f}$ and $\underline{H}_\text{f}$ are the impulse response and the frequency response of the linear optical channel.

For a homogeneous waveguide we write

$\underline{H}_\text{f}(\omega) = \mathrm{e}^{-\underline{\gamma}(\omega)\cdot L}$
The complex propagation constant

$\underline{\gamma}(\omega) = \frac{\alpha}{2} + j\beta$
is typically assumed to have a frequency independent loss $\alpha$ (in the frequency range of interest) and a phase constant $\beta$ that can be approximated near the reference frequency $\omega_\text{ref}$ via a Taylor series as

$\beta(\omega + \omega_\text{ref}) = \beta_0 + \beta_1 \omega + \frac{1}{2} \beta_2 \omega^2 + \frac{1}{6} \beta_3 \omega^3 + \dots \\
\text{where  } \beta_m = \frac{\partial^m\beta}{\partial \omega^m} \bigg| _{\omega = \omega_\text{ref}}$
The channel frequency response then becomes

$\underline{H}_\text{f} (L, \omega) = \mathrm{e}^{-\frac{\alpha}{2}L} \cdot \mathrm{e}^{-j \beta_0 L} \cdot \mathrm{e}^{-j \beta_1 \omega L} \cdot \mathrm{e}^{-j\frac{1}{2} \beta_2\omega^2 L} \cdot \mathrm{e}^{-j\frac{1}{6} \beta_3\omega^3 L} \cdot \dots$
Each term describes a separate effect. These effects are:

| $\alpha$  | loss                 |
| --------- | -------------------- |
| $\beta_0$ | phase rotation       |
| $\beta_1$ | group delay          |
| $\beta_2$ | Chromatic Dispersion |
| $\beta_3$ | dispersion slope     |
