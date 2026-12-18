# Meeting Notes

Link to [Journal](Journal.md), [Daily Biznez](Daily%20Biznez.md).

# 14/01/2027 Comm.Sys. simulation (with Christophe)

### Questions

- [ ] Definition of the power of a signal
Valid only for signals that are mean-free and in $[-1, 1]$? Or also for signals in $[0, 1]$?
- [ ] Mach-Zehnder modulator: Can I understand the transmission formula as the field intensity?
The cosine takes values between -1 and 1, what would a negative output correspond to?

# 09/10/2025 Supervisor meeting

### Remarks on my MRM model

- RC time constant of the PN junction is not modelled in Erwan's approach. Low-pass filterin the voltage before calculating $a(t)$ and $\phi(t)$ should do the trick, could simultaneously model the DAC or other TX components that have LP characteristics.
- Concerning validation:
    - Use either Erwan's model, which is trusted by Darko, Francesco and Christophe
    - Use analytical small signal models
- The approach to relate the voltage signal to $a(t)$ and $\phi(t)$ is valid and the others agree that it can be useful in modeling specific rings that are physically available.

### Timeline

1. Validate the MRM model
2. Is it differentiable?
3. Geometric constellation shaping
4. Pulse shaper, matched filter optimization (linear FIR, 2sps)

### Base case system

IM/DD, B2B, noisy PD, TX lowpass filter (DAC/junction), no additional RX EQ

Benchmark against: Volterra, MLSE

In those short reach links, pulse shaping is mostly done with NRZ (maybe RRC)



### People to keep an eye on

