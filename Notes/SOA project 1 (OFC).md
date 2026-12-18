# SOA project 1 (OFC)

Links to [Surrogate models](Surrogate%20models.md)

# Lab Journal

egkTwYWBGb'7f

### ToDo

- [ ] Look up BER vs. OSNR values, make sure they more or less match my setup



+ ### Wednesday / Thursday TODO
  - [x] Calibration
P SOA in: 23.6 dB
P SOA out: 23.9 dB
P PD RX: 20.7 dB
  - [x] Record gain curve
  - [x] Record validation data
  - [x] Record training data
  - [x] Record system without SOA → also record the electrical through
  - [x] Optical spectra before and after SOA
+ ### Jupyter notebooks

    `LAB_waveform_collection.ipynb`

        contains:

        - inspect range of possible P_SOA_in and P_RX values
        - collection of validation dataset

    `LAB_BER_counting.ipynb`

        contains:

        - BER evaluation based on validation dataset

    `OFC_submission.ipynb`

        contains:

        - power calibration documentation
        - SOA gain curve
+ ### Data collection ToDo list
  - [x] Parameter ranges:
    - [x] I_injection_mA = [300, 700]
    - [x] P_SOA_in = [ -15, 5 ]
  - [x] Training data
    - [x] randomized signals
    - [x] sweep P_SOA_in
    - [x] sweep I_inj

        → as much data as possible

        record [ **signal_tx**, **signal_rx**, **P_SOA_in**, **I_inj** ]

  - [x] Validation data
    - [x] Three different rrc roll off factors
    - [x] Three different injection currents
    - [x] PAM2 + PAM4
→ PAM2 mostly goes to zero errors
    - [x] sweep the input power
    - [x] record [ **signal_tx**, **symbols_tx**, **signal_rx (not averaged)**, **I_inj**, **P_RX**, **P_SOA_in** ]
→ only generate one set of tx symbols for PAM2 and one for PAM4
  - [x] Reference data without the SOA:
    - [x] Send RRC shaped transmission signals
    - [x] Sweep [ P_RX, rrc_alpha, PAM2/PAM4 ]
    - [x] record [ **tx_signal**, **tx_symbols**, **rx_signal, P_RX** ] 

        To be used for noise power calibration

  - [x] Always record
    - [x] **measured** P_RX power
    - [x] **measured** P_SOA_in power
    - [x] I_inj
  - [x] Gain curve of the SOA
  - [x] PRBS???
+ ### Calibration workflow

    Goal: be able to measure absolute optical power before and after the SOA. I am not interested in the power of the entire optical spectrum. I really only need the power of the carrier. In order to use the OSA for power measurements, I need to know the difference between the power at the carrier wavelength, which I am measuring using the OSA, and the actual optical power that enters the SOA, which includes the noise left and right of the carrier.



+ ### Thursday 01.10.2026

    Started to use PAM-4 instead of PAM-2 only today at 18h50! All training data that was recorded before was generated using PAM-2 (concerns RRC and SQR waveforms). 

    Final experimental setup with the measurement points at which I recorded the spectra:

![image.png](Assets/SOA%20project%201%20(OFC).assets/image.png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image.png)

+ ### Wednesday 30.09.2026

    Implemented an FFE filter:

![image.png](Assets/SOA%20project%201%20(OFC).assets/image.png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/Image%20(2).png)

    The range that I have 

![2.png](2.png)

    New VOA2:

![image.png](Assets/SOA%20project%201%20(OFC).assets/Image%20(3).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/Image%20(4).png)

    Old VOA2:

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(5).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(6).png)

+ ### Monday 28.09.2026
    - Calibration of SOA input power: 23.84 dB
    - Calibration of PF input power: 20.65 dB
    - Pumping the EDFA with 100mA on each laser diode, I can reach an SOA input power of up to 9.3 dBm (having the SOA injection current set to 700mA)
    - In the below images, gain refers to the difference between the SOA input and the received power on the photodiode. The attenuation on VOA2 was set to it's minimum value. Say I want the lower end of the P_SOA_in range to be -10dBm, then I need to set the RX power to max. -12 dBm for I=200mA and to max. -7.5 dBm for the case of 300mA. If I decide that the lower range end of the P_SOA_in range should be -5dBm, then I can use a P_RX of -8 dBm and -4 dBm respectively.
    - The decision is to go to 300 mA as the lower end of the injection current range. The received signal power will be set to -5 dBm.

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(7).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(8).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(9).png)

