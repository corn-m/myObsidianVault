# Dispersion

Merge this note with [Chromatic Dispersion](Chromatic%20Dispersion.md)

**Dispersion** is a term that groups a number of different effects. All of them invlve the dependence of the propagation speed of a signal on some parameter of the medium.

Taken from *Agrawal - Fiber-Optic Communication Systems*

## Intermodal dispersion

In multimode fibers, some pulse broadening can be observed as different modes propagate with different velocities.

## Chromatic dispersion

In single mode fibers, intermodal dispersion is avoided. However, since the effetice index $n$ is a function of frequency, different spectral components of a signal still travel at slightly different group velocities. This effect is called **chromatic dispersion** (CD) or also **group velocity dispersion** (GVD).

We differentiate between two different contributions to CD:

    1. Material dispersion: depends on the dependence of $n$ on the frequency
    2. Waveguide dispersion: depends on the waveguide geometry and the core and cladding refrective indices. Can be engineered/tuned (e.g. dispersion-shifted fiber, dispersion-flattened fiber, dispersion-compensating fiber)

According to [RP-photonics](https://www.rp-photonics.com/group_velocity_dispersion.html), the GVD parameter, which can for example be 17ps/(nm x km), relates to $\beta_2$ via 

$D_\lambda = - \frac{2\pi c}{\lambda^2} \beta_2$      or, the other way around,     $\beta_2 = -\frac{\lambda^2}{2\pi c}D_\lambda$

## Polarization mode dispersion (PMD)

Different polarization modes travelling at different speeds. Signals that are multiplexed on two polarizations might arrive at the receiver at different times or even mix.

PMD arises due to birefringence in the fiber.

## Dispersion Compensation

*Agrawal - Fiber Optic Communication Systems* has chapter 8 devoted to management of dispersion. Chapter 8.7 treats electronic, i.e. DSP based dispersion compensation and is split into 8.7.1 for trasnmitter side compensation and 8.7.2 for receiver side compensation techniques.

In *Kumar - Fiber Optic Communications*, the same filter transfer function is noted in eq. (11.55) 

In coherent reception, where the phase information is kept, the effect of chromatic dispersion can be inverted by applying an equalization filter with frequency response

$H(\omega) = \exp(-j \omega^2 d_a /2)$

where $d_a$ is the cummulated dispersion along the entire link and calculated as

$d_a = \int_{0}^{L} \beta_2(z) dz$.

## TMP

The GVD parameter $\beta_2 = \partial^2 \beta / \partial \omega^2$ determines how much an optical pulse broadens on propagation in a single-mode fiber.

The **group velocity** is defined as the inverse derivative of the wavenumber with respect to the angular frequency.

$v_g = \biggl( \frac{\partial \beta}{\partial \omega} \biggr)^{-1}
= \biggl( \frac{\partial}{\partial \omega} \frac{\omega}{c} \biggr)^{-1}
= \biggl( \frac{\partial}{\partial \omega} \frac{\omega n(\omega)}{c_0} \biggr)^{-1}
= c_0 \biggl( \frac{1}{n(\omega) + \omega n'(\omega)} \biggr)^{-1}$
We define the group refractive index as $n_g(\omega) = n(\omega) + \omega n'(\omega)$ and can then write

$v_g = \frac{c_0}{n_g(\omega)}$

