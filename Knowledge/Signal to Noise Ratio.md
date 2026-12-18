# Signal to Noise Ratio

### Terms

Mean received signal power $S \,\, [\text{W}]$

Mean received energy per bit $E_b \,\, [\text{W} \cdot \text{s}]$

Noise power spectral density (PSD) $N_0 \,\, [\text{W}/\text{Hz}]$

Bandwidth of interest $B \,\, [\text{Hz}]$

When assuming a bitrate of 1 $\text{bit}/\text{s}$ and a bandwidth of 1 $\text{Hz}$, the SNR can be written as

$\frac{S}{N} = \frac{E_b R}{N_0 B} = \frac{E_b}{N_0}$
### Noise

Noise can be described by it's power spectral density $N(f)$. The total amount of noise in a band of interest spanning from $f_1$ to $f_2$ is calculated as

$\sigma_n^2 = \int_{f_1}^{f_2} |N(f)|^2 \mathrm{d}f$
In the case of white noise, the PSD is constant and has the value $N_0/2$ for all frequencies. The noise variance $\sigma_n^2 = N_0/2$ denotes the noise power and is the square of the standard deviation $\sigma_n$. 

### SNR per bit

When comparing different symbol-constellations, like N-QAM, we can take into account the number of bits this constellation can carry by using the **SNR per bit**.

$\text{SNR}_b = \frac{\text{SNR}}{\log_2(M)}$
Here, $M$ denotes the number of symbols in the alphabet (M=16 for 16-QAM).



### Bit Error Rate, SNR for the AWGN case (27.08.2024)

The jupyter notebook `theory/noise_and_BER` simulates a communication system with a AWGN channel and compares empirically and theoretically calculated SER vs. SNR curves.

The SNR is calculated as $\text{SNR}_\text{bit} = \frac{E_\text{bit}}{N_0}$. The location in the block diagramm of the communication system, where this SNR is calculated, is **before** the RX filter.

The average energy per bit $E_\text{bit}$ is determined by calculating the energy of the received signal and then dividing by the number of symbols times the number of bits per symbol.

The noise power spectral density $N_0$ is determined by calculating the noise's power spectral density, then calculating the mean of the PSD over all frequencies and assuming that this mean is equal to $N_0/2$.

The theoretical value for the SER is calculated following the derivation in *Proakis - Communication Systems Engineering* section 7.6.2 equation (7.6.34).

When generating noise, the noise variance $\sigma^2$ depends on the sampling frequency and of course noise power spectral density. In the case of the real valued AWGN channel, the relation is:

$\sigma^2 dt = \frac{N_0}{2}$

where $dt=1/F_S$ is the simulation timestep.







$P_b = Q \Biggl( \sqrt{ \frac{d_{12}^2}{2N_0} } \Biggr)$

$Q(z) = 1/2 * \text{erfc} \Biggl( \frac{1}{\sqrt{2}} \cdot z \Biggr)$
