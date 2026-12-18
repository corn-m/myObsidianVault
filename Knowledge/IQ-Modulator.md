# IQ-Modulator

#### Sources

- Shiva Kumar - Fiber optic communications: fundamentals and applications

#### Description

An IQ modulator is a device that is used to modulate an electric signal corresponding to a complex modulation onto an optical carrier. It is made up out of two [Mach-Zehnder modulator](Mach-Zehnder%20modulator.md)s.

![image.png](Assets/IQ-Modulator.assets/image.png)

From Kumar. Figure 4.55 shows the same concept for 16-QAM generation.

The signal in the Q-arm gets a $\pi/2$ phase shift from the [3-dB Coupler](3-dB%20Coupler.md), so the phase shifter rotates it back to have the same phase as the signal in the I-arm.

#### Passband

In the passband, the signal coming out of the IQ-modulator is written as

$s(t) = m_I(t) \cos \bigl( 2\pi f_c t \bigr) + m_Q(t) \sin \bigl( 2\pi f_c t \bigr)$


