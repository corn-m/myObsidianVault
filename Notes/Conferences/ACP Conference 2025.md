# ACP Conference 2025

### Friday

- 10:30 - 11:15 Vivien Chen: *Components, DSP, and subsystem design for ultra-high-speed optical transceivers* (Ballroom B)
- 11:30 - 11:45 Da Lv On (C)
- 13:30 - 14:00 Hartmut Hafermann: *SOA modelling* (B)
- Danach optical computing session (D)

### Saturday

- 13:30 - 14:00 Deming Kong: *Multidimensionally Encoded Photonic Matrix Multipliers for Digital Optical Neural Networks* (D)
- 13:30-15:30 · November 8, 2025 · Saturday
Inverse Design Session (C)

#### 

#### Statements

- ML makes better use of existing resources
- E2E learning especially suitable for cases where the optimum solution is unknow: nonlinear fiber channel (NLSE), DML (rate equations), MRR (chirp and so on)

#### Instructions from Darko

What is a tutorial talk?
→ From zero to hero. Very detailed lecture on one topic, start with the math.

- [ ] Find the chairman, introduce myself, say Darko is missing
- [ ] Use Darkos first slide (important: contact information)
- [ ] Acknowledgment
- [ ] Have the paper list at the beginning, let them take photos



- [ ] Inform them about Darko missing (unfortunately) when I pick up my batch
- [ ] Find out how to upload the slides (at least a day before)
- [ ] Ask Francesco whether he has an updated version of this slide:

![image.png](Assets/ACP%20Conference%202025.assets/image.png)



## Storyline

1. Motivation
2. State of the art, state of the problem
3. ML theory
4. ML for optical communications
5. Examples



Compare E2E learning to RX-only filter optimization (using MLSE, what is MLSE?)

Include epoch counter in the animated FIR optimization

Explain the concept of a loss function

Mention that this is only supervised learning





+ #### Intro

    The Nobel price in 2024 was awarded to John Hopfield and Geoffrey Hinton for "foundational discoveries and inventions that enable machine learning [with artificial neural networks]".
This highlights how ML can be used as a powerful tool in diverse areas of physical science. And the fact that ML is such a powerful tool is probably also the reason why so many other researchers already investigate its benefits for digital communications.

    I am PhD student Cornelius Middelhoff, and

    … my group at DTU, named Machine Learning in Photonic Systems, is headed by Darko Zibar and we do exactly that: apply ML to photonic systems. Those systems range from optical communications over fiber sensing to optical frequency combs and then even optical and quantum computing. [show ML vs. photonics slide]


    Overview:
Before we can talk about all the cool things that ML is useful for, I will have to introduce some of the core concepts and math behind it. After that I will present a few highlights of what the do in my group. I hope you take some inspiration from it on how you can use ML for you own problems and maybe even collaborate with us at DTU.


+ #### Overview

    In this talk, I will first introduce some of the core concepts of machine learning and then show how these ideas can be applied in the context of optical communications and beyond, by highlighting some of the research of our group, Machine Learning in Photonic Systems at DTU.

+ #### State of the art

    At ECOC 2025 in Copenhagen, we could get a feeling of what the hot topics in optical communications are at the moment. As always we saw a drive to increase baud rates and bit rates. To do so, people use more optical bands and more cores in the same fiber, while also having classical, quantum and sensing signals co-exist. Integration on silicon played a big role, think amplifier and modulators but also single and comb laser sources.

    All of these goals that we researchers and the industry set come with practical challenges.

    To make you to pay attention to my talk, I want to start with a quite successfull example of using ML to solve one of these problems. In this example, some researchers at Google Deepmind set out to improve the power efficiency of google datacenters. ... If you want to read more about it I suggest this article.

+ #### ML basics
    - **3 Step process**
These 3 steps are the same for every (supervised) ML task
    - **Learning the parameters of a neural network**
Introduce a polynomial fit as an example
    - **Topology of the linear model**
This is a mini-ANN. Explain the relation between diagram and formula. 
    - **Learing the weights in one step**
We now $\phi(x)$, we know the $y$ that we want, so the bring the $\phi(x)$ to the other side of the equation and can then calculate the weights $w$.
    - **Learning the weights using gradient descent**
Mean square error: this is what we call **loss function**. Is important later.
    - **Deep neural network: more layers**

    - **Gradient descent, weight update rule**

    - **All we need is the chain rule**
You might remember this from you bachelor and first year calculus
    - **Automatic differentiation**
