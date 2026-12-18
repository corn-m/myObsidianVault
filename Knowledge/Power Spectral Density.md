# Power Spectral Density

The **power spectral density (PSD)** of a power type signal (see [Energy and Power of a Signal](Energy%20and%20Power%20of%20a%20Signal.md)) describes how the power is distributed in the spectral domain. It is measured in $\text{W}/\text{Hz}$.

The PSD $S_x(f)$ of a signal $x(t)$ is defined as the Fourier transform of the signal's time-average [Autocorrelation](Autocorrelation.md) function $R_x(\tau)$.

$R_x(\tau) = \lim_{T \to \infty} \frac{1}{T} \int_{-T/2}^{T/2} x(t)x^*(t-\tau) dt$
$S_x(f) = \mathcal{F} \bigl\{ R_x(\tau) \bigr\}$
### Total signal power

To calculate the total power of a signal, we can simply integrate the PSD over all frequencies:

$P_x = \int_{-\infty}^{\infty} S_x(f) df$
### Noise power spectral density

The PSD of white noise is easy to find. Since a white noise process $n(t)$ is uncorrelated, it's autocorrelation function is a Dirac impulse: $R_n(\tau) = \sigma_n^2 \delta(\tau)$. The PSD, being the Fourier transform of this impulse, is therefore constant over all frequencies, taking the value $\sigma^2$ (hence the term *white*).

A real AWGN process, when sampled digitally, has a mean PSD of $N_0/2$. In the case of complex AWGN, this becomes $N_0$.



See also **[Parseval's theorem](Energy%20and%20Power%20of%20a%20Signal.md#parsevals-theorem-)** on the relation of frequency domain and time domain signal energy.
