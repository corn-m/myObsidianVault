# Scattering

In large parts following *Agrawal - Fiber Optic Communication Systems*, chapter 2.6.

**Inelastic vs. Elastic:**

In inelastic scattering, the photon energy remains unchanged. In elastic scattering, the frequency of the scattered light is shifted down, which means reduced photon energy.

**Stokes Shift**

In inelastic scattering processes, the incoming frequency is higher than the scattered one. This difference in frequencies is called the Stokes shift. Sometimes it is used to denote the resulting energy difference.

$\Delta E_\text{photon} = E_\text{out} - E_\text{in} = h ( \nu_\text{out} - \nu_\text{in} )$
**Phonons**

>     Lattice vibrations of solid state media are quantized as phonons. One distinguishes two types of those:
>
>     - **Acoustic phonons** are related to long-wavelength vibrations, where neighbored ions oscillate nearly in phase. They have relatively low frequencies in the gigahertz region and are related to Brillouin scattering.
>     - **Optical phonons** involve the oscillation of neighbored ions with a phase difference around 180°. They have much higher frequencies in the terahertz region and are related to Raman scattering.

    From [RP Photonics](https://www.rp-photonics.com/delayed_nonlinear_response.html) 

**Rayleigh vs. Raman vs. Brillouin**

Rayleigh: **elastic** scattering process.

Raman: **inelastic** scattering process. The energy difference leads to the **generation of an optical phonon**.

Brillouin: **inelastic** scattering process. The energy difference leads to the **generation of an acoustic phonon**.

**Stimulated Brillouin Scattering (SBS)**

The physical principle at the basis of Brillouin scattering is electrostriction, which describes the mechanical compression of materials due to the presence of an electric field.

SBS occurs only in the backward direction in single mode fibers.

The Brillouin shift is given by $f_B = 2n v_A / \lambda_p$ where $v_A$ is the acoustic velocity of the medium and $\lambda_p$ is the pump wavelength. For communication in a (silica) single mode fiber, where $v_A = 5,96 \text{km/s}$ and $\lambda_p = 1.55\mu m$, the shift calculates to $v_B=11.1 \text{GHz}$. The shift scales with the pump frequency.

Stimulated Brillouin scattering arises after spontaneous Brillouin scattering. The scattered wave beats with the pump and creates a frequency component at the acoustic frequency. The acoustic and scattered wave act as sources for each other and create a positive feedback loop. All the power from the pump can thereby be transferred to the scattering frequency.

The Brillouin scattering goes from spontaneous to stimulated when a power threshold is exceeded. The exact value of the average threshold power depends on the modulation format (RZ versus NRZ) and is typically ∼5 mW. SBS does not produce inter-channel cross talk in WDM systems because the 10-GHz frequency shift is much smaller than typical channel spacing.

**Stimulated Raman Scattering (SRS)**

The physical principle at the basis of Raman scattering is the the **scattering of photons with the silica molecules**. The pump photons lead to the radiation of photons at a lower frequency while the remaining energy is absorbed by silica molecules, which end up in an excited vibrational state. No acoustic wave is involved.

SRS can occur **both in the forward and the backward direction** in single mode fibers.

The Raman scattering goes from spontaneous to stimulated when a power threshold is exceeded.





not finished, continue from page 51 in agrawal