+ ### Friday 25.09.2026

    Today I am troubled because measuring SER twice with identically set conditions gives me two very different results.

    The below plot shows two runs with the same MZM bias voltage of 4.7V. Results vary by almost an order of magnitude. On the left side of the plot, the number of errors made is on the order of 50.000, on the very right at least 2.000. 

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(10).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(11).png)

    - Interpolation is fucked up. When I set align_corners=True, the eye diagrams look wicked, but in a time domain plot it's actually fine. If I set the option to false, the signal is shifted but looks fine in the eye diagram.
+ ### Thursday 24.09.2026

    Tried to find the right biasing point for the MZM. This is for an RX power of -1 dBm on the PD and 4 dB of attenuation on VOA1 (i.e. -4.1 dBm). PAM2 @ 32 GBd, RRC alpha = 0.1

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(12).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(13).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(14).png)

+ ### Wednesday 23.09.2026

    I ran a sweep of injection current and SOA input power, in order to obtain the gain curves. I am doing this with two different approaches:

    1. I measure optical power by taking a reading from the OSA and integrating all values that lie inside of a 12.5 GHz bandwidth around the center wavelength of 1544.8 nm.
The entire setup is the following: Laser → pol. ctrl. → EDFA → VOA → 20 dB coupler → pol. ctrl. → SOA → 20 dB coupler
The outputs of the 20 dB couplers are connected to the OSA through the 2x2 switch.
A sweep of 60 operating points took 7min30s.
    2. Same setup as above, the outputs of the 20 dB coupler are connected to the 2x2 switch, which then is connected to an OBPF which feeds into port 1 of the power meter.
I measured the difference in power between the 20dB coupler output C and connecting the same cable to the one feeding the SOA (and the one that comes out of the SOA). At the input, we have a power difference of 19.1 dB and at the output 20.5.
A sweep of 60 operating points took 1m37s.

Results look fine in both cases. Using the powermeter is much faster. Having the OBPF in the common path seems to make sense, even when collecting waveforms.

![output.png](output.png)

Measured the 20 dB couplers. To arrive at the SOA input power, I have to add 19.2 dB to the reading of the power meter. For the power received by the photodiode, add 19.6 dB.

+ ### Tuesday 22.09.2026

    Recorded the following spectra at I_inj=500mA:

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(15).png)

![Untitl54ed.png](Untitl54ed.png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(16).png)

    - At a a center wavelength of 1544.8nm, a bandwidth of 12.5 GHz is equivalent to 0.1nm.
    - It seems like the output power reading on the EDFA refers to a spectral width of more than 200nm. I measured the EDFA output over that width using the OSA and was able to read a similarly big value as on the EDFA display. Limiting the bandwidth over which I integrate the power to 0.1 nm, I get a reading of 2.9 dBm (EDFA says 13.7).
    - The port C of coupler I reads -38.4 dBm. Connecting the same patch cord to the input of the SOA reads -19 dBm. ∆ = 19.4 dBm
The same analysis for coupler II yields -21.6 dBm and -0.9 dBm. ∆ = 20.7 dBm
+ ### Friday 18.09.2026

    Calibration procedure

>     #### 2x2 optical coupler
>
>     The two output ports *through* and *cross* show no difference in output power when connected to the *master* input. The same goes for the *slave* input. I read the same power output no matter whether the input signal is connected to *master* or *slave*. I can safely consider the entire device symmetric.
>
>     #### Patch cords
>
>     The fiber that I use to connect the 20 dB coupler I to the switch adds 0.6 dB losses. The fiber that connects the 20 dB coupler II to the switch adds 0.25 dB loss.

    In the below image, from left to right we see: P_in, P_out, gain, all plotted against attenuation. Different colors are multiple sweeps with different or the same current. In the bottom left, we see that although we increase attenuation, the input power does not decrease linearly. I guess this is due to the out of band noise becoming relatively large compared to the signal. The top graphs were taken with a better signal to noise ratio.

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(17).png)

    I still struggle to make sense out of how to measure signal powers. In my mind there is no one sensible definition, since we always have some amount of noise that is also being integrated. Maybe 

