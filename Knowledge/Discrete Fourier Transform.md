# Discrete Fourier Transform

See also [Fourier Transform](Fourier%20Transform.md) and [Fast Fourier Transform](Fast%20Fourier%20Transform.md).

The **discrete Fourier transform (DFT)** is used to obtain a discrete frequency domain representation from a sampled signal. We use the DFT for example after recording a physical signal, which implies it is available as a discrete time, finite duration (→ aperiodic) signal.

To calculate the DFT, we **assume that** **the** discrete time, aperiodic **signal** $x(n)$ **is repeated periodically.** Then, we can obtain the coefficients of the Fourier series of the signal $x_p(n)$. This is a discrete spectrum with the fundamental frequency being $1/N$. This spectrum is also periodic, but we define the DFT only for the single period $k = 0$ to $k=N-1$.

Similarly, synthesizing a discrete time signal from these coefficients yields a periodic signal. However, we define the DFT so that only a single period is put out.





From *Digital Signal Processing - Proakis*, equations (7.1.20) and (7.1.21):

$X(k) = \sum_{n=0}^{N-1} x(n) \operatorname{e}^{-j2\pi kn/N}, \quad k=0, 1, 2, \dots , N-1
\\
x(n) = \frac{1}{N} \sum_{k=0}^{N-1} X(k) \operatorname{e}^{j2\pi kn/N}, \quad n=0, 1, 2, \dots , N-1$


**Parseval's theorem for the DFT** reads as follows:

$\sum_{n=0}^{N-1} |x(n)|^2 = \frac{1}{N} \sum_{k=0}^{N-1} |X(k)|^2$
This expression relates the **energy** in the time domain representation to the energy in the frequency domain representation.
