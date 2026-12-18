# Wave Equations

### In isotropic homogeneous linear media

$\nabla^2\vec E(\vec r, t) = \frac{n^2}{c^2} \frac{\partial^2\vec E(\vec r, t)}{\partial t^2} $
### In isotropic homogeneous nonlinear media

$\nabla^2\vec E - \frac{n^2}{c^2} \frac{\partial^2\vec E}{\partial t^2} = \mu_0 \frac{\partial^2 \vec P_\text{L}}{\partial t^2} + \mu_0 \frac{\partial^2 \vec P_\text{NL}}{\partial t^2}$
By using the SVEA (slowly varying envelope approximation) and a retarded time frame, we can land at the following first order differential equation that describes the evolution of the complex field amplitudes during propagation through a nonlinear medium (propagation along $z$, field directions along $x$).

$\frac{\partial \underline E'(z', t', \omega_l)}{\partial z'} = -j \frac{\omega_l}{2\varepsilon_0cn} \underline P_\text{NL}'(z', t', \omega_l) \mathrm{e}^{-j(k_{p,l}-k_l)z'}$
The nonlinear polarization on the right hand side can be interpreted as the source of electric field components with the same oscillation frequency $\omega_l$. The nonlinear polarization can cause amplification, absorption or phase shifts, depending on the relative phase between $E$ and $P$. For details on this relative phase, see [Frequency and wavenumber of polarization waves](Dielectric%20Polarization%20P.md#frequency-and-wavenumber-of-polarization-waves-omegal-kp-l).