[David Plant](https://scholar.google.com/citations?user=yqIH3sMAAAAJ&hl=en) (McGill University, Canada)

[William Shieh](https://scholar.google.com/citations?hl=en&user=lWuq7IQAAAAJ&view_op=list_works&sortby=pubdate) (Westlake University, China)

[Alan Pak Tao Lau](https://scholar.google.com/citations?user=nZuuG7QAAAAJ&hl=en) (Hong Kong Polytechnic University)



### Recommended Paper

[400-Gbps/$λ$ Ultrafast Silicon Microring Modulator for Scalable...](https://arxiv.org/abs/2509.01555)



# 15/09/2025 Sergio + Darko DML talk

DMLs are not used in Single Mode Fibers

DML/External modulation + SOA is relevant PON

Ring modulators + SOA (David Plant, Leslie A Rusch Ultrafast coherent dynamics of MR)

E2E in MRR



### Follow exactly Sergio's process from the review paper (JOCN 2024)

This time for an IM/DD system that has a DML+SOA configuration in the transmitter

1. Generate diverse dataset for $I_\text{bias}$ and $I_\text{pp}$
2. Generate the target data for the DML+SOA by using rate equations or a different model (supplied externally)
3. Train the system end-to-end with the surrogate model
Pulse shape, TX constellation, receiver filter, currents $I_\text{bias}$ and $I_\text{pp}$, anything else? @Sergio
4. Validate using the rate equation model
5. Write a paper

@Darko: what can go wrong with this approach? Is this relevant for industry? Which other groups/researchers (if any) work with similar approaches?



### Possible next steps

- Validate the findings in an experiment
- Quantum cascade laser for free space optics (together with whom?)
- Frequency comb for WDM (possibly at DTU?)
- Microring resonators as modulators
→ Does someone use them at DTU?
→ Can I use a (differentiable) model from someone in MLiPS?



### Open questions

- How do we choose the laser to model? Is there any group/researcher that has a DML+SOA setup that we could test the results on?
- Does someone at DTU run a DML+SOA setup?
- Realistic use case:
    - Is this DML+SOA setup used in intra DC connects? Inter DC connects? FTTH (PON)?
    - Is this often used together with WDM? Multi mode fibers?
    - Which central wavelength is commonly used?
    - Is the use case more likely to be point-to-point or is the signal split up later?
    - Is probabilistic shaping really a thing?
- Agree on baud rate, distance, single WL vs WDM, etc.
- Which types of lasers are driven using direct modulation and thus are interesting to me?
- **Collaborators???**
- Where in all of this is the research gap? And the novelty?
    - Modelling lasers using ML-approaches?
    - E2E optimization in IM/DD?
    - The combination of both?
- What does Francesco think?

# 09/09/2025 Sergio DML talk



The clear next direction is to add noise to the model.

No one in end-to-end actually takes the time to properly look at the noise

Parameter extraction for actually modelling lasers is really difficult (like for the rate equations)

Bayesian modeling

DML+SOA

Relative intensity noise?

Robert Borkowski / Seb Savory / Hou Man Chin (QKD) + Tobias Gehring 



PON: 

# 08/07/2025 Supervisor Meeting

Show comparison of FIR optimization results vs. CDC only when changing the channel spacing from 200 GHz to 160 GHz. **How much spacing makes sense?**



- Darko suggested courses from DTU Compute on machine learning



#### We agreed to further investigate the gains from optimizing linear filters end to end.

For that, we will study how big the gain is when varying the channel spacing and how long the filters should be. The result of this study should look like a 2D heatmap, where on the x-axis we have the channel spacing and on the y-axis we have the FIR filter length. The heatmap is valid for one operating point (→defined by power per channel) and shows either Q-factor or the mutual information.

The study should show the limits of FIR filters and at the same time determine whether shorter filter lengths can be enabled by using end-to-end optimization.

System specs: 7 channels, vary the FIR number of taps between 20 and 50 symbol lengths. 



Darko suggested to then replace the FIRs with a time delay neural network.

# 24/06/2025 Supervisor Meeting

- I assume it is better to try and find NL resistant pulse shapes without adding ASE noise from the channel (in the beginning)

# 12/06/2025 Supervisor Meeting

### ToDo

- Make new meeting outlook event that includes Francesco (who has to leave at 3pm every day)
- **Go to this** **[ACP conference](https://acpconf.com/)** **in China in November**
    - Darko is an invited speaker but has to go to Japan at that time
    - Dates are 05.-08. Nov. 2025
    - Location is less than an hour from Shanghai

### **Teaching**

- This autumn: [Intelligent systems](https://kurser.dtu.dk/course/2025-2026/34366) (34366)
- January: [Machine learning techniques for design and optimization of communication systems](https://kurser.dtu.dk/course/2025-2026/34242) (34242)

### PhD Plan: Courses

- Ask Sergio if he has any recommendations
- There is a list of mandatory courses
- Darko suggests:
    - Experimental courses
    - His course "Digital communication receivers"
    - Do not waste time on this



# 03/04/2025 Supervisor Meeting

## ECOC paper until 25/04

### **Non included effects:**

- Quantization noise
- Photodiode noise
- Laser noise
- Dual Polarization Fiber
- Polarization mode interference

### **Literature review necessary**



### **Discussion**

For the ECOC submission:

- Recreate SER plots with smaller step size (0.5 dBm)
- Study the filter length:
    - How short can they be without compromising performance?
    - 32 taps is realistic in the RX
- Integrate the FFE into the learnable FIR at RX
- Also consider learnable CDC
- Add more neighbouring channels (5) with the system trained on 3
    - See how the performance compares
    - If the performance does not scale, train with 5 channels



The very interesting thing about my system is the extremely low complexity and the fact that I perform as well as the DBP. This way, the complexity of the system does not need to be increased.

# 20/03/2025 Supervisor Meeting

Darko wants a baseline scenario to be defined and wants to see the following SER vs. P_in plots:

- CDC + RRC
- CDC + learnable Filters
- DBP + RRC
- DBP + learnable filters



**Baseline parameters**

$R_\text{sym} = 150 \text{ GBd}$, $\alpha_\text{RRC} = 0.1$

$f_\text{ch. spacing} = 165 \text{ GHz}$ → agreed to change it to 200 GHz on 25.03.

$N_\text{WDM} = 3$, $\text{sps} = 8$

$D = 17 \frac{\text{ps}}{\text{nm}\cdot \text{km}}$, $\gamma = 1.3\, (\text{W}\cdot \text{km})^{-1}$

$\text{Nf}_\text{EDFA} = 3.0 \text{ dB}$

$N_\text{span} = 10$, $L_\text{span} = 100 \text{ km}$

# 20/02/2025 Supervisor Meeting

#### Agreements

- We will (for now) not be doing block wise processing. Darko said that CD compensation for example, which requires taking the FFT finite length blocks, is heavily optimized by communication engineers and today has extremely small penalty (~0.1 dB) compared to infinite length FFTs.
- The digital backpropagation is not only unrealistic, because it assumes we can apply many many FFTs and IFFTs, but also because it assumes that we can compute the FFT of an infinitely long signal.
- Our goal is **not** to find an analytic description of how we can achieve inter-symbol-interference-free communication through a nonlinear channel. We simply want to use end-to-end learning and clever nonlinear filter topologies to find  resilient waveforms by 'brute force'.
- We will have three systems from now on. They all share

    Sym. Source → Upsampl. → TX-DSP → **MZ-Modulator** → Fiber Ch. → **Coherent RX** → RX-DSP → Decision

    1. Linear System

TX-DSP = RRC

RX-DSP = RRC + CDC

    1. DBP System

TX-DSP = RRC

RX-DSP = DBP + RRC

    1. NLF System

TX-DSP = NL Pulse Shaper

RX-DSP = NL Pulse Shaper (+ CDC)

- Submitting to ECOC should not be a priority, if we have something we have something

#### To read

- In order to get a grasp of what nonlinear filter topologies are out there: Jan Larsen, Design of Neural Network Filters (PhD Thesis)
- For a state-of-the-art description of what a coherent system looks like: Seb Savory, Digital Coherent Optical Receivers: Algorithms and Subsystems

#### Top priorities

- Top 1: Implement the MZM and a coherent receiver, including bandlimited photodiodes
- Also ditch the block processing
- After the coherent receiver, we only have 2 sps

#### Other stuff

- How does Soren calculate loss? On symbols or the downsampled signal? Darko mentioned something about "optimizing the normalization factor"??



# 06/02/2025 Supervisor Meeting

#### General thoughts

What is the problem??? → see Journal entry

In the future, revisit the Volterra Equalizer, because reviewers are going to ask for it as a benchmark.

Connect the CDC and whatever else I do in the frequency domain, as in don't take do FFT→CDC→IFFT and then take another FFT for the neural network filter (uses unnecessarily many FFTs).

I could down-sample after the channel select filter because I am left with only the information of the central channel which is limited to $f_{sym}$.



#### **To Do now**

+ Do the stuff that I put on my "problems" slide
+ AWG channel select filter can be taken from Søren



#### Reading suggestions

- *Overlap and save* for passing long signals through the channel without having huge neural network equalizers
- Freq. domain filters in *Adaptive Filter Theory* by *Simon Haykin* 

# 30/01/2025 Meeting with Francesco

## **Discussion about using an adequate step size in the split step Fourier method**

- The NL phase rotation is calculated on the instantaneous power, not the average. There could be power peaks in the signal that are much much larger than the average signal power.
- Also, different pulse shapes produce different peak powers for the same average optical power.
- The linear phase shift (through CD) does not play as big of a role as the nonlinear phase rotation



## Take-Aways

- Implement the Manakov equations asap
- Limit the nonlinear phase rotation to 0.01 rad, by calculating adequate step sizes before the start of the simulation
- Generally speaking, it does make sense to train models and run simulations at lower accuracy first. If some results is very interesting and has to be precise, run this specific case with increasing accuracy until the results are no longer changing with increasing accuracy.

# 16/01/2025 Supervisor Meeting

### Topics

1. I am worrying about the inaccuracies of my simulation

→ step size, frequency resolution

2. Volterra series equalizer does not outperform CDC
3. I should switch to the Manakov Equations in the SSFM to model dual polarization accurately
4. Working from home on Wednesdays because of my Danish class
5. Working from Rome to visit my beautiful, amazing girlfriend once in a while
6. Group meeting upgrades:
    - Darko should give a regular update on organizational matters
    - I will compile some ideas to make the meeting more beneficial for everyone

### Outcomes

1. We agreed on a uniform step size of 1 km for all simulations, should be accurate enough for the central channel.
2. Copy from Søren **or** use the analytic solution to the kernels
3. Skip for now, keep the problem as simple as possible
4. Approved
5. No problem up to once a month
6. Go ahead,
    - Darko agreed
    - We will discuss them in the first meeting of 2025

### Other remarks

- In my slides for the supervisor meeting:
    - Compile a list of relevant papers for the topics on a slide
    - More details, like e.g. equations that are important
- In general, follow the state of the art more closely, in order to know where I stand
- Talk to Francesco about SSFM step size

# 05/12/2024 Supervisor Meeting

### Last time

- Discussed [Nonlinear Filters](Nonlinear%20Filters.md) ideas

### Discuss today

- What would an improvement in SER vs SNR look like that is good enough to be published?
Moving the curve by x dB to the right? Increasing optimum SER by  x dB?
- Gaussian filter??
- How do I move forward? Is it a good idea to spend some time away from my simulations and do a theory deep dive? What is the intermediate goal that I am working towards?
    - Complex valued neural networks
    - Nonlinear filtering, what does it take to move frequency components?
- What can I prepare for this ECOC meeting

### Results

**Next steps, in order of importance:**

1. Make sure to have the Volterra series equalizer as a **working** benchmark
It should definitely produce some improvement over CDC
2. Implement the one-step-SSFM filter (*SSFM-mimic*)
Insert an optimizable $\varepsilon$ in the exponent, a linear scaler before multiplication with the signal
It should also definitely outperform the CDC case
3. Revisit both the time domain and the frequency domain neural network filters.

**Other things to consider:**

- Always try new filters in the RX only while fixing the TX to RRC. If the filter makes sense, it should already generate an improvement like that.
- Implement the channel-select as a Gaussian filter, since in real-world systems this is done in the optical domain using arrayed waveguide gratings, which have Gaussian response
Read up on that.
- Use three WDM channels for all future simulations.
- The neural network filters probably often get stuck in local minima. Take away the parallel FIR filters in those optimizations and try a lot of hyperparameters, e.g. way more iterations, many many initializations

**Prepare for the ECOC meeting tomorrow:**

Short presentation, maybe 3 slides: 1. Problem setting, 2. State of the art, 3. My approach

# 20/11/2024 Supervisor Meeting

### Last time

- Learnable FIR filter SERs were better than DBP
→ impossible, try to find out why
- Implement WDM, use as BW limiting factor

### In the meantime

- Implemented WDM system
- Inserted a bandwidth-limiting filter after the TX DSP

### Discuss today

- Show image transmission
- Present results from:
RX-FIR, TX+RX-FIR, Nonlinear filters
- Discuss CLEO submission



### Results

- Read the PhD thesis that Darko sent ('Design of neural network filters')
- Look into Volterra Series Equalizers as a new benchmark
- Implement the following filter design, which mimics the split step method

![image.png](Assets/Meeting%20Notes.assets/image.png)

# 07/11/2024 Supervisor Meeting

### Discussion

- The results actually seem to good to be true
- Probably due to (among other reasons) the bandwidth of the optical signal
- Implementing multiple WDM channels could be a more elegant way to limit the bandwidth of the TX FIR



### What to do next

- Implement a system that has 3 WDM channels. All channels share the FIR filters. 
- During optimization, only consider the input/output of the central channel for loss calculation
- This should reduce the used bandwidth of the FIR filter due to the other channels interfering



### What do to in the future

Read chapter 6 (Multichannel Systems) of Agrawal - Fiber Optic Communication Systems

Model these components closer to the real thing:

- Coherent receiver
- ADC/DAC with bandwidth limitation
- (Modulator)
- Optical channel select filter (bandpass)
- whatever else Agrawal says







# 24/10/2024 Supervisor Meeting

### Last time

Some doubt about whether my simulation works correctly (could not recreate the results from Darko's 2012 paper)

Task: compare Edson's OptiCommPy simulation to mine, also compare analytical solution of the NLSE for D=0 to my simulation.

### Progress

Both the analytical solution as well as OptiCommPy yield the same result for the parameters from Darko's paper.

Also made a comparison to a reference curve from Irukulapati - Stochastic Digital Backpropagation. This link is 90x80km with dual polarization and NL, dispersion and attenuation.
My results match up with theirs.

After that, started to make some optimization with backpropagation through the SSFM. Showed two use cases: optimizing a pulse shaper for finding a sech^2 pulse shape (soliton propagation) and optimized an FIR filter for chromatic dispersion compensation.

### Discussion in the meeting

Two book recommendations:

- Optical Communication from a Fourier Perspective by Pelle Jeppsen (Chapter 12 on SSFM)
- [Robust Optical Transmission Systems](https://pure.tue.nl/ws/files/2962795/200810445.pdf) by Dirk van den Borne

Fixed a transmission scenario for future considerations:

| Baud rate              | 150 GBd                 |
| ---------------------- | ----------------------- |
| Modulation format      | 64-QAM                  |
| Link length            | 4 spans of 100 km       |
| Samples per symbol     | 8 or 16                 |
| Benchmark equalization | digital backpropagation |

### What to do next

1. Perform optimization of FIR filters both at TX and RX (→ stay linear to see if optimization yields any improvement)
2. Implement more detailed coherent receiver: bandwidth limitation etc.
3. Think about different architectures of nonlinear pulse shaping.





[Craft whiteboard](https://docs.craft.do/whiteboard/7809ee0e-543b-56f6-ca27-3fb4416dd113/7c613f53-23a4-4c25-9dcd-87a9fe51818a/0AC419E7-EFCB-4A70-BF7A-E1B27C60A229)

# 26/09/2024 Supervisor Meeting

### **Last time**

- Rehearsal of my team meeting presentation
- Putting the goal of my PhD into clear words



### **Progress**

- I held the presentation, for me everything seams to be well defined
- The nonlinear fiber channel is working, does it behave as expected?
    - See different orders of magnitude of gamma
    - What SNR-values should the V-curve dip at?
    - Considering only one channel 





# 11/09/2024 Supervisor Meeting

Rehearsal of my group meeting presentation

# 29/08/2024 Supervisor Meeting

### Prepare for this meeting

- A summary of the problem setting of my PhD, current ideas for handling the problem, the ideas that I will use to try and solve the problem 

    This is so Darko and I are aligned on our expectations



### Meeting Notes

- Regarding the 'PhD Topic' slide:
    - This is very high level, go to a more detailed level and '*make the story clear*'
    - ~4 slides on 
        - (linear) zero ISI criterion. What is the condition? How can it be achieved in the AWGN case?
        - How does the criterion translate into NL channels? → this is the goal, hard (impossible?) to find analytic solution, therefore we try machine learning
        - What happens if I invert the channel (BP)? What are the prerequisites?
        - Present Søren's paper: methods, what will I do similarly?
        1. The transmission system's transfer function includes influences from all the concatenated components. H(f) = H_rrc * H_ADC * ... * H_rrc
        2. This total transfer function has to fullfill this criterion: XXX, so that the transmission can be this way: XXX (very good transmission)
        3. What are the ideas that we have right now, in order to make this possible for a nonlinear channel?
- Verifying the NL fiber channel:
    - Turn the nonlinearity off ($\gamma=0$) and consider dispersion only
        - Dispersion can be completely inverted at the recevier → **DO THIS**
        - If this is done, the channel should behave like the AWGN channel in terms of SER vs. SNR
- How can I invert the entire channel?

# 01/08/2024 Supervisor Meeting

### In general

- [ ] In future supervisor meetings, make the first slide a summary of what was the status in the meeting before.
- [ ] Always when making a presentation and when making graphs, be very precise with labeling and include all the necessary information to understand the graphs.
- [ ] Make graphs/schematics using MS Visio or Inkscape



### To Do

- [x] Make sure the AWGN BER vs. SRN graphs overlap exactly.
- [x] Read through chapter 5 of Knud Larsen's DTU course 'Digital Communication' → how is noise generated digitally? Has something to do with $1/\sigma^2$ and scaling with $T_S$ (the sampling time)
- [x] Where is the SNR calculated? Before or after the Receiver filter????



### Agreement

- [x] Meet with Darko as soon as the AWGN channel is done 



### Follow-up

- [ ] Now that the AWGN is done, get some traction in the NL fiber SSFM business
- [ ] Agrawal Fiber Optic Comm Systems: master chapters 1 and 2
- [ ] Impairments: 1. Nonlinearity, 2. Dispersion, 3. ASE noise from the amplifiers

# 31/07/2024 Supervisor Meeting

To prepare:

- Read through the two papers:
    - (Capacity limits of optical fibers)
    - Compensation of Dispersion with Digital BP

# 03/07/2024 Supervisor Meeting

Go back and master the AWGN channel before continuing with the optical fiber



# 20/06/2024 Supervisor Meeting

### What to do next

- Do **not** implement QAM signaling
- Implement upsampler
    - 4 or 8 or 16 samples per symbol
- Implement the pulse shaping
    - Root raised cosine filters
    - This will introduce a delay → synchronize signals at TX and RX
- Implement the nonlinear fiber channel
    - Using the split step Fourier method ← using the implementations from Dimos, PyNLO, more info in *Agrawal - Nonlinear Fiber Optics*, chapter 2.4
    - Verify the correct implementation by setting beta2 to zero, setting gamma to zero and comparing to the respective analytical solution

[Craft whiteboard](https://docs.craft.do/whiteboard/7809ee0e-543b-56f6-ca27-3fb4416dd113/7c613f53-23a4-4c25-9dcd-87a9fe51818a/78E072FB-97B4-4E0E-B5FD-D11EE46D1D17)



### What to read next

- Ip, Kahn 2008: they have some stuff on the Split Step Method and NL + dispersion compensation
- More from Joseph Kahn (Stanford): his group works on NL compensation
- What is the Nonlinear Fourier Transform?

### New ideas

- The pulse shapers now are considered to be FIR filters (linear).
In order to find waveforms that are robust to the NL channel, the pulse shapers also have to become nonlinear (and more complex)

# 06/06/2024 Supervisor Meeting

### Top 3 takeaways

- Read Chapter 8 of *Proakis - Communication Systems Engineering* (2nd edition), in particular 8.-8.4 to **understand the AWGN channel**.
Chapter 7 might also be interesting.
- **Understand the Nonlinear Schrödinger Equation**. Use *Agrawal - Fiber Optic Communication Systems*, Chapter 2 (Optical Fibers) to learn about the effects happening in fibers.
- The goal for my PhD (for now) is to **take the idea of transmitting through linear (AWGN) channels without ISI to the nonlinear channel**.
The criterion for transmitting without ISI is that the impulse response of the tx-filter, channel and rx-filter grouped together should be like a sinc (zero at the sampling points, **Nyquist criterion**).

![image.png](Assets/Meeting%20Notes.assets/image%20(2).png)



### Other

- Focus more on the overall goal, less on details. There will be many things that I don't understand. But to advance in the PhD, some things have to be understood along the way.
Think first about the big picture and what it takes to get there. Don't forget to advance in small steps in the right direction.
- Ideally, we would place some component behind the channel/we would such an RX filter that the nonlinearity of the channel would be inverted completely.
- Simulation:
    - Trust Søren and his simulation regarding bandwidth, SNR etc.
    - Symbol rate should be 120 GBd
    - Pulse shape should be RRC
    - Constellations: 4-8-16 PAM
- When **not** taking into account nonlinear effects, the **symbol error rate (SER)** decreases with increasing **signal to noise ratio (SNR)** (blue line). Because at higher SNR we might excite nonlinear effects due to increased intensity, the SER might actually start going up after a certain threshold.

![image.png](Assets/Meeting%20Notes.assets/image%20(3).png)



# 27/05/2024 Meeting with Søren

### Questions

- Can you share what tools you use
    - Python + Libraries
    - PyTorch for optimization?
    - IDE maybe
    - Some computer scientist tips for better code?
- Can you explain what individual parts make up the communication system?
- Can you talk about the end-to-end optimization
    - Autograd?
    - Certain optimizer? Adam?
    - What problems might hinder convergence?
    - Some remarks maybe about time domain Neural Networks?
- What did you do about the nonlinear channel?
    - What effects are you considering?
    - What do you plan to do further?

### Notes

- Should I consider the carrier frequency or calculate everything in the baseband
- Opticom repository for implementation of comm systems using numpy
- What describes the theoretical limit? And for which channels?
- **Normalize** the filters after each optimization step so that they still represent a physical system that makes sense
- Gradient norm clipping, set upper limit
- Loss function: mean square error
- FIR filter (conv1d) is it differentiable?
- Upsampling why insert 0s?
- Wiener Hammerstein Channel model is a general nonlinear channel model





ctrl + click in VSCode to inspect functions

ctrl + p to search files

ctrl + shift + p to search commands

ctrl + p: tpye # to search methods classes whatever

# 23/05/2024 Supervisor Meeting

### Questions

- How can I find out if a publication/journal is serious? What metrics are important? H-index
- Which nonlinear effects to we study in the optical fiber channel? What are their effects?
    - SPM
    - XPM → only plays a role in WDM transmission
    - Brillouin scattering (skip)
    - Raman scattering (skip)

### Answers

- Multitask: do not only read but try to do some practical work at the same time
- *Automatic differentiation*
- NLSE might be explained in *Fiber Optic Communication Systems* by *Agrawal*



### ToDo

- [x] Talk to Søren to get his code, some knowledge about end to end optimization
- [ ] Same as above but with Sergio
- [ ] Start building a communications system simulation
  - [ ] Simple model first: AWGN, nonlinear fiber can be substituted later
  - [ ] Calibrate the simulation by comparing it to the theoretical limits
- [ ] Prepare a ~4-6 slide presentation in future supervisor meetings in order to structure the process more
  - [ ] Ask Dimos for his last presentation because he does them very nicely
- [ ] Ask Dimos about the NLSE, since he just implemented it


