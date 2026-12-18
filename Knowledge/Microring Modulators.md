# Microring Modulators

[Simulation](../Notes/Simulation.md)

### Sources

[1] Yuan Yuan - *A 5 × 200 Gbps microring modulator silicon chip empowered by two-segment* ***Z-shape*** *junctions*, Nature Communications 2024

[2] Sacher, Poon - *Dynamics of microring resonator modulators*, Opt. Express 2008

[3] Hu, Zhang - *300-Gbps optical interconnection using neural-network based silicon microring modulator*, Communications Engineering 2023

[4] Dubé-Demers - *Analytical Modeling of Silicon Microring and Microdisk Modulators With Electrical and Optical Dynamics*, JLT 2015

[5] Netherton - *High capacity, low power, short reach integrated silicon photonic interconnects*, Photonics Research 2024 (**UCSB**)

[6] Thèse de doctorat de Erwan Weckenmann - *Applications des modulateurs en silicium pour les communications optiques haut débit à courte portée*, Université de Rennes 2023

[7] Kühl, Sebastian - *Cascaded Micro-Ring Resonator Based Reservoir Computing for Optical Equalization of PAM-4 Short Reach Signals*, JLT 2025

Here, in section  III they present a model of micro ring resonators that includes the nonlinear Kerr affect as well as free-carrier dispersion and two photon absorption. Also they include change of temperature. 





For the analytical description of how modulating the ring refractive index, the ring loss or the coupling coefficient modulates the optical output field, see [2]. There, small signal approximations are derived for the individual modulation options.

Source [4] builds upon [2] and derives an equation for the transmission if both the phase shift and the propagation loss are used for modulation.

Source [3] splits the response of the MRM into a static nonlinear (cubic) response and a transient nonlinear response.

The MRM simulation model in [6] also relies on the model from [2]. First, they fit two cubic polynomials so that they can express the effective index and the attenuation as functions of the applied voltage.

![Image.png](Assets/Microring%20Modulators.assets/Image.png)

From [6]

From [6]: For a MRR with a radius of $20 \mu m$, the cavity photon lifetime can be estimated to be $\sim 43ps$, whereas the round-trip time is around $1ps$. This should motivate the consideration of past states of the system in the calculation of it's transmittance, in theory infinitely many round trips should be considered.

### Facts

> The interaction between carrier concentration and propagating light can be manipulated electrically, including **carrier injection**, **accumulation**, and **depletion** (exploits the plasma dispersion effect).
>
> The EO bandwidth of the MRM is determined by the **RC time constant of the junction**, the **photon lifetime** of the microring, and the **wavelength detuning from the resonance**.
>
> The second EO bandwidth contributor, the photon lifetime of the microring $\tau_{ph}$, is characterized by the Q factor of the resonant cavity.

From [1]



> ˝The coupling and transmission coefficients are $\kappa$ and $\sigma$, respectively.

![Image.png](Assets/Microring%20Modulators.assets/Image.png)

> A general form of the transmission ($T=B/A$) function is derived (eq. 8). This formula contains time dependent round trip loss $a$, coupling coefficient $\kappa$ and the effective index $n$ as time dependent functions, as these three physical quantities can be used to modulate an incoming electric field. The Kramers-Kronig relations, which describe the coupling between refractive index and absorption, are neglected here and both factors are assumed to be independent.
>
> Then, small signal approximations are derived for the modulation of $a$, $\kappa$ and $\phi$.

From [2]



> To realize the high-speed optical interconnections based on SiMRMs, one challenge is to fabricate a Si-MRM with ultrawide E-O modulation bandwidth. Numerous studies have reported SiMRMs with E-O modulation bandwidth exceeding 50 GHz. However, to the best of our knowledge, the achievable transmission speeds of these ultrawide-bandwidth Si-MRMs have not yet exceeded 240 Gbps until now. The cause of this rate bottleneck is the limited spectral-efficiency (SE) of modulated signals when using Si-MRMs. The inherent free carrier dispersion effect and resonance nature of a Si-MRM distort the waveform of the optical signals after E-O conversion in a nonlinear fashion, thereby leading to the reduction of SE.
>
> They show the static bias voltage vs output optical power curve for a carrier injection/depletion mode MRM. They characterize the 3-dB bandwidth by plotting the S21 parameter. There is a **static, cubic nonlinearity** between input and output optical intensity.
>
> They also show the effect of a **transient nonlinearity**, which causes overshooting.

From [3]
