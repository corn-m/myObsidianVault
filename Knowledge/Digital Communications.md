# Digital Communications

This note describes the different conversions between signals from the information source to the receiver.
The notebook **theory_communication_system.ipynb** can be read side by side to this note in order to visualize the signals and spectra along the transmission path.

### Symbol Source

> The **symbol** to be transmitted is chosen from a discrete **alphabet of M complex values**.

$\underline a_k \in \{ \underline a_1, \underline a_2, \dots, \underline a_M \}, \underline a_i\in \mathbb{C}$
> One modulation symbol carries $\log_2(M)$ bits of information. These symbols are generated at the **symbol rate** $R_S=1/T_\text{sym}$.

The **symbols** are a `complex`, `digital` quantity.

### Transmission Filter / Pulse Shaper

> See also [Pulse Shaping](Pulse%20Shaping.md).
>
> We represent the waveform that carries the information as the **complex baseband signal** $\underline x(t)$. It is expressed as the sum of the symbols $\underline a_k$ multiplied with the impulse response $g_T(t)$ of the **transmitting filter** (or **pulse shape**):

$\underline x(t) = \sum_{k=-\infty}^{\infty} \underline a_k g_T(t-kT)
\,=\, x_I(t) + jx_Q(t)$
> The real and imaginary part of the signal are called the in-phase and quadrature component respectively.
>
> In the case of a purely real signal $x(t)$, the spectrum satisfies $X(-f)=X^*(f)$, which means that the positive and negative part of the spectrum carry the same information and we refer to only the positive part as **single sideband (SSB)**.
>
> We can distinguish between **return-to-zero (RZ)** and **nonreturn-to-zero (NRZ)** formats. In RZ, the pulse is shorter than the bit period and the amplitude returns to zero before the bit slot is over. In NRZ, the amplitude does not drop between consecutive 1s. Usage of NRZ can reduce the necessary bandwidth.

The **complex baseband signal** is a `complex` quantity and can be represented `digitally`.

### Modulation onto the Carrier Frequency

> The **passband signal** is what we call it when we modulate the baseband signal onto a carrier of frequency $f_c$. We assume a complex baseband signal $\underline x(t)$.

$u(t) = \mathcal{Re} \{ \underline x(t) \operatorname{e}^{j2\pi f_ct} \}
     = x_I(t)\cos(2\pi f_ct) - x_Q(t)\sin(2\pi f_ct)$
> The complex baseband signal $x(t)$ has bandwidth $W$, with it's spectrum stretching from $-W/2$ to $W/2$. The passband signal's spectrum lies between $f_c-W/2$ and $f_c+W/2$.

The **passband** **signal** is a `physical` quantity and therefore purely `real`.

### Transport Through the Channel

> This modulated signal $u(t)$ is transmitted through the **channel**, which is described by it's **frequency response** $C(f)$. Apart from other impairments/influences, the channel introduces **noise** described by $N(f)$.
>
> In the frequency domain, the channel's output, or the received signal, is calculated as a multiplication of transmit signal and channel frequency response:

$V(f) = U(f)C(f) + N(f)$
The **received signal** after the channel is still a `physical`, `real` quantity.

### Demodulation

> To convert the received bandpass signal $v(t)$ back to a baseband signal $y(t)$, it is multiplied with the carrier signals $\cos(2 \pi f_c t)$ and $\sin(2 \pi f_c t)$ separately and each of the signals is low-pass filtered. The resulting signals correspond to the in phase and quadrature components, respectively.
>
> If we do not consider any influence from the channel (we assume $v(t)=u(t)$), we can make the calculations stated below in **derivation A** and get the following outputs from the low-pass filters:

$\mathcal{LP}\{ u(t) \cdot \cos(\omega_c t) \} = \frac{1}{2} x_I(t)$
$\mathcal{LP}\{ u(t) \cdot \sin(\omega_c t) \} = -\frac{1}{2} x_Q(t)$
The multiplication with the carrier signals and low-pass filtering is done `physically`. Afterwards, the separate in-phase and quadrature signals can be converted from analog to digital and be combined in the `digital` domain. 

### Receiver Filter

> At the receiver, the complex received signal $\underline y(t)$ is again passed through a linear filter with the impulse response $g_R(t)$.
>
> In order to maximize the SNR, the receiver filter has to be matched to the joint impulse response of the transmission filter and the channel, i.e.

$G_R(f) = \bigl( C(f)G_T(f) \bigr)^*$
The filtering of the `complex` received signal is done in the `digital` domain.

### Detection

> Finally, the individual symbols are extracted from the received signal waveform. To do so, the signal is first down-sampled. Timing synchronization is necessary to determine the optimum timing instance.
>
> After down-sampling, the detector decides which symbol from the original alphabet is closest to the received sample.







### Schematic representation of the components of a communication system

[Craft whiteboard](https://docs.craft.do/whiteboard/7809ee0e-543b-56f6-ca27-3fb4416dd113/16ba72a7-7e5f-46ac-8e1d-2481b8b73cd9/3F151CD9-5AFE-41FC-A687-A5E6CA69A3C5)



### Derivation A

We write $\omega_c$ instead of $2\pi f_c$. The received signal is $u(t)$.

$  u(t) = x_I(t)\cos(\omega_c t) - j\sin(\omega_c t)$
We multiply by $\cos(\omega_c t)$.

$u(t) \cdot \cos(\omega_c t) = x_I \cos^2(\omega_c t) - x_Q \cos(\omega_c t)\sin(\omega_c t)
\\ \qquad \qquad \qquad = x_I\biggl(\frac{1}{2} + \frac{1}{2} \cos(2\omega_c t)\biggr) - x_Q\biggl(\frac{1}{2} \sin(2\omega_c t)\biggr)$
Next, we filter the signal with a low-pass filter. The components at higher frequencies are filtered out and we obtain the in-phase component.

$\mathcal{LP}\{ u(t) \cdot \cos(\omega_c t) \} = \frac{1}{2} x_I(t)$
For the quadrature part, we multiply by $\sin(\omega_c t)$.

$u(t) \cdot \sin(\omega_c t) = x_I \sin(\omega_c t)\cos(\omega_c t) - x_Q \sin^2(\omega_c t)
\\ \qquad \qquad \qquad = x_I\biggl(\frac{1}{2} \sin(2\omega_c t)\biggr) - x_Q\biggl(\frac{1}{2} + \frac{1}{2} \cos(2\omega_c t)\biggr)$
Again, after low-pass filtering we are only left with the quadrature component of the signal.

$\mathcal{LP}\{ u(t) \cdot \sin(\omega_c t) \} = -\frac{1}{2} x_Q(t)$