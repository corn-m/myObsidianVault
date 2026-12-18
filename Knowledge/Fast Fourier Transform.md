# Fast Fourier Transform

See also [Fourier Transform](Fourier%20Transform.md) and [Discrete Fourier Transform](Discrete%20Fourier%20Transform.md).

The **fast Fourier transform (FFT)** is a computationally efficient way of calculating the [Discrete Fourier Transform](Discrete%20Fourier%20Transform.md) (DFT).



The discretized spectrum $Y$ has the same number $N$ of sampling points as the sampled signal $y$. The spectrum describes the signal in the frequency range $[-f_S/2, f_S/2]$ where $f_S$ is the sampling frequency.

The frequency step between two samples of the FFT is $\Delta f = f_S/N = 1/T_0$ where $T_0$ is the length of the signal.
