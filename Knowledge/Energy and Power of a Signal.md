# Energy and Power of a Signal

There are two types of signals we consider. Energy type signals are signals that have limited energy, i.e. $E_x<\infty$. We call signals that posses finite power $0 < P_x < \infty$ power type signals.

A signal cannot be both at the same time, since for energy signals $P_x=0$ and for power signals $E_x = \infty$.

The jupyter notebook `signal_energy_and_power` demonstrates the calculation of signal energy and power both in the time and the frequency domain using the FFT.

## In continuous time

### Energy of a signal

The energy content of a signal $x(t)$ is defined as

$E_x = \int_{-\infty}^{\infty} | x(t) |^2 dt$
### Power of a signal

The power content of a signal $x(t)$ is defined as

$  P_x = \lim_{T \to \infty} \frac{1}{T} \int_{0}^{T} |x(t)|^2 dt$
## **Parseval's theorem** 

describes how the energy of a signal in the time and frequency domain are related (and equal):

$\int_{-\infty}^{\infty} |x(t)|^2dt = \int_{-\infty}^{\infty} |X(f)|^2 df$
Parseval's theorem must be applied with caution. Depending on whether the signal is considered to be periodic or aperiodic, and whether it is considered time-continuous or time-discrete, the theorem is formulated differently. See the note [Fourier Transform](Fourier%20Transform.md) for each of the cases.

## Power of sinusoidal signals

The power of a pure sinusoidal signal with amplitude $A$ is considered to be $A^2/2$.

$x(t) = A \sin(2\pi ft)
\\ 1/T \int_0^T |A \sin(2\pi ft)|^2 dt = 1/T\int_0^T A^2 \cdot \sin^2(2\pi ft)dt = A^2/T \int_0^T 1/2 -1/2\cdot \cos(4\pi ft) dt
\\ \, \\ = A^2/2 + 1/2T \cdot \sin(4\pi ft)
\\ \, \\ P_x = \lim_{T \to \infty} \frac{1}{T} \sim = A^2/2$
The power of a sum of pure sinusoidal signals is equal to the sum of the individual signals.

## In discrete time

From *Digital Signal Processing - Proakis*, equation (2.1.15)

### Energy of a signal

$E_x = \sum_{n=-\infty}^{\infty} |x(n)|^2$
### Power of a signal

The average power of a discrete-time signal is defined as

$P_x = \lim_{N\to \infty} \frac{1}{2N+1} \sum_{n=-N}{N} |x(n)|^2$
If the **signal** $x(n)$ **is periodic with period** $N$**,** the average power of the signal is equal to the average power over one period and we can write

$P_x = \frac{1}{N} \sum_{n=0}^{N-1} |x(n)|^2$
## Relations between time- and frequency domain when using the discrete Fourier transform (DFT) and the power spectral density (PSD)

The below aims to summarize the relation between a signal's power and energy and to show how to calculate each both in the time- and in the frequency domain. [This YouTube video](https://www.youtube.com/watch?v=D67ZgH8FEAI) describes the scaling that is going on in FFT calculation.

We consider here the case that the DFT is calculated via the [Fast Fourier Transform](Fast%20Fourier%20Transform.md) (FFT), and that the resulting spectrum is normalized with $1/N$ (as this is the case when using `torch.fft.fft(norm='forward')`). In the following, we assume $\text{FFT}(x) = \frac{1}{N} X(k)$ where $X(k)$ is the DFT of $x(n)$.

|                      | **Time domain**                         | **Frequency domain**                       | **Using the FFT**                         |
| -------------------- | --------------------------------------- | ------------------------------------------ | ----------------------------------------- |
| **Power** **$P_x$**  | $\frac{1}{N} \sum_{n=0}^{N-1} \|x(n)\|^2$ | $\frac{1}{N^2} \sum_{k=0}^{N-1} \|X(k)\|^2$  | $\sum_{k=0}^{N-1} \|\text{FFT}(x)\|^2$      |
| **Energy** **$E_x$** | $\sum_{n=0}^{N-1} \|x(n)\|^2 dt$          | $\frac{1}{N} dt \sum_{k=0}^{N-1} \|X(k)\|^2$ | $N dt \sum_{k=0}^{N-1} \|\text{FFT}(x)\|^2$ |

The FFT of a signal calculates the DFT-spectrum over the frequency range from $-f_S/2$ to $f_S/2$ where $f_S$ is the sampling frequency. It is divided into $N_\text{FFT}$ discrete samples, where $N_\text{FFT}$ is the number of samples both of the time domain signal as well as of the DFT spectrum. This implies that the frequency step in the DFT spectrum is $\Delta f = f_S/N_\text{FFT}$, and that the unit of $|\text{FFT}|^2$ is $\frac{\text{W}}{\Delta f \text{Hz}}$.

To obtain the signal's **power spectral density (PSD)**, we should normalize the FFT so that the unit becomes $\frac{\text{W}}{\text{Hz}}$. The PSD is therefore calculated as $\text{PSD}_x = |\text{FFT}(x)|^2/\Delta f$.