Makes life easier. Although a simple idea and in use for many years, still is a key enabler for the most advanced ML products like LLMs, image recogition
    - **Non-gradient based techniques**

    + Fließtext

        So who here has ever used any machine learning themselves? Implemented some neural network or so in python or matlab?

        Well to begin on a very high level, there always is a three step process for tackling a problem with ML. Once we defined the problem that we are trying to solve, we come up with some example solutions. Step two is that we choose the type of model that we think is best suited for this problem. And in the third and last step, we train our model so that it learns how to solve the problem.

        Let's look at something that is totally not communication related: handwritten number recognition. Here we have the labeled data (example solutions). Then we choose a model (ANN or CNN). And finally we train the model. At the end it can classify handwritten numbers.

        Well how does this relate to communications? I would say it is basically the same thing, because the waveforms at the output of the equalizer always looks slightly different, but we still have to classify it as a one or a zero. (data: show 4-PAM eye diagram that is bad, cirlce around the top is "1", also for zero, model is a threshold, maybe histogram of received values, training is finding the right threshold)

        It has a wide field of applications, but the beautiful thing about ML is that the same methods can be applied to a big range of problems, even outside of engineering.

+ #### ML for (optical) communications
    - **Fiber optic communication system: block diagram**

    - **Fully ML based communication system**

    - **ANNs for everything**
It **does** work, but no one is going to buy this.
    - **Degrees of freedom for optimization**
We can look at a communication system as a concatenation of funcional blocks. Some of the blocks are fixed and work perfectly (Bits to symbol, up/downsampling). Some of the blocks work very nicely and we even have control over them (pulse shaper, equalizer). And some of the blocks cannot be controlled and they reduce the signal quality (ADC, channel, laser).
    - **The benefits of using E2E machine learning**
Let's look only at the TX and RX filters
We **do** have an analytical optimum solution for this
Which can be learned by machine learning (show video, show for same TX and RX and for individual optimization)
Mention the **3 step method** of ML (data=bits, model=filter coefficients)
    - **The benefits of using E2E machine learning: nonlinear**
Optimum solution is not known
    - **Tx and Rx DSP optimization**
The idea: we don't have to derive the analytically optimal solution, but we instead learn it. We hope that (like with the RRC before) we can find the optimum solution by training

    

    + Fließtext
        - We can look at a communication system as a concatenation of funcional blocks. Some of the blocks are fixed and work perfectly (Bits to symbol, up/downsampling). Some of the blocks work very nicely and we even have control over them (pulse shaper, equalizer). And some of the blocks cannot be controlled and they reduce the signal quality (ADC, channel, laser).
        - If we treat communication as a machine learning problem and look at the first step, then the input data is bits, and the output data is the same bits, which makes our lifes a bit easier because we dont have to label the data by hand.
        - Then let's really treat the communication system as a ML problem and replace everything with neural networks! Sounds a bit crazy and no network operator is going to buy this product from us, even if we can show that it works. And we can show (video)
        - But let's be more realistic and consider how we can improve existing communication systems rather than building a new one. Coming back to the blocks that have some degree of freedom, let's apply gradient descent with the chain rule to them. Then we can optimize the transmitter and the receiver at the same time, jointly.
(Show here an animation of how the pulse shaper learns RRC in an AWGN scenario)
+ #### Examples
    + **Søren Føns Nielsen**

        **Motivation?**

        - All of this is simulation only!
        - Compare joint optimization with TX/RX only optimization

        

        - System 1: bandwidth limitation + AWGN
100 GBd signal, ADC/DAC are lowpass filters with 45 GHz 3dB-bandwidth, channel is AWGN
        - Four variants
1: learn PS + fixed RX-RRC
2: learn RxF + fixed TX-RRC
3: learn PS+RxF
4: fixed TX/RX-RRC + learn FFE (>1sps)
        - The PS+RxF converges to the theoretical limit for increasing filter length. The other approaches all show higher SER. (figure)
        - The zero ISI criterion ($B(f)=\sum ... = const$) is seen to be fulfilled by the joint optimization (figure)

        

        - System 2: ADC+DAC band limitation, electro absorption modulator (nonlinear voltage-optical amplitude relationship, introduces chirp). Photodiode with thermal and shot noise.
Channel is SSMF (chromatic dispersion + attenuation)
        - WDM is implemented in order to impose a bandwidth limitation on the channel of interest
        - V_bias is also optimized now.
        - Comparison to 2nd order Volterra EQ with >1000 parameters