+ ### Thursday 17.09.2026

    Recorded the curves of the VOA attenuation

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(18).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(19).png)

+ ### Wednesday 16.09.2026

    Looked at the optical spectrum at different points in the optical path.

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(20).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(21).png)

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(22).png)

+ ### Tuesday 15.09.2026
    - `import pyvisa
rm = pyvisa.ResourceManager()
print( rm.list_resources() )`

        This lists all connected devices that can be talked to using visa

    - Details about the sensors in the optical powermeter

![image.png](Assets/SOA%20project%201%20(OFC).assets/image%20(23).png)

    - The output D of the power splitter that is at the output of the VOA I is 21 dB higher than the output of port C
    - The output D of the other power splitter is 20.5 dB higher than output C
+ ### Monday 14.09.2026

    Connecting the SOA:

    

    

+ ### Friday 11.09.2026

    Studied the Keysight AWG User Guide in order to learn how to upload waveforms. There is an overview in section 6.21.2

    Also used Claude to give me some summary:

>     What is a segment?
>
>         A segment is a defined block of consecutive waveform samples stored in the AWG's memory (internal or extended) that is treated as a single playable unit and can be looped a set number of times or run continuously. Its length must be a multiple of the granularity for the active DAC/channel mode and meet a minimum-length requirement, and it can either be played standalone in Arbitrary mode or referenced as an entry within a sequence.
>
>     + ### Procedure for uploading and playing a waveform over VISA/SCPI on the M8195A
>
>         This is the exact sequence the manual specifies in **Section 6.21.2 "Arbitrary Waveform Generation"** (Chapter 6, "General Programming" → ":TRACe Subsystem"), supplemented with the setup commands and the "last command" rule from **Section 6.4 "Programming Recommendations"**.
>
>         #### Step 1 — Reset to a known state

```other
*RST$
>         Source: **Section 6.4 Programming Recommendations** (p.172) — recommends starting every program from `*RST`.
>
>         #### Step 2 — Configure instrument mode, memory sample rate divider, and channel memory source

```other
:INST:DACM SINGle              ' or DUAL / FOUR / MARKer / DCMarker / DCDuplicate
:INST:MEM:EXT:RDIV DIV1        ' only relevant if using extended memory
:TRAC1:MMOD INT                ' or EXT, per channel$
>         Sources: **Section 6.11.5 `:INSTrument:DACMode`** (p.211), **Section 6.11.6 `:INSTrument:MEMory:EXTended:RDIVider`** (p.212), and **Section 6.21.3 `TRACe[1|2|3|4]:MMODe`** (p.254). This is step 1 of the procedure in Section 6.21.2, which says to "Set Instrument Mode (number of channels), Memory Sample Rate Divider, and memory usage of the channels (Internal/Extended)" first.
>
>         #### Step 3 — Set the sample rate (optional but typical)

```other
:FREQ:RAST 64e9$
>         Source: **Section 6.14.1 `[:SOURce]:FREQuency:RASTer`** (p.230).
>
>         #### Step 4 — Define a waveform segment

```other
:TRAC1:DEF 1,1280,0$
>         Allocates segment id 1, length 1280 samples, initialized to 0. Length must respect the granularity/minimum-length rules discussed earlier.
>
>         Source: **Section 6.21.4 `:TRACe[1|2|3|4]:DEFine`** (p.255) — step 2 of the Section 6.21.2 procedure.
>
>         #### Step 5 — Load the waveform data into the segment

