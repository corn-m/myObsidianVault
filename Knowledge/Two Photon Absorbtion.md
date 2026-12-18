# Two Photon Absorbtion

### Regular two photon absorbtion (TPA)

Similarly to [Self Phase Modulation](Self%20Phase%20Modulation.md), this is a third order nonlinear effect in which multiple photons of frequency $\omega_1$. We observe the polarization contribution

$\underline P_{TPA}(\omega_1) = \frac{3}{4} \varepsilon_0 \underline\chi^{(3)} \vert \underline E (\omega_1) \vert^2 \underline E (\omega_1)$
In TPA, we consider a susceptibility that is purely imaginary, i.e. $\underline\chi^{(3)} = j\underline\chi_i^{(3)}$. Inserting the above polarization into the [nonlinear wave equation](Wave%20Equations.md#in-isotropic-homogeneous-nonlinear-media) yields 

$\frac{\partial\underline E(\omega_1)}{\partial z} = \frac{3\omega_1}{8cn}\chi_i^{(3)} \vert\underline E(\omega_1)\vert^2 \underline E(\omega_1)$
Since $\chi^{(3)}_i$ is negative in most real cases, the above differential equation states that two photon absorption leads to an attenuation of the electric field $\underline E(\omega_1)$ (since it's derivative in $z$ points in the opposite direction of the field itself).

### Cross two photon absorption (XTPA)

Similarly to [Cross Phase Modulation](Cross%20Phase%20Modulation.md), this is a third order nonlinear effect in which waves of two distinct frequencies $\omega_1$ and $\omega_2$ interact. We observe the polarization contribution

$\underline P_{XTPA}(\omega_1) = \frac{6}{4} \varepsilon_0 \underline\chi^{(3)} \vert \underline E (\omega_2) \vert^2 \underline E (\omega_1)$
In XTPA, we consider a susceptibility that is purely imaginary, i.e. $\underline\chi^{(3)} = j\underline\chi_i^{(3)}$. Inserting the above polarization into the [nonlinear wave equation](Wave%20Equations.md#in-isotropic-homogeneous-nonlinear-media) yields 

$\frac{\partial\underline E(\omega_1)}{\partial z} = \frac{3\omega_1}{4cn}\chi_i^{(3)} \vert\underline E(\omega_2)\vert^2 \underline E(\omega_1)$
Since $\chi^{(3)}_i$ is negative in most real cases, the above differential equation states that cross two photon absorption leads to an attenuation of the electric field $\underline E(\omega_1)$ (since it's derivative in $z$ points in the opposite direction of the field itself).

### Physical interpretation

One can imagine two photon absorption as a process in which two photons of energy $\hbar\omega_1$ interact and cause a transition from a real energy state A into another real energy state B with an energy that is $2\hbar\omega_1$ higher. The relaxation usually happens via a non radiative transmission which explains the attenuation of the wave.
In cross two photon absorption, two photons of different frequencies interact and excite the state by an energy difference of $\hbar\omega_1+\hbar\omega_2$. Also here, the relaxation is non radiative.

![image.png](Assets/Two%20Photon%20Absorbtion.assets/image.png)

In both cases, the intensity diminishes since two photons excite the medium but no new photons are generated. The higher the photon density, the more likely it is that two photon absorption happens. Therefore, the attenuation scales quadratically with the intensity. 

$\frac{\partial I(\omega_1)}{\partial z} \propto -\chi_i^{(3)} I^2(\omega_1)
\qquad \text{and} \qquad
\frac{\partial I(\omega_1)}{\partial z} \propto -\chi_i^{(3)} \bigl( I^2(\omega_1) + 2I(\omega_1)I(\omega_2) \bigr)$