VNLE is used in two scenarios: with fixed RRC and with learnable PS

        **→ Take away from this**: we can always increase the complexity of the system that we are optimizing. We use resources more efficiently. We don't have to invent new systems, just make better use of existing ones (see Volterra + PS). This is unique to the E2E-optimize-everything-together-holistic-approach. 

    + **Sergio Hernandez Fernandez**

        JOCN 2024: End-to-end optimization of optical communication systems based on directly modulated lasers

        - Motivation: DMLs are cheap but have low bandwidth, causing distortions: nonlinear distortions of the DML in large signal regime (which offers sufficient power). Also the interplay between modulation bandwidth and extinction ratio (depending on bias current)
        - There has been a lot of work to compensate the DML impairments (prob. const. shaping PCS, discrete multitone transmission, faster than Nyquist signaling). So far, these have only looked either at the TX or the RX. For example sequential learning, in which both sides are optimized alternatingly, while keeping the other one fixed
        - In this work, we want to use E2E learning. 
DMLs are modelled using rate equations. [Parameter extraction is necessary but has been widely studied and can also benefit from machine learning.]
Rate equations are not suitable for gradient backpropagation (show the rate equations). We first need to build a differentiable model of a DML ("surrogate").
        - This is done by using learning the weights of a "convolutional attention transformer" (like chappyT). Goal: should be able to handle different bias currents, input waveforms
1st create many input output samples using diverse input data and the rate equations, 2nd fit the model
        - The surrogate works nicely, see figure 10
        - Then we start the E2E approach using the surrogate. Learnable parameters: bias current, peak-to-peak current, constellation points, pulse shaping, equalization (show a diagram at one point, ideally before the surrogate stuff). Bias and peak-to-peak currents are limited to stay in a realistic regime.
        - Results are nice
        - Benchmarks: non-equalized system, RX FIR EQ, learnable PS + Volterra EQ (all with fixed currents)
        - Later, Sergio proved this approach in experiment









Part 1: Problem setting

Machine learning is about solving a problem by 1. generating some example solutions 2. choosing a type of model 3. training the model by updating its internal weights.
Example 1: how a CNN is used for MNIST. Problem: "character recognition" 1. show some pictures with labels (=solutions to the problem). 2. show a CNN (=model type). 3. show animation of weight update
When we as photonic researchers use ML, we (often) have the advantage that we do not need to label the data from hand
Example 2: geometric constellation shaping. problem: "avoid bit errors" 1. show input (bit sequence) and output (bit sequence). 2. show communication system as ML model (blocks: only transmitter and AWGN channel and receiver). 3 show animation of how the constellation points move around

Part 2 theory

Gradient based:
Chain rule: show communication system block diagram, explain how the DML driving voltage changes the eye opening. But it's hard to tell what exactly the influence is. In ML, the optimizer *does* know the influence, not because of magic but because of the chain rule.
Non gradient based
Kalman filter

Machine











## Logistic matters

### Program

![Screenshot 2025-10-16 at 09.14.32.png](Screenshot%202025-10-16%20at%2009.14.32.png)

+ **Other talks in the session**

![image.png](Assets/ACP%20Conference%202025.assets/image%20(2).png)

### Einreise