```other
:TRAC1:DATA 1,0,#<block data>$
>         `<segment_id>,<offset>,<block|numeric_values>` — offset is in samples from the start of the segment (binary block format is recommended for speed, per Section 6.4).
>
>         Source: **Section 6.21.8 `:TRACe[1|2|3|4]:DATA`** (p.257) — step 3 of the Section 6.21.2 procedure. Data format itself (8‑bit signed samples, with/without interleaved marker bits) is defined in **Section 6.21.1 "Waveform Data Format"** (p.253).
>
>         #### Step 6 — Select the segment to play (only needed if multiple segments exist)

```other
:TRAC1:SEL 1$
>         Source: **Section 6.21.20 `:TRACe[1|2|3|4]:SELect`** (p.271).
>
>         #### Step 7 — Set the generation mode

```other
:FUNC:MODE ARB$
>         Selects Arbitrary (vs. Sequence/Scenario) mode for extended-memory channels; internal-memory channels are always arbitrary.
>
>         Source: **Section 6.17 `[:SOURce]:FUNCtion:MODE`** (p.238).
>
>         #### Step 8 — Enable the output channel

```other
:OUTP1 ON$
>         Source: **Section 6.13.1 `:OUTPut[1|2|3|4][:STATe]`** (p.221).
>
>         #### Step 9 — Start signal generation

```other
:INIT:IMM$
>         Source: **Section 6.8.7 `:INITiate:IMMediate[1|2|3|4]`** (p.198). Section 6.4 explicitly recommends sending this as the **last** command in the program so intermediate stop/restarts are avoided.
>
>         #### Full example sequence (per Section 6.4's own template, extended with the trace steps)

```other
*RST
:INST:DACM SINGle
:TRAC1:MMOD INT
:TRAC1:DEF 1,1280,0
:TRAC1:DATA 1,0,#<binary block>
:FUNC:MODE ARB
:OUTP1 ON
:INIT:IMM$
>         #### Related/optional commands referenced nearby
>
>         - **Section 6.21.16 `:TRACe[1|2|3|4]:CATalog?`** (p.269) — query the length of a waveform already loaded, mentioned as a follow-up utility in 6.21.2.
>         - **Section 6.21.14/6.21.15 `:TRACe[1|2|3|4]:DELete` / `:DELete:ALL`** (p.268–269) — remove a waveform from memory.
>         - **Section 6.8.1 `:ABORt[1|2|3|4]`** (p.194) — stop signal generation (needed before re-writing/reading trace data, since "reading is only possible when signal generation is stopped").
>         - **Section 6.6.5/6.6.6 `*OPC`/`*OPC?`** (p.180–181) — synchronize/confirm command completion if needed.
>         - **Section 7.2 "Remote Programming Examples"** (p.275) — points to ready-made C++/C#/VB/MATLAB VISA examples in `C:\Program Files (x86)\Keysight\M8195\Examples` that implement exactly this write-a-sine-wave-and-start-generation flow.

    The format of the samples that are uploaded to the AWG memory is **8-bit signed integer**. The values can therefor range from -128 to 127

    The mode selector in the output tab of the AWG GUI (options single, four channel, dual channel etc.) only affects the number of samples that can be loaded into the internal memory. For four channel, the limit is 2^18, and if I use half the number of channels, this number doubles.

    Calculated SERs for the first time, I see that the second half of my rx signal is just zeros. Wait actually I was just not waiting long enough between the AWG waveform upload and the readout from the DSO. Now I get zero BER. Still get 0.5 for the optical path. I can tell that the signals are not at all aligned. Might also be due to biasing of the MZM though.

    I could upload a very short waveform to the AWG (like 1024 samples) to be able to inspect the alignment problem visually. Also some eye diagrams might be cool to look at.

+ ### Thursday 10.09.2026

    I have the same problem I had in spring: I need to set the memory mode of the AWG channels to extended in order to upload something from within python, but I can only do that if I set the sample rate divider to 2 or 4, which I don't want to. 

        +  



+ ### To discuss

    #### Alan

    Why the Connelly paper?

    #### Darko & Francesco

    - Do we include DOIs in the references?
    - Is there any reviewer who works on SOAs?
