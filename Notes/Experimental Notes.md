# Experimental Notes





+ ### Deming's DWDM Chip

    Source: Deming Kong et al. - *Intra-Datacenter Interconnects With a Serialized Silicon Optical Frequency Comb Modulator*, JLT 09/2020

    

    In the paper, 4 of the 20 available rings are being used for DWDM transmission. The operating **wavelengths span from 1550.91 to 1552.83 nm** in a **80 GHz spacing**. The **PAM-4** signals are generated using a **65 GSa/s AWG**. Each channel has an electrical amplifier and a bias tee. The **peak-to-peak voltage  is 5 volts** and the voltage is always positive. The device has **19 dB insertion loss**. The output is amplified by an EDFA to **13 dBm**.
At the receiver, the ROP is varied using a VOA. Detection is done with a **70 GHz photodiode**. A digital storage **oscilloscope with 160 GSa/s** and an **analog bandwidth of 63 GHz** records the electrical signal.

+ ### Ognjen's Gradient-Free AE paper

    *A simultaneous optimization approach for AE without channel knowledge using simultaneous perturbation stochastic approximation (**SPSA**) [20] for gradient estimation was demonstrated in [19]. However, it was shown that the variance of the gradient estimation increases with the number of parameters [18]. As a consequence, SPSA struggles to train AEs with a large number of parameters, e.g. a large constellation size if targeting constellation shaping.*





### ToDo Wednesday

- Talk to Pierre/Deming to get answers to my questions
- Research examples of RL being used in similar cases.
- Book hotel, train tickets to Kiel
- Order this PCIe card in order to do faster iterations

### RL learning procedure

1. Toy example: PAM-4 symbols, channel scales by real constant $k$, add noise
2. Toy example: PAM-4 symbols, channel scales by complex number $a \cdot e^{jb}$
3. Toy example: PAM symbols, channel is FIR with few taps at 1sps, find equalizer coefficients

### Which RL approach to choose?

- Actor-critic sounds good but without knowing why
- Continuous action and state-space
- DDPG has been used in other RL-in-communications papers (see below)
- MPO, although I do not know what it is

### What is the goal here?

1. Find optimal pulse shapes for MRM transmission setups, which also work in the real world
2. Also take into account the bias and peak-to-peak voltage, constellation points, the resonance/laser wavelength and the 1sps FFE weights
3. Track the optimum parameter set over time, while it moves
Due to temperature e.g.

### Optimizable parameters

- Transmitter constellation points
- Transmitter FIR coefficients
- Peak-to-peak and bias voltage of the MRM driver
- Heater current of the ring → resonance location
- Receiver FIR coefficients
- Receiver FFE coefficients

### Possible feedback signals

- Bit error rate: could potentially be available in the real world
- Compare TX symbols with RX symbols: available in the lab, not in the real world
    - Would allow for automatic differentiation of the RX-DSP

### What do I have to find out?

- How long does it take to set up a new set of FIR weights? (both TX and RX)
- Can I tune the laser frequency or alternatively the resonance of the ring?
    - As far as I remember, there are both an electro absorption as well as a thermal modulator on each ring???
- How long are the bit sequences used for BER calculation?
Can BER be calculated continuously?
- Is there a timing recovery already built in?

### Thoughts

- What quality metrics can I use to calculate a reward?
I guess the only thing I have is BER
+ Distributed agents

    In a real system, the transmitter and receiver cannot communicate with each other. They both might have access to performance metrics such as SNR or BER. There is some research and there are some algorithms for Centralized Training with Decentralized Execution (CTDE), like QMAX or COMA.

    QMAX: [https://jmlr.org/papers/volume21/20-081/20-081.pdf](https://jmlr.org/papers/volume21/20-081/20-081.pdf) and [https://www.youtube.com/watch?v=1dZoKceXOy4](https://www.youtube.com/watch?v=1dZoKceXOy4)

    Other potentially interesting publications:

[Cooperative Multi-Agent Reinforcement-Learning-Based Distributed Dynamic Spectrum Access in Cognitive Radio Networks](https://ieeexplore.ieee.org/document/9759480)
[Applications of Multi-Agent Reinforcement Learning in Future Internet: A Comprehensive Survey](https://ieeexplore.ieee.org/document/9738819)
[Cooperative Multi-Agent Reinforcement-Learning-Based Distributed Dynamic Spectrum Access in Cognitive Radio Networks](https://ieeexplore.ieee.org/document/9759480)
[Multi-Agent Reinforcement Learning-Based Distributed Channel Access for Next Generation Wireless Networks](https://ieeexplore.ieee.org/document/9681886)
[Multi-agent Reinforcement Learning for Dynamic Resource Management...](https://arxiv.org/abs/2205.05036)
    - c
    - 





### References

- [1] Y. Xu - *Automatic Optimization of Volterra Equalizer With Deep Reinforcement Learning for Intensity-Modulated Direct-Detection Optical Communications*, JLT 2022
    - Is referenced in [2], they use the same reward
- [2] W. Zhou - *Frequency-Domain Complex-Valued NN Equalizer Based on Deep Reinforcement Learning for Photonics-Assisted W-Band 16QAM-DMT Signals System Over 50 m*
    - Here, the use RL to optimize the structure of their NN-based equalizers (i.e. RL based pruning)
    - They have some reward metric that is based on the BER (section III. C)
    - The RL technique is deep deterministic policy gradient (DDPG)
- [3] X. Yu - *Photonic-Assisted Adaptive Multipath Self-Interference Cancellation Using Deep Reinforcement Learning*
        - They also use DDPG, and they explain the difference between online and target network
        - They control the attenuation of three VOAs and the delay of three variable optical delay lines
        - They claim that their actor is able to track gradual changes of the channel


