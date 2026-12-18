# Papers

### Searches for IEEEXplore

- **Microring modulator**
( "All Metadata":"microring modulator" OR "All Metadata":"MRM" OR "All Metadata":"ring resonator modulator" OR "All Metadata":"RRM" OR "All Metadata":"ring modulator" )
- **Optical fiber communcation**
(( "All Metadata":"fiber" OR "All Metadata":"optical" ) AND ( "All Metadata":"transmission" OR "All Metadata":"transmitter" OR "All Metadata":"detection" OR "All Metadata":"detector" OR "All Metadata":"pulse amplitude modulation" OR "All Metadata":"interconnect" OR "All Metadata":"interconnects" OR "All Metadata":"OOK" OR "All Metadata":"NRZ" OR "All Metadata":"communication" OR "All Metadata":"communications" ))
- **Equalization**
("All Metadata":"equalizer" OR "All Metadata":"equalization")
- **Silicon optical amplifier**
((  "All Metadata":"SOA" OR "All Metadata":"semiconductor optical amplifiers" OR "All Metadata":"SOAs" ))



### Introduction / motivation

[LinkedIn Login, Sign in | LinkedIn](https://www.linkedin.com/company/cignal-ai/posts/?feedView=all)
- 







# Cartledge and Guiomar 2017 - Digital Signal Processing for Fiber Nonlinearities (Review)

This **review paper** from **Feb. 2017** looks at **techniques for reducing the impact of fiber nonlinearities on transmission system performance**.



Content

1. Introduction
2. Perturbation based pre-compensation

*The perturbation-based pre-compensation technique is based on **approximate time-domain solutions to the CNLSE that express the impact of fiber nonlinearities on a propagating signal as a first-order perturbation term** [1, 2].*

*This approach has been shown to be effective for both pre-compensation [3, 4] and post-compensation of **intra channel nonlinearities**.*

1. Wideband digital backpropagation performance

*Digital backpropagation (DBP) is arguably the most popular digital signal processing (DSP) technique to compensate for nonlinear optical fiber transmission impairments [19–21]. The effectiveness of the algorithm lies in its ability to fully undo deterministic signal-signal nonlinear interference (NLI) effects.*

Here, the GN model is compared with the SSFM method.

1. Volterra based nonlinear compensation
2. Advanced modulation for nonlinear transmission
3. Encoding in the nonlinear Fourier Spectrum
4. Summary

# Castro, Nelson 2025 - Learned Volterra models for nonlinearity equalization in wavelength-division multiplexed systems

#### Abstract

- The introduce 3 multi-input-multi-output learned equalization architectures
(Based on Inverse Volterra Series Transfer Functions)
- I think they use multiple WDM channels in these models
- They compare their results to the chromatic dispersion compensation case and quantize the improvement in dB (in whatever metric?)





*The primary difference from the SSFM is that VS models separate the impact of fiber nonlinearity and treats it in an additive manner.*



Reminds me a lot of this paper by a Chinese researcher, which I used to implement the Volterra EQ in a parallel fashion, like one branch for every span.

Ling Liu - Intrachannel Nonlinearity Compensation by Inverse Volterra Series Transfer Function

# Essiambre and Kramer - Capacity Limits of Optical Fiber Networks

A paper that was strongly recommended by Darko: “It is a very good reference paper on fiber-optic communication and problems associated with nonlinearities.”

- Part 1 reviews fundamental concepts of optical communications like constellation shaping, pulse shaping, modulation, information theory
- Part 2 concerns itself with the specifics of the optical fiber communication channel, among others also with the Kerr nonlinearity
- Describes a detailed model of a fiber optic channel, including both linear and nonlinear impairments

# He, Xingchen - Fourier Neural Operator for Accurate Optical Fiber  Modeling With Low Complexity

JLT 2023, DOI:10.1109/JLT.2022.3229015



The goal is to use one FNO model to simulate the entire long-haul fiber link
→ 15 spans of 80km SSMF, EDFA amplification, 1550nm, 28GBaud 4-16-64 QAM

![Image.png](Assets/Papers.assets/Image.png)

During training, only a 16-QAM signal with launch powers in {-3, 0, 3} dBm is simulated using the SSFM. Gaussian noise is added to the training data for 'data enhancement' (see III A.). The signals are being normalized to train the FNO.

Testing is done with 4-16-4 QAM and powers in [-5, +5] dBm.

The optimum number of Fourier layers L is varied in {2, 4, 6, 8}.

For evaluating the generalization capabilities, they compare four different training datasets which contain different amounts of variation. The result of this is that adding multiple modulation formats to the training data has no impact on performance. More (higher) different launch power values however increase the accuracy in the highly nonlinear region (see III C.).

**Up until section III D., no ASE noise is considered!**

The way they include ASE in the FNO is not yet clear to me, the refer to a reference that *employs a generative adversarial network structure to model the signal accompanying ASE noise*. 

Since MSE is not suitable when ASE is included, they use the symbols after decision as a new evaluation metric. Therefore the implements SSFM based DBP and calculate what they call *effective SNR*. I feel that the explanation of how they calculate that is not justified, as it is not explained at all and does not cite any reference.

So when they try to evaluate the modeling performance of the FNO, they use DBP to estimate the symbols in the receiver and calculate the "effective SNR" (see above). As a benchmark, the compare the ESNR of modeling the channel using the FNO with the results of modelling the channel using the SSFM.

They calculate that using the FNO model reduces (in their case) the number of real valued multiplications by a factor of 4. 

They conclude that using the FNO model is accurate enough for use in end-to-end optimization and for the design of compensation tools.

My criticism:

Comparing the FNO to a FCN seems pretty random and unreasonable to me. The comparison metric MSE only makes sense when there is no ASE. The comparison metric effective SNR is not explained sufficiently in the paper. The way that ASE is included into the system is not explained properly. There is no mention of multiple WDM channels.







# He, Xingchen - Low-Complexity Fiber Nonlinearity Compensation Based on Operator Learning Over 12 075 km Single Model Fiber

JLT 2024, DOI:10.1109/JLT.2024.3432112



Their FNO takes 3 inputs: the received signal, the distance $z$ and the dispersion coefficient $\beta_2$.

Their target is the output of 5-steps-per-span DBP (?????)
→ why not directly use the transmitted signal of the COI?

Polarization division multiplexed, 32 GBaud, probabilistically shaped 16 QAM with 257 optical channels. The link consists of 160 spans of 75.36 km (= 12057 km).

The number of Fourier layers the found optimal is 2.

I don't understand from the paper whether the training is done with experimental data only or with simulated data.

They did however test the system in experiment.

The result is that the MiKNO (Multi-input Koopman Neural Operator) performs only slightly worse than the 5StpSp DBP and the learned DBP (LDBP).

![image.png](Assets/Papers.assets/Image%20(2).png)









- *In recent years, there has been an increasing amount of research on the application of machine learning (ML) techniques for NLC [9], [10], [11], [12], [13].*
- *Häger et al. proposed learned DBP (LDBP). Through global optimization of the tap weights and truncation of the FIR filters, LDBP has been experimentally demonstrated to achieve higher performance than the standard DBP in wavelength division multiplexing (WDM) systems over transmission links spanning thousands of kilometers [16], while maintaining a lower computational complexity, thereby elevating NLC to a new level.*
- The Koopman operator is a mathematical tool developed in physics and nonlinear sciences. It deals with the time evolution of observables (measurable quantities) in a system rather than the system states themselves. (from perplexity)
- By approximating the Koopman operator, the KNO can transform the nonlinear PDE into a series of linear prediction problems in the observable space. This is the key innovation that allows the KNO to learn solutions to nonlinear PDEs through linear methods. (from perplexity)
- Section II. B: $a_t$ is the initial condition of the PDE, or the system state. $g(a_t)$ is the observation function. The Koopman theory states, that the advance of time can be modelled by the infinite dimensional Koopman operator $\mathcal{K}$, via $\mathcal{K}g(a_t) = g(a_{t+\varepsilon})$ where $\varepsilon$ is the time step.
- *Further study required to understand the full system*
- What is cool about this paper, is that the not only use the received signal as input to their model, but also the parameters $z$ and $\beta_2$. This means that after training, the model is able to generalize to other lenghts and parameters $D$.
What I think is weird about their approach, is that the train with the received signal as input and with the output of a DBP as target??? I think they mention that that helps the model generalize to other $\beta_2$ and $z$. 
- The use a GELU activation function ([Gaussian Error Linear Units](https://paperswithcode.com/method/gelu)) for training.

# Ip and Kahn - Compensation of Dispersion and Nonlinear Impairments Using Digital Backpropagation

Paper that Darko finds very important.

Before I can understand it further, I should read the Essiambre paper and make a list of all impairments that the optical channel could have.





### Structure

**Section I**: Introduction
**Section II**: Receiver-based electronic phase rotation (to reduce NL phase noise)
**Section III**: Digital BP, solving the NLSE via asymmetric SSFM

### Section III: Backpropagation

**A.** **[Split Step Fourier Method](../Knowledge/Split%20Step%20Fourier%20Method.md)** **(SSFM)**

The signal propagation in a fiber is described by the nonlinear Schrödinger equation (NLSE) which takes into account attenuation, dispersion and nonlinearity.
The NLSE can be solved numerically by using the iterative symmetric SSFM. Here, the nonlinear effect is applied in the time domain and dispersion + attenuation are applied in the frequency domain. The size of the step along the fiber $dz$ determines the accuracy of the method.

In this paper, a computationally less expensive method is used: the noniterative asymmetric SSFM.



Reference [22] studies the step size requirements of the SSFM for communication systems.



**B. Backpropagation With Span-Length Step Size (BP-1S)**

Here, the step size dz is the same as the length of one fiber span. One span consists of single mode fiber as well as dispersion compensating fiber.

When not compensating for the dispersion by 100%, the overall system performance is improved, since the noise walks of due to dispersion and because DCF introduces loss and nonlinearity.



What do they actually mean by BP? How does knowledge of the inverse transfer function of the fiber make compensation of the effects possible?

# Irukulapati - Stochastic Digital Backpropagation

In this 2014 paper, published in the IEEE transactions on communications, the authors propose something called **Stochastic Digital Backpropagation**. It is a variant of digital backpropagation that tries to take into account not only the deterministic but also the noise from the optical amplifiers.

This approach can be used to improve transmission quality in single channel long haul fiber links impaired by dispersion, nonlinearity and ASE noise from EDFAs.

**System Modell**
Dual polarization is considered. The modulation format for each polarization is 16 QAM. Aggregated baud rates are 14 and 28 GBd. At the receiver, the reconstruction of the amplitude and phase of the baseband signal is assumed to be perfect. EDFA noise figure is 5 dB. Root raised cosine pulse shapers with 0.25 roll off factor are used at TX and RX. The fiber has parameters are $\alpha = 0.2$dB/km, $\gamma=1.3$ 1/(W·km) and $D=$16 (ps/(nm·km). The transmission link consists of 90 spans of this fiber with a span length of 80 km.

**10/2024**
I used this paper to verify my own simulation framework, especially my implementation of the split step Fourier method (SSFM) to model a standard single mode fiber (SSMF).

The focus was on recreating the results of figure 6 (b). It seems, that 

# Larsen, Jan 1996 - Design of Neural Network Filter (PhD thesis)

He describes the generical neural network architecture that is used in the thesis using something he calls the "canonical filter representation" (eq 3.1.2.1). A graphical representation can be seen in the schematic below.

![image.png](Assets/Papers.assets/Image%20(3).png)

- He uses pre-processing in order to *extract the essential information* contained in the raw input $x(k)$. Ideally, the vector $z(k)$ has fewer dimensions $p$ than $x(k)$ so that the dimensionality of the rest of the filter is reduced.
- It is stated, that PCA is particularly useful for time-series prediction.
- **Derivative pre-processor**
This means taking numerical derivates from the input signal. This makes sense, because many physical systems are described by differential equations. The pre-processed signal is generally written as $z(k) = [x(k), D\{x(k)\}, D^2 \{x(k)\}, …, D^{p-1}\{x(k)\} ]$, where $D^i\{\cdot\}$ is a discrete i'th order derivative operator.







Master's degree with a focus on microwave engineering, photonics and machine learning.

My master thesis, titled "Modelling and Optimisation of Interference based Optical Neural Networks", explores 1st how integrated optics can be used for energy efficient, high throughput artificial neural network inference and 2nd how such optical neural networks can be trained using machine learning methods.

# Masaad, Sarah - Experimental Demonstration of 4-Port Photonic Reservoir Computing for Equalization of 4 and 16 QAM Signals

These guys demonstrate a 16 node reservoir that uses 3x3 MMIs as nodes. It uses complex optical weights, implemented as phase shift and attenuation, between the reservoir and the coherent receiver.

Their results seem to be pretty nice.

# Nevin, Josh - Machine learning for optical fiber communication systems: An introduction and overview

In this paper, the following machine learning concepts are introduced in **section II B**:

- Neural networks
- Gaussian process
- Support vector machines
- Reinforcement learning

**Section III** talks about applications of these ideas to the physical layer of communications.

A. Quality of transmission estimation, B. Digital twins, C. Equalization in short reach applications

D. Fiber nonlinear noise mitigation in long-haul transmission systems:

    - They talk about how machine learning models can be used to model nonlinear channels and that therefore you can also use them for DPB. This could be more efficient than the SSFM.
    - References are made to publications, which
        - use extreme learning machines for 2000km QPSK and get results similar to DBP
        - use LSTMs to achieve better performance than DBP
        - many more references are made here
    - They state that the nonlinear noise generated in the fiber channel is non-Gaussian and therefore has to be handled differently from other noise sources we are used to

# Nielsen, Søren - End-to-End Learning of Transmitter and Receiver Filters in Bandwidth Limited Communication Systems

Journal of Lightwave Technology, unpublished as of 20.09.2024





# Nielsen, Søren's - ECOC Paper

### Overview

A 4-PAM optical fiber IM/DD system (2km reach) is modelled in Pytorch. The components that are include are:

- Up-/Down sampling
- DAC, ADC (implemented as 5th order Bessel lowpass filters)
- TX/RX pulse shapers (FIR)
- Ideal modulator, photodetector

The goal is to use gradient backpropagation in order to learn optimum filter weights. Optimal in this case refers to **ISI free transmission** and **low complexitiy** (small number of filter taps).

### Training details

The loss function is calculated as the MSE (mean square error) of the TX and RX symbols.

Optimizer is ADAM with adaptive learning rate.

Gradient norm clipping before weight update, filters are normalized after the update.

3 scenarios are compared: 1. & 2. fix either the TX (PS) or the RX filter and optimize the other, 3. optimizes both simultaneously.

### Results

Scenario 3. is the only one which produces nice results, i.e. the SER theory for AWGN is matched.

The following figure shows how the joint optimization (almost) fullfills the Nyquist criterion.

![Image.png](Assets/Papers.assets/Image.png)

# O'Shea, Timothy - An Introduction to Deep Learning for the Physical Layer

This paper talks about interpreting communication systems as autoencoders that perform a reconstruction task. Others would call this End-to-End optimization of communication systems. 



The autoencoder / communication system looks like this:

- Symbols $s \in \mathcal M = \{1, 2, . . .\, M\}$ are to be transmitted from the transmitter to the receiver.
- The symbols are encoded as a one-hot vector $\mathbf 1_s \in \mathbb R^M$. 
- These OH-symbols are fed into the first part of the transmitter, which consists of multiple fully connected NN layers. The last part of the transmitter is used to normalize the output, so that it makes sense physically.
- The output of the transmitter has length $n$ per symbol.
- In this paper, the channel simply add noise to the transmit sequence.
- The receiver also starts with multiple fully connected layers and ends with a softmax layer, which puts out a vector $\mathbf p \in \mathbb R^M$ which *is a probability vector over all possible messages*.

The training of the autoencoder is performed using stochastic gradient descent (SGD) with the loss function being **categorial cross entropy loss** between $\mathbf 1_s$ and $\mathbf p$.

The training was done using a fixed signal-to-noise ratio using the Adam optimizer. There is more talk about SNRs in chapter IV. B, but they state that training at a fixed SNR and then running the system at another is generally not that simple. 

The code is available on Github and the repository is called **Siona**. A tutorial on autoencoder as transmission systems is available [here](https://nvlabs.github.io/sionna/phy/tutorials/Autoencoder.html).



They show that different physical constraints (limited average power vs. fixed energy) lead to different performances.

The also introduce something called **Radio Transformer Network (RTN)**, which is shown below. The input $\mathbf y$ is the output of the channel.

All the parts of the RTN are differentiable and deterministic and thus can be part of SGD optimization. This is a beautiful example for how successful machine learning depends on finding a clever representation of the important information.

>     *Although there is theoretically nothing an RTN-augmented NN can do that a plain NN cannot, the RTN helps by incorporating domain knowledge to simplify the target manifold, similar to the role of convolutional layers in imparting translation invariance where appropriate. This leads to a simpler search space and improved generalization.*

![Image.png](Assets/Papers.assets/Image%20(2).png)





![Image.png](Assets/Papers.assets/Image%20(3).png)

# Staffoli, Emiliano - A Silicon Photonic Neural Network for Chromatic Dispersion Compensation in 20 Gbps PAM4 Signal At 125 Km and Its Scalability up to 100 Gbps

Journal Article from JLT, following up on [Staffoli, Emiliano - Chromatic dispersion compensation via an all-optical perceptron](Papers.md#staffoli-emiliano--chromatic-dispersion-compensation-via-an-alloptical-perceptron). Now with PAM-4, a custom loss function and again some good results.

# Staffoli, Emiliano - Chromatic dispersion compensation via an all-optical perceptron

In this paper, the researchers produce a small photonic neural network with 15 parameters to use it for chromatic dispersion compensation in IM/DD links. In the fiber link, the PNN is placed before the fiber channel, making it a pre-compensation scheme.

The PNN is constructed by splitting the input signal into 8 copies, and delaying each copy $i$ by a time delay $i\Delta t$. Then each of the copies undergoes both a phase shift and a attenuation. Both these operations are done by thermo optic phase shifters.
This design makes the PNN work like an all optical, complex, finite impulse response filter.

They achieve good compensation results, bringing the BER vs. SNR curve close to the AWGN limit for transmission distances uo to 125km.

# Xiao, Qiarong 2025 - Concept and experimental demonstration of physics-guided end-to-end learning for optical communication systems

These guys perform end-to-end optimization by using the actual (physical) channel in the forward pass, and then backpropagating the gradient through a simplified channel model.

![Image.png](Assets/Papers.assets/Image%20(4).png)



When they talk about "compensating nonlinear effects", they are actually talking about the modulator nonlinearity, not the one from the optical fiber.

# Xu 2025 - New Perspectives on Perturbation-based Pre- Distortion and Post-Compensation for Nonlinear Optical Transmission

Proposes a 1st order pertubative model for the nonlinear fiber channel. This model is based on an **additive-multiplicative pertubation** and they propose a multiplicative-additive predistortion and postcompensation.

#### Abbreviations

| LP | launch power      |
| -- | ----------------- |
| PD | pre-distorion     |
| PC | post-compensation |
| GD | gradient descent  |

#### Symbols

Transmit symbols $a_k$

Matched filtered RX symbol $b_k$


