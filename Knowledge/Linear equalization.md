# Linear equalization

From Proakis - Communication Systems Engineering (Chapter 8.6)

![image.png](Assets/Linear%20equalization.assets/image.png)

![image.png](Assets/Linear%20equalization.assets/image%20(2).png)

In the above system, the RX filter is matched to the TX filter, so that their concatenation results in a raised cosine pulse shape. The equalizer transfer function then aims to compensate the distortion introduced by the channel.

$G_E(f) = \frac{1}{C(f)}$   G_E(f) = \frac{1}{C(f)}

We call this the inverse channel filter or also the zero-forcing-equalizer, since it *completely eliminates the the ISI caused by the channel*. This equalizer generally increases the noise variance! In the time domain, the coefficients can be determined using a set of linear equations, see from page 542.

The zero forcing equalizer solely focusses on the cancellation of ISI. It can therefore lead to strong noise enhancement, since $G_E(f)$ will be very large in the frequency range in which $C(f)$ is tiny.

To avoid this, the goal of designing the equalizer should be to minimize the combined power of noise and ISI. This is accomplished by an *equalizer that is optimized in the minimum mean-square-error (MMSE) criterion*.
