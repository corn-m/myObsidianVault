# Performance Evaluation / Quality Metrics

So far, I have found the following publications regarding this topic:

- Wolfgang Freude - *Quality metrics for optical signals: Eye diagram, Q-factor, OSNR, EVM and BER*
- Fan Zhang - *Experimental Comparison of Different BER Estimation Methods for Coherent Optical QPSK Transmission Systems*

#### Q factor

#### Symbol Error Rate (SER)

The number of symbol decision errors. Can be obtained via error counting

See [Bit Error Rate / Symbol Error Rate](Bit%20Error%20Rate%20_%20Symbol%20Error%20Rate.md).

#### Bit Error Rate (BER)

The number of bit decision errors. Can be obtained via error counting. For high SNR, there is a direct correlation to the SER, given that a Gray Code is used. 

See [Bit Error Rate / Symbol Error Rate](Bit%20Error%20Rate%20_%20Symbol%20Error%20Rate.md).

#### Error Vector Magnitude (EVM)

The EVM calculates the average distance between sent and received constellation points. The value is normalized by the power of the constellation.

![Image.png](Assets/Performance%20Evaluation%20_%20Quality%20Metrics.assets/Image.png)

Here, $r_k$ are the received points in the complex plane.



#### Collection of metrics used in literature

From *Ling Liu - Intrachannel Nonlinearity Compensation by Inverse Volterra Series Transfer Function* (2012):

![Image.png](Assets/Performance%20Evaluation%20_%20Quality%20Metrics.assets/Image.png)
