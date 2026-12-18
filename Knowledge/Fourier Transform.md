# Fourier Transform

See also [Fast Fourier Transform](Fast%20Fourier%20Transform.md) and [Discrete Fourier Transform](Discrete%20Fourier%20Transform.md).

### Time-continuous

$y(t) = \int_{-\infty}^{\infty} Y(f) e^{j2\pi ft}df \qquad
Y(f) = \int_{-\infty}^{\infty} y(t) e^{-j2\pi ft}dt$
### Time-discrete (DFT)

The discrete spectrum $Y_\text{k}$ has the same number of samples $N$ as the sampled signal $y_\text{n}$. The DFT extends $Y_\text{k}$ and $y_\text{n}$ periodically ($y_\text{n} = y_\text{n} + l \ast N$) and describes the signal between $-f_s/2$ and $f_s/2$ where $f_s$ is the sampling frequency.

$y_n = \frac{1}{N} \sum_{k=0}^{N-1} Y_k \mathrm{e}^{j2\pi \frac{kn}{N}} \qquad Y_k = \sum_{n=0}^{N-1} y_n \mathrm{e}^{-j2\pi \frac{kn}{N}}$
### Properties

The Fourier spectrum $\tilde \psi(\omega)$ of a real valued time domain signal $\psi(t) \in \mathbb{R}$ exhibits Hermitian symmetry (see below). Therefore, the spectrum for negative frequencies does not contain any additional information and can be reconstructed using the spectrum of the positive frequencies.

$\tilde\psi(\omega) = \tilde\psi^*(-\omega)$


![image.png](Assets/Fourier%20Transform.assets/image.png)

![image.png](Assets/Fourier%20Transform.assets/image%20(2).png)

From *Signale und Systeme - Puente León, Jäkel* 7th edition







# TMP

### Fourier series of of continuous time periodic signals

Taken from *Digital Signal Processing - Proakis*, chapter 4.1

**Periodic signals can be represented using the Fourier series**

This signal $x(t)$ is a linear combination of oscillations with the fundamental frequency $F_0$:

$x(t) = \sum_{k=-\infty}^{\infty} c_k\operatorname{e}^{j2\pi kF_0t}
\qquad \text{"synthesis equation"}$
It is a **periodic signal** and it's **fundamental period** is $T_0=1/F_0$, so it repeats again after a time $n\cdot T_0$ which corresponds to the lowest frequency component $F_0$.

The signal is **periodic** in the **time domain**.

We call this representation of the signal $x(t)$ a **Fourier series**.

We calculate the **Fourier coefficients** via

$c_l = \frac{1}{T_p} \int_{T_P} x(t)\operatorname{e}^{-j2\pi lF_0t}
\qquad \text{"analysis equation"}
$
Generally the **Fourier coefficients are complex** valued and if $x(t)$ **is purely real**, $c_k$ and $c_{k-1}$ are complex conjugates: $c_{-k} = c_{k}^\ast$.

The power of the infinite energy, finite power, periodic signal $x(t)$ can be calculated using **Parseval's relation for power signals**:

$P_x = \frac{1}{T_p} \int_{T_p} |x(t)|^2dt = \sum_{k=-\infty}^{\infty}|c_k|^2$
The signals power is the sum of the powers of each of the signal's harmonics.

The signal is periodic, and the smallest frequency it contains is the fundamental frequency $F_0$ (the inverse of the period $T_P$). **Therefore, every other frequency that is part of the signal, is an integer multiple of the fundamental frequency** (and the funamental period $T_0$ is an integert multiple of the period $T_k$ of each frequency $f_k$. If this was not the case, the signal would not be periodic.)

From this follows, that the **spectrum of a periodic signal is discrete** and has components only at the discrete points $k \cdot F_0$. It is called a line spectrum.

The **power spectral density** is simply **the square of the magnitude spectrum**.

### Fourier transform of (finite energy) aperiodic signals

Taken from *Digital Signal Processing - Proakis*, chapter 4.1

**Aperiodic signals have continuous spectra**

The spectrum of a periodic signal with fundamental period $T_P$ is discrete and the spectral lines are spaced with a distance of $F_0 = 1/T_P$. If we let the period become infinitely long, what we get is an **aperiodic signal** and with that, an **infinitesimally small fundamental frequency**. This means that **the spectrum of an aperiodic signal is continuous**.

**Derivation of the Fourier transform from the Fourier series:**

Let us consider a signal $x(t)$ that only exists in a time window smaller than $T_p$. This clearly is an aperiodic signal. We can turn this signal into a periodic one called $x_p(t)$ by repeating it with a period of $T_p$. If we let the period run to infinity, $x_p(t)$ again becomes $x(t)$.

![image.png](Assets/Fourier%20Transform.assets/image%20(3).png)

Since $x_p(t)$ is periodic, we can represent it by using the Fourier series, see the *synthesis equation* above. The coefficients $c_k$ belonging to $x_p(t)$ are found by using the *analysis equation* on the signal $x_p(t)$. Consider now the integration limits to be $-T_p/2$ to $T_p/2$. Inside of these limits, $x_p(t)$ is equal to $x(t)$, so we can replace the former with the ladder. Next, we can change the integration limits to $-\infty$ to $\infty$ since $x(t)$ is equal to $0$ everywhere outside of $\pm T_p/2$.

