# Sergios works

[1] *Joint Transmitter-Receiver Optimization for Optical Communication over Nonlinear Channels*, ICMLCN 2025

- Here he compares A. (numerical) gradient based optimization to B. optimization based on a learned surrogate model of the system to C. some reinforcement learning type thing
- The surrogate model for B. is trained using experimental data.

[2] *Experimental Demonstration of End-to-End Optimization for Directly Modulated Laser-based IM/DD Systems*, OFC 2025

- He compares the autoencoder setup with linear RX sided equalization and nonliner RX-EQ.
- The surrogate model is obtained from experimental darta.

[3] *End-to-end optimization of optical communication systems based on directly modulated lasers*, JOCN 2024

- This paper has a lot of detailed explanations (although many of them relate to things that are *not* part of this study)
- The surrogate model is trained from rate equations data.

[4] *Differentiable Machine Learning-Based Modeling for Directly-Modulated Lasers*, IEEE Photonics Technology Letters 2024

- Has a reference to a paper on CATs (convolutional attention transformers, [11])

#### Data aquisition

In [1], "*every generated input sequence is captured 25 times on the DSO side to perform averaging, generating a single denoised sequence from 25 noisy ones*". "*To ensure the generalization capabilities of the surrogate, the input 4-pulse amplitude modulation (4PAM) sequences are generated with randomized 2-sample-per-symbol (SpS) pulse shapes. The 4PAM symbols, the bias current to the laser Ibias ∈ [50, 100] mA and the electrical input radiofrequency (RF) power PRF ∈ [−4, 2] are also randomized on a per-sequence basis*".

From [3]: *The generalizability in terms of waveform shaping is addressed by using two different types of pulses: square and stochastic pulses. The steep slope of the square-pulse-shaped symbols allows the transient dynamics of the DML response to be captured, while the stochastic pulses are used to prevent overfitting. The stochastic pulses are implemented through a two-tap FIR filter, where the filter coefficients are drawn from a uniform distribution in the interval [−0.5, 0.5]. The pulses are normalized in amplitude to avoid distorting the 4PAM symbols. In order to maintain a high modeling accuracy regardless of the combination of Ibias and Ipp utilized, both quantities are randomized for the generation of the input waveform dataset. This is achieved by randomizing Ibias, drawing it from a uniform distribution in the interval Ibias = [50,100] mA. Ipp is randomized in a similar fashion but constrained to the range Ipp = [0, 80] mA, in order to maintain a driving current significantly higher than the threshold current Ith = 4.06 mA for all Ibias and Ipp combinations. This will allow the optimization of the E2E learning approaches in a wide variety of different input currents, allowing the use of Ibias and Ipp as trainable parameters.*


