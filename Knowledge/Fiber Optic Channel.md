# Fiber Optic Channel

This note aims to provide a list of all effects that can occur and can be taken into account when describing the propagation of a signal through and optical fiber, as is the case in [Optical Communications](Optical%20Communications.md).
A lot of information is gathered from *Essiambre, Kramer - Capacity Limits of Optical Fiber Networks*.

### The following effects are **not** taken into account:

Second order nonlinear effects. This is because $\chi^{(2)}$ vanishes in media that exhibit molecular symmetry, like $\text{SiO}_2$ (silica).

Third order nonlinear effects which produce new frequencies, like third harmonic-generation and four wave mixing. This is because phase matching has to be achieved for these effects to play a noticeable role.



### Digital Communication in general

See [Digital Communications](Digital%20Communications.md).

### Effects of the Fiber Optic Channel



### Amplification in Long Haul Systems

As described in *Agrawal - Fiber-Optic Communication Systems*, chapter 7.



In long haul transmission, fiber losses have to be compensated periodically so that the signal power reaches it's original value. We distinguish between **lumped amplification** (usually using erbium doped fiber amplifiers, [EDFAs](https://www.rp-photonics.com/erbium_doped_fiber_amplifiers.html)) and **distributed amplification** (usugually using **Raman amplifiers**).

In an optical fiber, the average power decreases as $\text{e}^{aL}$ for a fiber of length $L$. In distributed amplification, EDFAs are spaced with a distance of $L_A$ and their gain is chosen to be $G_A=\text{e}^{\alpha L_A}$ in order to compensate the losses of the preceeding section of fiber completely. The spacing does not necessarily have to be uniform.

![Image.png](Assets/Fiber%20Optic%20Channel.assets/Image.png)

Bidirectionally pumped EDFA. Figure taken from [RP Photonics](https://www.rp-photonics.com/erbium_doped_fiber_amplifiers.html).

We call $G(\omega)$ the **gain spectrum** of the amplifier, as the gain is frequency dependent and can vary strongly between to different amplifiers.

When using amplifiers to boost the optical signal power, a certain amount of noise is always added to the signal. To quantify the performance of an amplifiers, the **amplifier noise figure** is defined as

$F_n = \frac{\text{SNR}_\text{in}}{\text{SNR}_\text{out}}$


