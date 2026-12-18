# Pulse Shaping

The pulse shaper is the block in a communication system that is fed with a symbol out of the discrete set of symbols (also *modulation alphabet*, *constellation*) and translates this symbol into a continuous time, analog waveform. It is tied closely to the digital-to-analog converter.

The shape of the pulse is of great importance. Each pulse shape has it's own bandwidth and therefore affects the entire signal's bandwidth.

See also [Nyquist Criterion](Nyquist%20Criterion.md) for the relation between pulse shape and ISI free transmission.

For practical implementation of a pulse shaping filter, a [FIR Filter](FIR%20Filter.md) can be used.

### Power Spectrum of the Pulse Shaped Signal

A derivation of the spectrum of the signal

$\underline x(t) = \sum_{k=-\infty}^{\infty} \underline a_k g_T(t-kT)$
which describes the pulse shaped symbols $\underline a_k$ can be found in *Proakis - Communication Systems Engineering*, 2nd edition chapter 8.2.1.

After a very lengthy discussion, the point is: the spectrum of the signal $x(t)$ is a scaled version of the pulse shape's spectrum plus a term that depends on the information sequence. However, this second term can be eliminated if the symbol sequence has zero mean, i.e. if the constellation is symmetric around $0$ and all symbols have the same probability.

### Sinc

The sinc function is defined as

$\operatorname{sinc}(t) = \frac{\sin(\pi t)}{\pi t}$
At all sampling instances $t = kT$, other than $k=0$, it becomes zero and is therefore very well suited for avoiding inter symbol interference (ISI). See a graph of two sinc-pulses below.

The sinc pulse however decays slowly as $\sim 1/|t|$ and therefore might cause strong ISI if the sampling is not optimally timed.

![Image.png](Assets/Pulse%20Shaping.assets/Image.png)

### Raised Cosine

The pulse shape known as raised cosine with *roll-off factor* $\rho \in [0, 1]$ is defined as

$s(t) = \operatorname{sinc}(t/T) \frac{\cos(\pi\rho t/T)}{1-4\rho^2t^2/T^2}
\text{ for } t\ne 0$
where T is the symbol duration/inverse of the symbol rate. There is no ISI since $s(kT) = 0$ for $k \ne 0$. This shape decays as $\sim 1/|t|^3$ for $\rho>0$ and is therefore more tolerant to non-ideal sampling.
The spectrum of this pulse however is broader than that of $\operatorname{sinc}$ and is described by

![image.png](Assets/Pulse%20Shaping.assets/image%20(2).png)

The **bandwidth** of the RC-filter is, as can be seen from the definition, $R_S (1+\rho)$.

![image.png](Assets/Pulse%20Shaping.assets/image%20(3).png)

Pulse shape and spectrum of a raised cosine, taken from *Proakis - Digital Communications* (Figure 9.2-7)

### Root Raised Cosine (RRC)

The root raised cosine pulse shape is defined by taking the square root of the raised cosine spectrum.

$S_{rrc} = \sqrt{S_{rc}(f)}$
In an ideal channel with the response $C(f) = 1$, using the RRC filter in both transmitter and receiver leads to an overall frequency response in the form of a raised cosine.

![image.png](Assets/Pulse%20Shaping.assets/image%20(4).png)

from: [link](https://ntrs.nasa.gov/api/citations/20120008631/downloads/20120008631.pdf)

Instead of $\beta$, I usually use $\rho$.

When calculating the coefficients, there are three critical points. One is located at $t=0$, where the denominator of the sin-term vanishes. In the limit the transfer function becomes $h(t\to 0)= \frac{2\rho}{\pi} - \frac{1-\rho}{2}$. At the two points $t = \pm \frac{T}{4\rho}$, the large denominator vanished. The coefficients for these two points can be calculated by evaluating the limit that is shown here:

![Image.png](Assets/Pulse%20Shaping.assets/Image.png)

Here, $c = \frac{4\rho t}{T}$ and c goes to 1.







![image.png](Assets/Pulse%20Shaping.assets/image%20(5).png)