Should I cite them?
    - Which reference can I use to say that SOAs are energy efficient, cheap, integratable on chip?
    - Do I need to explain the term black box model?
    - Can I epxress MSE in %?
    - The term batches in context of the dataset



+ ### Monday 19.10. - writing
    1. Write introduction
        1. Read Darkos comments on the old introduction
        2. Read Francescos comments on the old introduction
        3. Go through the references, write down what we take out from them
            1. **Sobhanan - Semiconductor optical amplifiers: recent advances and applications**
Advantages of SOAs?
            2. **Saleh - Modeling of nonlinearity in semiconductor optical amplifiers**

*The nonlinear penalty can be assessed when considering the following SOA parameters: linewidth enhancement factor, carrier lifetime and saturation power as introduced in [2]* - from: Parameter Estimation of Semi-Conductor Optical Amplifier Booster based on Digital

            1. **Hafermann - Realistic Models of Nonlinear Transmission Penalties of Semiconductor Optical Amplifiers**
Introduces the *effective Agrawal model*, whose parameters depend on the amplifier working point
*The Agrawal model matches the gain curve at the 3dB compression point (by arbitrary choice) but with only two parameters does not provide a global approximation.*
            2. **Moustakas - Data Driven Simulation of Semiconductor Optical Amplifiers by Means of bi-LSTM and Transformer Machine Learning Models**
Black-box **time domain modelling** of SOA
            3. **Alan Yuan - Experimental Data-driven Forward and Inverse SOA WDM Gain  and SNR Modelling using Gaussian Process Regression**
Forward and inverse modelling of (channel gains, SNRs) ←→ ( injection current, temperature, input powers)
Operating conditions modelling 
            4. **Agrawal - Self-phase modulation and spectral broadening of optical pulses in semiconductor laser amplifiers**
Derives the lumped model originally from a travelling wave description (see [1], page 574)
            5. **Saghiran - Artificial neural networks-driven modeling of semiconductor optical amplifiers**
ANN based estimation of SOA physical parameters from: [P_in, I_inj, 10x output gain]
                + Figure 1

![image.png](SOA%20project%201%20(OFC).assets/image%20(24).png)

            8. **Maharry - Integrated SOAs enable energy-efficient intra-data center coherent links**
SOAs are attractive for intra-datacenter transmission
        4. Summary
            - 2, 6 are fundamental for analytic description of signal degradation effects
            - 5 and 7 are data driven methods for simulation of systems that have SOAs
            - 4 models an SOA in the time domain using black-box models

            

            **Introduction**

            + **Motivation**
                - In recent years, growing demand for cloud based services, e.g. large language model inference, has driven the construction of ever larger datacenters and with that the need for short reach, high bandwidth data transmission inside.
                - Optical IM/DD links are a key enabler for this
                - For further scalability, high degree of integration is beneficial.
                - SOAs have these advantages:
low device cost, footprint, power consumption
                - And therefore
can potentially be integrated on PICs alongside optical sources and modulators.
                - However, SOAs introduce signal dependent nonlinear distortions
that have to be taken into account in the link design
                - End-to-end optimization, in which all free parameters of the transmission system are optimized globally in order to maximise QOT
has been shown to increase signal quality and power consumption (ref Sergio?)
*simultaneous optim. of TX and RX* 
                - Fast, differentiable models make E2E learning feasible (*Geometric Constellation Shaping for Fiber-Optic Channels via End-to-End Learning* → compares BP with gradient free methods)
Oder: while there are methods for E2E optim. that do not require differentiable models, differentiability has been shown to greatly speed up convergence.
                - Hence the need for diff'able SOA models
            + **State of the art**

                System level modelling

                - Multiple works have shown the feasibility of data driven SOA modelling for predictions that are relevant on a system level
                - In [5], experimentally obtained data is used to build
