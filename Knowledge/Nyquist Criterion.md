# Nyquist Criterion

As described in *Communication Systems Engineering - Proakis* 2nd edition section 8.3.1.

Where was this formulated for the first time?

### Intro

The **Nyquist criterion** describes a condition that must be satisfied, so that transmission without inter symbol interference (ISI) is possible over a bandlimited, linear (?) channel.

We assume that the transmission system's frequency response is $H(f)=G_T(f)C(f)G_R(f)$, where $G_T(f)$ and $G_R(f)$ denote the frequency responses of the transmission and receiver filters, respectively, and $C(f)$ is the channel's frequency response.

The Nyquist criterion then describes a condition which $H(f)$, namely the frequency response of the joint transmitter, channel and receiver, has to meet for ISI free transmission.

### Criterion

> If $h(t)$ denotes the impulse response corresponding to $H(f)$, it is clear that the following condition has to be met, so that at the sampling instances $t=nT$ there is no contribution of unwanted symbols (=ISI freeness)

$h(nT) = \begin{cases}
1, & n = 0 \\
0, & n \ne 0
\end{cases}$
> This means that the impulse response is zero at every integer multiple of $T$ except for $t=0$.
>
> A necessary and sufficient condition for the above statement to hold, is that the frequency response $H(f)$ has to fulfill

$\sum_{m=-\infty}^{\infty} H \biggl( f + \frac{m}{T} \biggr) = T$
The above statement can be understood as follows:
When considering a spectrum that consists of copies of $H(f)$ at positive ad negative integer multiples of the symbol rate $1/T$, this sum has to be equal to $T$ at every point $f$ on the frequency axis.

### Interpretation

Since we assume a bandlimited channel $C(f)$, we also know that $H(f)$ is bandlimited. $H(f) =0 \text{ for } |f|>W$. The two sided bandwidth of $H(f)$ is $2W$. We write $Z(f) = \sum_{m=-\infty}^{\infty} H ( f + \frac{m}{T} )$ which is the sum from the Nyquist criterion. Let us look at three cases

1. $1/T > 2W$ i.e. the symbol rate is greater than the bandwidth. If we plot $Z(f)$, we see gaps in between copies of H(f). In these gaps, Z(f) = T cannot be fulfilled and hence the Nyquist criterion cannot either. Transmission without ISI is not possible. 

![image.png](Assets/Nyquist%20Criterion.assets/image.png)

2. $1/T = 2W$ i.e. the symbol rate is equal to the bandwidth. In this edge case, the copies of $H(f)$ are adjacent to each other. The Nyquist criterion can only be fulfilled if $H(f)$ is a rectangular function with height $T$. The inverse Fourier transform of $H(f) = T \cdot \text{rect}(f/2W)$ is $h(t) = \text{sinc}(t/T)$.
So, in order to transmit at the maximum possible symbol rate for a given bandwidth, we have to make sure that the joint impulse response of the filters and the channel is a sinc pulse.

![image.png](Assets/Nyquist%20Criterion.assets/image%20(2).png)

3. $1/T < 2W$ i.e. the symbol rate is smaller than the bandwidth. The copies of $H(f)$ overlap. The Nyquist criterion can be fulfilled by frequency responses H(f) other than the rectangular function, if the sum of two adjacent copies is $T$ in the overlapping region. Multiple candidates exist that can comply with this condition.

![image.png](Assets/Nyquist%20Criterion.assets/image%20(3).png)
