# Self Phase Modulation

The term self **phase modulation (SPM)** refers to the third order nonlinear optical process, in which three photons of the same energy interact to generate one photon of the same energy. The corresponding polarization frequency component is calculated as

$\omega_p = \omega_1 + \omega_1 - \omega_1 = \omega_1$
The nonlinear polarization responsible for this effect is described by

$\underline P_{SPM}(z, t, \omega_1) = \frac{3}{4} \varepsilon_0 \chi^{(3)} \vert \underline E (z, t, \omega_1) \vert^2 \underline E (z, t, \omega_1)$
Inserting this polarization into the [nonlinear wave equation](Wave%20Equations.md#in-isotropic-homogeneous-nonlinear-media) gives us

$\frac{\partial \underline E}{\partial z} = -j \,a\, \underline E
\qquad \text{where \qquad}
a = \frac{3}{8} \frac{\omega_l}{cn} \chi^{(3)} \vert \underline E \vert^2 \in \mathbb{R}$
The $\exp\bigl(-j(k_{p,l} -k_l)z \bigr)$term, that is normally seen in the NL wave equation, goes to $1$ here since $k_{p,l} = k(\omega_1) + k(\omega_1) - k(\omega_1) = k_l$ (phase matching). We see that the coefficient $a$ is purely real (assuming $\chi^{(3)} \in \mathbb{R}$).
The interpretation of this is, that the change of the complex electric field amplitude along the z-axis happens in the form of a nonlinear phase shift $\phi_\text{SPM}$.

**More details should be added**



![image.png](Assets/Self%20Phase%20Modulation.assets/image.png)

From NLO Lecture Notes (Figure 1.10, Christian Koos)