1. forward ML-SOA models that predict SNR and gain of multiple WDM channels, and
2. inverse ML-SOA models that predict the required input powers needed for targeted channel SNRs
                - In [7], ANNs are used to extract the physical parameters of an SOA from simulated spectra

                Time domain modelling

                - Source [4] builds black box time domain models (LSTM, transformer) from experimentally obtained data
                - On the analytical side …
                - Source [6] derives a lumped model from the travelling wave description
                - Source [2] describes a model that is suitable for time domain simulation of the nonlinear distortions, which uses four parameters and also is differentiable, generally know as the Agrawal model
                - Source [3] suggests that these four parameters change as the operating point (defined by SOA input power and injection current) changes
                - In this work, we propose a hybrid approach that makes use of the Agrawal model while a small FFNN interpolates it's parameters over the space of operating points
                - We use experimentally obtained input/output signals to fit the NNs weights and show that this gray box model achieves higher modelling accuracy than standard Agrawal model. We benchmark against state of the art black box models.

        

        

        1. Add all references
        2. Write the introduction in bullet points
        3. Write
    2. Revise the figures
        1. Make the lumped Agrawal model figure
        2. Make the lumped Agrawal model figure with a hypernetwork
    3. Rewrite results
    4. Add missing information
        1. Why do the Agrawal models use that many parameters?
        2. Why do we need the FIR+MZM construction?
        3. Differential equation (do we actually need it in the paper?)
    5. Write conclusion
    6. Choose title
    7. Write abstract
+ ### Introduction
+ ### Student paper award winners

[In-Network Analog AllReduce for ML with Programmable Integrated Photonics](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11524609)

[Silicon-Organic Hybrid (SOH) Mach-Zehnder Modulator (MZM) for Single-Carrier IMDD Line Rates of 500 Gbit/s and Beyond](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11046794)

+ ### Submission track

