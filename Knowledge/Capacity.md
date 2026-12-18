# Capacity

The **Shannon capacity** of a channel defines the maximum data rate at which digital information can be transmitted with almost no error.

For a noisy channel with capacity $C$, there exist codes that allow for a transmission with error probability $<\varepsilon$ if the data rate $R$ satisfies $R<C$.

In the case of a bandlimited AWGN channel of bandwidth $B$, which can be described as

$y(t) = x(t) + n(t)$
with $n(t)$ being a sample function of a gaussian noise process zero mean, the capacity can be calculated via

$C = B \log_2(1+\frac{S}{N}) \qquad \text{[bit/s]}$
where $S$ denotes the signal power and $N$ denotes the received noise power.

### Channel Capacity and Code Rate

The channel capacity describes how we can transmit error free up to a certain bit rate.

### Lower Limit

When observing the limit of the data rate approaching $0$, we find a lower limit of the SNR for which transmission is possible.
We therefore consider the capacity per bandwidth C/B and express the signal and noise powers by the capacity times energy per bit and by noise power spectral density (PSD) times bandwidth: 

$\qquad \frac{C}{B} = \log_2 \biggl( 1 + \frac{E_bC}{N_0B} \biggr)
\qquad \qquad \qquad \qquad \text{with} \qquad x = \frac{E_bC}{N_0B}
\\ \, \\
\, \, \lim_{x \to 0} \frac{C}{B} = x \log_2 \biggl( (1 + x)^{1/x} \biggr) = x \log_2(\operatorname{e})
\qquad \text{since} \qquad \lim_{x \to 0} (1 + x)^{1/x} = \operatorname{e}$
So, if the data rate (per Hertz of bandwidth) approaches 0, we can write

$\qquad
\frac{C}{N_0} = \frac{E_bC}{N_0B} \log_2(\operatorname{e})
\\ \, \\ \, \, \, \Leftrightarrow
\frac{E_0}{N_0} = \frac{1}{\log_2(\operatorname{e})} = 0.6931 = - 1,59 \text{dB}$
This means that for a ratio of bit energy per noise PSD below -1.59 dB, no communication even at arbitrarily low data rates is possible.

### Spectral Efficiency

The spectral efficiency of a channel is defined as

$\eta = C/B = \log_2(1 + \frac{S}{N})$
and is usually given in the unit of $\text{bit}/\text{s}/\text{Hz}$. It depends only on the SNR of the signal.









Metodi





![image.png](Assets/Capacity.assets/image.png)