$c_k = \frac{1}{T_p} \int_{-\infty}^{\infty} x(t) \operatorname{e}^{-j2 \pi F_0t}$
These $c_k$ still represent the Fourier coefficients of the signal $x_p(t)$. We now **define the Fourier transform** of $x(t)$ as

$X(f) = \int_{-\infty}^{\infty} x(t) \operatorname{e}^{-j2 \pi t} dt$
We see the similarity between $c_k$ and $X(f)$ and note that the coefficients can be obtained by evaluating the Fourier transform at the point $f=kF_0$ and scaling by $1/T_p$.

$c_k = \frac{1}{T_p} X(kF_0)$
Using this knowledge to *synthesize* $x_p(t)$, we write

$x_p(t) = \frac{1}{T_p} \sum_{k=-\infty}^{\infty} X(k/T_p) \operatorname{e}^{j2 \pi kF_0t}$
As we take the limit of $T_p \to \infty$, a few things change. First, as we noted above, $x_p(t)$ becomes $x(t)$. Then let's define $\Delta f = 1/T_p$, which for $T_p \to \infty$ will turn into $df$. The discrete frequency $k\Delta f$ becomes the continuous frequency variable $f$. The sum turns into an integral:

$\lim_{T_p \to \infty} x_p(t) = x(t) = \lim_{\Delta f \to 0} \Delta f \sum_{k=-\infty}^{\infty} X(k\Delta f) \operatorname{e}^{j2 \pi k \Delta ft}$
$x(t) = \int_{-\infty}^{\infty} X(f) \operatorname{e}^{j2 \pi ft} df
\quad \text{"synthesis equation"}$
The last integral is called the **inverse Fourier transfom** and can be used to obtain the signal $x(t)$ when $X(f)$ is known.

$X(f) = \int_{\infty}^{\infty} x(t)\operatorname{e}^{-j2\pi ft} dt
\qquad \text{"analysis equation"}
$
When considering the radial frequency $\omega = 2\pi f$, the expressions become

$x(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} X(\omega) \operatorname{e}^{j \omega t} d\omega$
$X(\omega) = \int_{\infty}^{\infty} x(t)\operatorname{e}^{-j \omega t} dt
$
**Parseval's theorem** for aperiodic, finite energy signals relates the energy of a signal in time and frequency domain.

$E_x = \int_{-\infty}^{\infty} |x(t)|^2 dt
= \int_{\infty}^{\infty} |X(f)|^2 df
$
We call $S_{xx}(f)$ the **energy density spectrum** of $x(t)$. It is calculated as the magnitude square of the spectrum $X(f)$.

$S_{xx}(f) = |X(f)|^2$
**Integrating the energy density spectrum** over all frequencies yields the **total energy in the signal**.

### Fourier Series of discrete time periodic signals

Taken from *Digital Signal Processing - Proakis*, chapter 4.2

We look at the **periodic, discrete time signal** $x(n)$ with period $N$ (→ $x(n+N)=x(n)$). It's Fourier series is the linear combination of N exponential harmonics $\operatorname{e}^{j2\pi kn/N}$ indexed by $k$.

$x(n) = \sum_{k=0}^{N-1} c_k \operatorname{e}^{j2\pi kn/N}
\qquad \text{"synthesis equation"}$
Each of these harmonic exponentials can be considered an arrow of length one in the complex plane. The first one, for $k=0$, is a constant $1$ for all $n$. The second one, for $k=1$, rotates around the complex plane exactly once during the time the signal takes for one period, i.e. while $n$ goes from $0$ to $N-1$. The higher order exponentials fulfill $k$ full rotations during one period.

The lowest (nonzero) frequency that is represented is the one corresponding to $k=1$ and is expressed as $F_0 = 1/N$. Similarly to the Fourier series of continuous signals, all other frequencies present in the signal are multiples of $F_0$.

To obtain the Fourier coefficients $c_k$, the analysis equation is used:

$c_k = \frac{1}{N} \sum_{n=0}^{N-1} x(n) \operatorname{e}^{-j2\pi kn/N}
\qquad \text{"analysis equation"}$
These **coefficients** describe the **amplitude and phase** associated with the **frequency component** $s_k(n) = \operatorname{e}^{j2\pi kn/N}$ whose frequency is $f_k = k/N$. If we use a certain sampling frequency $f_S$, 

This spectrum of the periodic signal $x(n)$ is also periodic ($c_{k+N}=c_k$).

**Parseval's theorem** for discrete time, periodic signals relates the power of the signal to the sum of the powers of the individual frequency components:

$\sum_{k=0}^{N-1}|c_k|^2 = \frac{1}{N} \sum_{n=0}^{N-1}|x(n)|^2$
We call $|c_k|^2$ the power density spectrum of the signal.

### Fourier transform of discrete time aperiodic signals

This part is left out here, since we will assume any digitally sampled signals to be periodic when handling them in digital signal processing. This is possible because one period of a periodic signal is enough in order to calculate the spectral content of the signal.