[Committee | OFC](https://www.ofcconference.org/about/committee/)

[Topic Categories | OFC](https://www.ofcconference.org/submit-a-paper/topic-categories/#D2)

    #### S-Track: Subsystems and Systems

    Papers featuring transceiver innovations or with back-to-back demonstrations should go to S2.

        **S2: Subsystems for Transmission**

        Particular topics of interest include:

        - ...
        - Machine Learning for Subsystem Modeling, Impairment Mitigation and Performance Monitoring
        - ...

    There is an option to select an 'optional second' category!

+ ### Writing

    #### Questions

    - Do I need to add all the device details, like EDFA gain, PD bandwidth etc?
AWG bandwidth, DSO bandwidth,
    - What do I call the aux-parameters?
Conditioning, aux, etc.

    #### Introduction

    Hat Alan schon geschrieben.

    Motivation, warum differentiable, warum 

    #### Experimental setup

![Image.png](SOA%20project%201%20(OFC).assets/Image%20(2).png)

    A laser emits at 1544.8 nm. It feeds into the Mach-Zehnder modulator (MZM). The modulator is driven with an electrical signal that is generated by the arbitrary waveform generator (AWG) and amplified by an electrical RF amplifier (not shown here) to a peak-to-peak voltage of 3.5V. To operate the MZM at the quadrature point, a constant biasing voltage of 5.2 V is applied. The modulated signal is first amplified by an erbium doped fiber amplifier (EDFA) with a constant gain of 18 (?) dB, before being attenuated by a variable optical attenuator (VOA), in order to obtain a wide tunable range of optical SOA input powers. An optical band pass filter (OBPF) is installed to limit the amount of amplified spontaneous emission (ASE) noise that enters the SOA. The injection current to the SOA is controlled by a laser driver, which also holds the device temperature constant at 26°C. After amplification, another VOA controls the optical power that is received by the photodiode to be 0 dBm. In order to achieve high optical signal to noise ratio, another OBPF filters ASE stemming from the SOA. The optical signal is then received by the photodiode and the resulting photocurrent is recorded on a digital sampling oscilloscope.

    #### Dataset collection

    The dataset is obtained in the following way. First, one of two types of waveforms is sampled. The first waveform type is generated by randomly sampling 1024 PAM-4 symbols at 32GBd, upsampling them to 2 samples per symbol and then convolving with a 15 tap root raised cosine pulse shaper, where the roll-off factor is randomized in the range [0.1, 0.5]. The other waveform type is random noise, sampled at 64 GSa/s and then low pass filtered with a Nth order Gaussian lowpass filter with a bandwidth of XX GHz. The thus generated input signal is uploaded to the AWG (64 GSa/S) and passes through the experimental setup described above. The operating condition of the SOA is randomly selected by sampling the optical power that enters the SOA an the SOA's injection current in the intervals [-15, 5] dBm and [300, 700] mA, respectively. These auxiliary parameters are recorded as part of the dataset. Since this dataset captures the deterministic nonlinear distortion of the SOA, we average every recorded signal 20 times to suppress the influence of thermal and ASE noise. The sampling oscilloscope samples the photocurrent at 256 GSa/s.

    In post processing, the input signals are upsampled by a factor of four in order to match the DSO sampling rate. Next, the output signals are aligned to their corresponding input signal by maximising cross correlation. Then, all traces are divided into training sequences of length 256. The final dataset contains more than 550,000 datapoints, each constisting of an input and an output sequence of length 256 samples each, as well as the corresponding operating point defined by (P_\text{SOA, in}, I_\text{inj}).

    #### Modelling methods

    #### Results

    #### Conclusion









### Figures

1. Experimental setup

![image.png](SOA%20project%201%20(OFC).assets/image%20(25).png)

2. Waveforms from the dataset, spectra
3. NMSE vs. N_datapoints_train



### Sources

[1] [Semiconductor optical amplifiers (SOAs)](../Knowledge/Semiconductor%20optical%20amplifiers%20%28SOAs%29.md)

+ ### Notes

    input_signal_generator.sample() → input_signals, aux_param 8← signal type [0, 1, 2]

    Seb will be gone until end of August

    ICT Japan Ruben

    For OFC: think of figures first

        - experimental setup → horizontal
        - How many figures are allowed?
        - Set up a latex draft
+ ### Experiment at DTU

![Image.png](SOA%20project%201%20(OFC).assets/Image%20(3).png)

    Necessary lab equipment:

  - [x] AWG
  - [x] Laser source
  - [x] DSO
  - [x] Photodiode (50 GHz)
  - [ ] Power supplies
  - [x] SOA
  - [ ] MZM
ID 797, 934, 719
→ booked 719, concerned whether good enough for 50GBd
  - [x] EDFA
  - [ ] 2x VOA
→ booked, one of them was used recently by Dimos, does he plan to exetend?
IDs 571, 792. N571 comes with the coherent rack????
  - [ ] Temperature controller for the SOA





+ ### OFC submission

    #### Content

    We use experimentally obtained data: sweep of SOA optical input power and SOA injection current. We want to compare different gray box and black box models in terms of accuracy vs. the amount of training data. We also evaluate their capability to predict the BER of the transmission system.

    The models: [ differentiable gain ODE, lumped hypernet Agrawal, ANN, CNN, RNN, reservoir ]

    Maybe some neural operator?

    #### Timeline

  - [ ] Brief literature review: SOA modelling from experimental data
  - [ ] Make lumped Agrawal model work, describe exhaustively
  - [ ] Make differentiable ODE model work, describe exhaustively
  - [ ] Make ANN model work, describe exhaustively
  - [ ] Make CNN model work, describe exhaustively
  - [ ] Make RNN model work, describe exhaustively
  - [ ] Make RC model work, describe exhaustively
  - [ ] Make figures:
    - [ ] Experimental setup
    - [ ] Make BER vs. $P_\text{SOA, in}$ figure
    - [ ] Make Validation NMSE vs. N° training samples figure.
  - [ ] Write
    - [ ] Introduction

        

    #### ToDos

  - [ ] Literature review
    - [ ] Other publications for data driven modelling of SOAs (maybe amplifiers in general)
  - [ ] Build this workflow, first for numerically generated data, then for lab traces:
    - [ ] Train all the models on numerical data, with multiple operating points $P_\text{SOA, in}$
    - [ ] Sweep the amount of training data, train each model ten times, get validation accuracy for each one as function of training data amount
    - [ ] Try with and without square pulses, for those square pulses with and without applying lowpass filter
    - [ ] Performance metric: do the errors correlate to the input signal?
+ ### 06.07.2026 Requirements for data acquisition

    #### Current structure of Alan's data

    One set of transmitter data: [ **bits**, **samples**, **symbols**, **f_sample**, **pulse shape** ]

    One .csv file for every pair [ **P_in_opt**, **RX_samples** ]

    

    #### My dataset structure

    dict: { **description**, **aux_names**, **timestamp**, **extra_info**, **signals_in**, **signals_out**, **aux_params** }

    

    #### Desired structure

    - string **description**: contains a written description of the numerical / experimental setup that was used to generate the data
    - tuple **aux_names**: tuple of strings that describe what the aux_params represent, in the same order as the aux_params → in this case: [ **P_SOA_in_dBm**, **I_injection**, **?** ] 
    - string **timestamp**: time of creation. Can be generated using helpers.get_timestamp()
    - tensor **signals_in**: tensor containing the aligned input signals, shape = [ N_datapoints, L_signal ]
    - tensor **symbols_in**: tensor containing the aligned input bits, shape = [ N_datapoints, L_signal/tx_sps ] 
    - tensor **signals_out**: tensor containing the aligned output signals, shape = [ N_datapoints, L_signal ]
    - tensor **aux_params**: tensor containing the auxiliary parameters, shape = [ N_datapoints, N_aux_params ]
    - dict **extra_info**:
        - symbol_rate
        - tx sampling rate
        - rx sampling rate
        - PAM format

    

    #### Supply to Alan

    - test_signal_generator
    - get_timestamp
    - How to obtain actual voltage from DSO
    - Example dataset from my RK45 loader

    

    ### Questions

    - Can we / should we store the data sorted by waveform type? (rrc, random, square)
→ store the RRC pulses together with the symbols, for later SER calculation
→ include / exclude square pulses, depending on whether they do or do not work well
    - Discuss the scaling of the output traces. Do we need mv? If we set the received optical power by using a VOA, does the scaling even change?
    - Alignment of the traces, averaging
    - Is the temperature of the SOA controlled and stable? → maybe add to `extra_info`

         

+ ### Meeting with Alan, Christophe, 26.06.2026
    - Alan presented the experimental set up that he used to gather some BER vs. P_SOA_in curves that he had shared. We then discussed how to adapt this set-up in order to collect meaningful data for surrogate training.
These changes are listed in the slide deck.
    - I shared my progress on using the RK45 SOA model as a source of training data, and how well the parameters converge to the same set after many random initialisation + training runs.
    - We agreed that I would take the torchdiffeq model and try to fit it to the training data
    - Alan will upload traces from the experiment to a shared OneDrive folder

    

+ ### Discussion on Wednesday, 13.05.2026

    Had an online meeting with Alan today, we discussed the current status of the project and the possible ways to proceed. Last time we talked, the SOA model was not valid in the operation region of interest.

    The Agrawal model has a limitation, which is that it is only valid (for a given parameter-set) in a small operating regime, defined by input power, see also the description and figures in [1]. For each operating point, the four parameters that are used in the Agrawal model have to be re-fitted. This lead us to consider using a neural network / hypernetwork for the parameter estimation, since it would allow to interpolate between measurement points. See the schematic below. The loss would be calculated between the recorded (target) and the predicted waveform, e.g. as MSE and the gradient would flow backwards through the Agrawal model and the hypernetwork.

![Image.png](SOA%20project%201%20(OFC).assets/Image%20(4).png)

    Alan said he has some experimental data from a coherent transmission experiment, but that it would be easy for him to get data for the IM/DD case. The setup would consist of **AWG → MZM → SOA → PD → el. amp → DSO**, so there would not be any unnecessary additional signal distortions, he also said the MZM would be operated directly from the AWG and in the linear region.

    He also showed some heatmaps that relate the operating point (optical output power) to the four SOA parameters. He obtained them by some fitting procedure, but was not very happy with the results since there are some divergences. Once the hypernetwork is trained, these heatmaps could easily be obtained and compared.