[Auswärtiges Amt,](https://www.auswaertiges-amt.de/de/service/laender/china-node/chinasicherheit-200466#content_3) [Chinesische Botschaft Berlin](https://de.china-embassy.gov.cn/det/sgyw/202504/t20250415_11595017.htm)

Auf dem aktuellen Stand am 03.09.2025 könnenStaatsangehörige aus den folgenden Ländern(…, Deutschland, …)  mit einem gültigen gewöhnlichen Reisepass für Aufenthalte bis zu 30 Tagen für geschäftliche und touristische Reisen, für Besuchsreisen, zum akademischen und kulturellen Austausch und zum Transit ohne Visum in die Volksrepublik China einreisen. Ausländer, die die Voraussetzungen für eine visumfreie Einreise erfüllen, müssen sich nicht bei einer der chinesischen Auslandsvertretungen im Ausland anmelden.

Auch bei visumsfreien Aufenthalten müssen sich Reisende innerhalb von 24 Stunden nach Einreise beim für den Wohnort zuständigen Public Security Bureau (Entry-Exit-Administration) registrieren; bei Unterkunft in einem Hotel übernimmt dieses die Anmeldung.





## Stuff that I will not use anymore

+ ### Juan, Roman Fiber sensing

    In fiber sensing, ML is effectively the only option you have in order to evaluate the data that is produced by the sensor. There is so much stuff to look at, because the sensor is so long and also because it operates continuously, so we have a huge time span to analyse. The only other option would be to visually show the signal to a person, who then recognizes the waveforms/pattern of certain events manually → which is actually also a neural network = their brain.

    Actually, Juan worked with marine scientists who did exactly that: record acoustic data with a fiber, then look at the waveforms for hours and identify the fish that were present.

    So to efficiently make use of fiber sensors, we need **event detection and classification, pattern identification** from ML, in order to analyze the temporal patterns.

    So since we know that we need machine learning, **we need labeled data to train the models**, which is also something that was discussed at ECOC a lot. As part of the SOFIN project, Roman is analyzing the statistics of some labeled events/data that is available already, in order to generate synthetic training data.

    A different challenge in fiber sensing is the sensitivity, which is mainly limited by noise. Huwei recently derived (and published) a quantum limit for the noise (shot, ASE, other effects from within the fiber). By removing the influence of any noise source in the system, we aim to increase the sensitivity.
Juan is using Kalman filter for phase estimation. In the background, noise is removed in this approach. This is part of the ICON project.

    

    Juan in his PhD: insect sensing, corrosion in pipelines

+ ### Dimos, spectral shaping

    When using frequency combs for any application, we want their spectra to be as flat as possible over a band of interest. This flatness is useful for telecom (where we normally would have an array of lasers whose power output we can control individually) but also for sensing and other applications (list more).

    However, the different comb technologies (microring, EO, mode locked laser) produce spectra that are far from flat, often with a high power center wavelength. Currently, the standard way to achieve flatness is to attenuate the central carrier, make the comb flatter by attenuating other lines as well and then re-amplifying in order to get back to the required output power. This way not only requires a large number of  components, it also introduces noise at multiple points.

    In this machine learning based approach, Dimos is simulating a systems that takes any comb spectrum as an input. This electric/optical field is then passed through a waveshaper (?, spatial phase modulator, device could be omitted) which applies an individual phase shift (relative to the center line) to each of the comb lines of interest. Next, the field passes through a waveguide, in which the nonlinear Kerr effect is excited and leads to four wave mixing. The dispersion profile and accumulated nonlinearity can be tuned so that these effects, together with the tuned phases of the lines, lead to a **redistribution** of power among the comb lines.

    Dimos uses the SSFM to simulate this system and **optimize the dispersion profile, accumulated nonlinearity and the phase relationships** with **gradient descent**. The objective is to be as flat as possible in the band of interest. Also, the system is penalized for moving power out of band, so that the overall power is as high as possible while being evenly distributed.

    So far all of this is in simulation only.

    The amazing thing about this is that instead of flattening the comb spectrum by throwing away power in the center and then amplifying everything again, the power is efficiently used by redistributing it to where it should be. The approach can be adapted to the spectrum of any comb technology.

    

    CLEO paper (2024): mode locked laser

    Right now working on microcomb (center power is very high, neighbouring channels sometimes ~40dB lower). Dimos makes these large differences way smaller.

    Commonly, one would waste lots of power: supress the carrier, make comb flat, then amplifiy again. Here, we are way more power efficeint because we **redistribute** the power among the lines. **parametric** because we dont change the thing itself (no attenuation, amplficiation) parametrically change the comb through the phase relationship

    

+ ### Jasper, phase noise estimation

    Jasper uses a Kalman filter to estimate the phase noise of a frequency comb. The advantage of his method is, that we can look at multiple spectral lines at the same time and the model predicts the phase noise for every line individually. If we would look at the lines one by one, we would not be able to see patterns that connect the phase noise of the lines as a function of the line number. This approach allows us to describe the phase noise of the individual lines with a few parameters that characterize the whole comb, rather than having one measurement per line.

    The way this works: first, me mix the optical signal of the comb with a second laser, which results in a low frequency beat spectrum (heterodyne measurement). If we then use electronic detectors with a sufficient bandwidth to fit multiple comb lines in, we can analyse all of them at once (multi-heterodyne).

    We have a formula [sum of sines, see photo] that describes the spectrum of the comb after heterodyne detection. It has one amplitude parameter, one frequency and one phase noise term per comb line. The phase noise term is a function of time. The goal of the approach is to find these parameters (especially the time dependent phase noise term, for every line). If we take two measurements, the time series of the phase noise will be different, because it is noise. But their spectra will be very similar.

    The Kalman filter is initialized with random or chosen parameters for the amplitude, frequency and phase noise. Then we use a **loss function** to calculate an error metric and then we **update the weights** using **gradient descent**.

    With this approach, we can find analytical descriptions of phase noise that have not yet been described (different method though, Holger).

    

### Presentation

- Machine learning as a tool for s**haping of optical frequency combs**, for **fiber sensing**, for **communication**
- ML as a tool for *getting more out of the systems we already use*
- ML photonic neuromorphic hardware
1. Improve photonic systems using machine learning
2. Design photonic systems as ML processors
3. Analysis of photonic devices using ML (phase noise meassurement)
- Where do we use the gradients and where do we use RL?
- Viswa is using ML to make better use of exisiting systems. In the next step, he will also optimize the physical parameters, taking it one step further.
