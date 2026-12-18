# Semiconductor optical amplifiers (SOAs)

[SOA project 1 (OFC)](../Notes/SOA%20project%201%20%28OFC%29.md)

[1] Semiconductor Optical Amplifiers - 

[2] J. Renaudier - *First 100-nm Continuous-Band WDM Transmission System with 115Tb/s Transport over 100km Using Novel Ultra-Wideband Semiconductor Optical Amplifiers*, ECOC 2017

[3] Hartmut Hafermann - *Realistic Models of Nonlinear Transmission Penalties of Semiconductor Optical Amplifiers*, JLT 09/2025

[4] A.A.M. Saleh - *Modeling of nonlinearity in semiconductor optical amplifiers*, IEEE Telecom. Conf. 1989

### Open questions

- It would be interesting to have a typical gain profile vs. wavelength plot.
How wide are SOAs, also compared to EDFAs?





### SOA modelling

In [4], a lumped model is described, which is computationally very efficient. It is referred to as the Agrawal model in various sources. Other models, like the space-resolved Connelly model are mentioned in [3], however they might not be suitable for high throughput simulation. The Agrawal model is parametrized by four parameters: the small-signal gain $G_0$, saturation power $P_\text{sat}$ which govern its static properties and the linewidth enhancement factor $\alpha_\text{H}$ and the carrier lifetime $\tau_c$ which are important in describing the time dynamics.

In [3], the Agrawal model is described to be valid only in a small vicinity of the operating point to which the parameters have been fitted, see the figure 4 below.

![Image.png](Assets/Semiconductor%20optical%20amplifiers%20(SOAs).assets/Image.png)

![Image.png](Assets/Semiconductor%20optical%20amplifiers%20(SOAs).assets/Image%20(2).png)

From [3]

**The Agrawal model, as described in [3]**

The rate equation for the carrier density $N(z, t)$ in an SOA of thickness $d$, width $W$ and length $L$, biased with a current $I$ is given by

$\frac{dN(z, t)}{dt} = \frac{I}{qdWL} - R(N(z, t))-\frac{g(N(z, t))}{dW}\frac{P(z, t)}{\hbar\omega_0}$

where $P(z, t)$ is the power and $R(N)$ is the carrier recombination rate. Generally, we assume $R(N)=AN+BN^2+CN^3$. In the Agrawal model, we linearise and write $R(N)= \frac{1}{\tau_c}N$, where $\tau_c$ is the carrier lifetime. defined as $1/( dR/dN ) $ . That already shows how $\tau_c$ depends on N and therefore on the operating point.

We also assume, that the gain $g$ is a function of carrier density $N$ as $\Gamma a(N-N_0)$. Here, $\Gamma$ is the mode confinement factor ($\approx 0.3$) and $a$ is the gain coefficient or cross section ($\approx 3\cdot 10^{-16} cm^2$). $N_0$ is the carrier density at transparency. Transparency here means that the light passes through the device without attenuation (or amplification).

*Well here I skipped summarising some lines, hard to understand.*

We define the lumped gain $h(t) :=\int_0^L g(z, t)dz$. The output power becomes $P_\text{out}(t)=P_\text{in}(t) \exp(h(t))$ and the phase $\phi_\text{out}=\phi_\text{in}-1/2 \alpha_H h(t)$. The ratio of output to input power, or gain is given by $G(t)=\exp(h(t))$. 



### Gain profile

![Image.png](Assets/Semiconductor%20optical%20amplifiers%20(SOAs).assets/Image%20(3).png)

Figure 1 a) from [2]
