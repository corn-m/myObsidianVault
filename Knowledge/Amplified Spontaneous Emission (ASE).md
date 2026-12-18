# Amplified Spontaneous Emission (ASE)

Spontaneous emission is the result of a spontaneous transition from an excited state to a lower energy state in a physical medium, accompanied by the emission of a photon.

In an optical amplifier, photons that are generated because of spontaneous emission can undergo amplification. This ASE can be considered as a noise term.

### Lumped EDFA fiber link

In simulation, we characterise the amplifier by using the parameters gain $G$ and noise figure $F_n$. See *Kumar - Fiber optic communications* section 6.5.5 for more details.

The SNR is calculated as $\text{SNR} = \frac{E_S}{N_\text{ASE}}$, where $E_S$ is the average symbol energy. At the end of the link with $N_S$ spans of length $L_S$, the noise PSD per polarization due to ASE is

$N_\text{ASE} = N_S(G_\text{lin} - 1)h\nu_s n_{sp}$.  (see Essiambre eq. 54)

Here, the linear gain should compensate completely for the fiber attenuation (i.e. $G_\text{lin} = \text{e}^{\alpha L_S}$), $\nu_s$ is the carrier frequency and $n_\text{sp}$ is the spontaneous emission factor.

The noise figure and spontaneous emission factor are related by **eq. (6.104) in Kumars book**:

$n_{sp} = \frac{GF_n-1}{2(G-1)}$
