# ECOC 2025 Submission

## Submission deadline 25/04

[Paper Submission - ECOC 2025](https://ecoc2025.org/paper-submission/)



+ ### Submission Guidelines
    - Comply fully with the official template.
    - Adhere to the rules of good scientific conduct.
    - #### In the title, are concise and avoid abbreviations and acronyms.
    - #### In the abstract, briefly identify the field, the novelty and relevance of the work (≤ 45 words).
    - #### In the introduction,
        - clearly state the research topic and its relevance to the community.
        - clearly state the state-of-the art.
            - Correctly identify the nearest prior state-of-the-art through citations.
            - Acknowledge the contributions of other groups to the state-of-the-art through citations.
            - Avoid unnecessary self-citations.
        - clearly state technical/scientific problem and communicate what is missing to solve it (some call it the “however” paragraph).
        - concisely state the novelty or what is solved/shown and give numbers whenever possible (some call it the “in this paper” statement or “claim of novelty”).
    - #### In the main text,
        - provide an original solution not previously published in or submitted to journals or other conferences.
        - clearly justify implementation choices in consideration of the application requirements.
        - provide sufficient details to enable the work to be reproduced by others, including a clear description of structure and principle in addition to the results.
        - include quantitative claims, and fair and unbiased comparisons to previous work.
        - include quantities with the relevant number of significant digits, units, and errors.
        - use the International System of Units (SI), symbols and abbreviations.
        - provide a comprehensive discussion of the results.
        - directly support the claimed novelty with the presented results and go beyond a simple iteration of previous work.
    - #### Use figures, which are
        - either single-column or double-column. Follow the examples in the template as a guideline.
        - clear and legible, even after printing in black and white (the use of a vector format is recommended).
        - self-explanatory and do not require a reference to the main text to be understood.
        - showing graphics or schematics of the investigated devices, setups or configurations.
        - correctly labelled on all axes with correct units where applicable.
    - Use tables, which are either single-column or double-column. Follow the examples in the template as a guideline.
    - #### In the conclusions, summarise the key ideas and the novelty, and support them by numbers.
    - #### In the reference section,
        - provide citations following the style in the examples given in the template.
        - give full reference details including all authors, title and full journal or conference name.
        - include a reasonable list of references to put your work into context.
+ ### Sørens Conference Paper Contents

    *End-to-End Learning of Pulse-Shaper and Receiver Filter in the Presence of Strong Intersymbol Interference*

    #### Notes

    I feel like the paper is missing the fixed RRC at TX+RX case as a reference. Every optimization result is compared to training only one of the filters.

    + **Introduction**

        Higher transmission rates are necessary for intra datacenter connects

        Due to technical impairments of physical components, strong ISI has to be expected and has to be handled with energy efficiency and low complexity.

        Pre distortion and post compensation can combat ISI. [Naming some references]

        *In this paper* we use e2e optimization to optimize the system for maximum SER while constraining the pulse shapers to FIRs.

        We do the optim by simulating the system using a machine learning framework.

        *We show, that* this is good for system performance (more specific, naming some actual system parameters)

    + **Simulation Framework**

        Describe the communication system components, DSP, reception, channel, parameters (and that everything is done using Pytorch)

        What is the goal and what parts are optimized to get there.

        Technical: optimization objective, loss calculation

        Some details on optimization procedure

        Training data is made up on the spot

    + **Results**

        Describe the improvement over fixed RRC

        Compare RX only, TX only and TX+RX optimization

        Show that optimized filters require less taps than RRCs

        Show how the zero ISI criterion is reached: flat spectral response of the combined filters

    + #### Conclusions

        It's only ten lines

        We have demonstrated

        *"The key enabler is automatic differentiation ..."*

    + #### 4th page

        Acknowledgements + References (8 refs)

    

+ #### ECOC Student Paper Award Winer 2024

    Shengpu Niu, Jakob Declercq - *All-Silicon Hybrid-integrated 128-GBd Analog Demultiplexing Optical Receiver*

    + **Notes**
    + **Introduction**

        More capacity is needed in data centers

        The challenges of further scaling capacity by using the current approaches are …

        Recent developments are …

        A cheap and attractive solution is offered by analog MUX/DEMUX, which works in the following way. However, existing implementations require heavy DSP, which is a problem.

        *This paper presents …* short description and results are teasered

    + **Demultiplexing Receiver Assembly and Experimental setup**

        Figure 1 shows the setup.

        Then follows an explanation of the experimental setup

    + **Measurement results**

        The following figures show this and that

        Quantitative description of the achieved results

    + **Conclusions** 

        Only 9 lines.

        We demonstrated … The device does this … This is cool because it solves that problem …

    **+ Acknowledgements, References** 

![Unbenannt.png](Unbenannt.png)

+ #### ECOC Student Paper Award Winer 2023

    Tomohiro Akazawa - *Transparent In-line Optical Power Monitor Integrated with MOS Optical Phase Shifter using InP/Si Hybrid Integration*

    + **Notes**
    + **Introduction**

        Programmable photonics offer promising applications. A programmable PIC works by (…), which is why accurate control of the phase shifters is so necessary. (indispensable) → and power monitoring is essential

        This is how we can monitor optical power in PICs today, however this is the major flaw with this technique. *To solve this issue*, we have proposed xyz.

        Even better, *in this paper we propose* a new device that is very easy to make. Small description. *Here, we experimentally demonstrate* …

    + **Device Fabrication**

        Description of how the device was fabricated.

    + #### FET characteristics

        Some FET characteristics description.

    + #### Photoresponse

        I guess this is the main part. Results description and device performance analysis.

    + #### Insertion Loss

        More numbers.

    + #### Monolithic Integration

        *As shown in Fig. 6(c), the photocurrent clearly increases with the increase in the transmission of MZI,* ***sucessufully demonstrating*** *that the proposed photoFET can be used as an in-line optical power monitor.*

    + **Conclusions** 

        12 lines.

        We proposed … This and that metric was achieved … This result is promising for …

    **+ Acknowledgements, References** 

![Unbenannt.png](Unbenannt%20(2).png)



+ ### What do I think should go into the paper
    - Since there is no bandwidth limitation in the modulator, only the neighbouring channels and the filtering in RX (channel selector AWG) limit the usable bandwidth for the optimizer
    - What does the optimizer actually learn?
→ show both the new filter coefficients as well as the learned frequency responses
    + #### Abstract

        *Briefly identify the field, the novelty and relevance of the work (≤ 45 words).*

        The optical networks that constitute the backbone of the internet are facing growing demand in regard to throughput and efficiency.

        Quality of transmission over long haul fiber optic communication links is limited by multiple linear and nonlinear effects. Optimum solutions to counteract the linear effects have been described analytically. However, the best known compensators (compensation schemes) for nonlinear effects require computational resources that limit large scale deployment.

        In this paper, we show ~~several~~ low complexity adaptable nonlinear filter architectures, that can be used to compensate both linear and nonlinear effects. We compare performance when the filters are employed in the receiver, in the transmitter, or both.

        The proposed filters / The filters we propose consist of different arrangements of FIR filters, fast Fourier transformation blocks and neural networks that operate either on time domain or frequency domain signals. We leverage methods from deep learning to find the optimum parameters for a given scenario.

        Our approach yields low complexity systems that show competitive performance and are easily adaptable to a wide range of transmission scenarios. 

        The success of our method implies that end-to-end learning can be useful for a tackling wide variety of nonlinear problems in communications.

    + #### Introduction

        *Research topic and its relevance to the community. State-of-the-art.*

        - In the past years internet much grow grow, now we must make more speed speed. Long haul coherent systems need to be extremely efficient and tiny margins are there to be taken. Latency requirements restrict DSP complexity.
        - Nonlinear effect pose problems that have solutions that are nonlinear.
        - DBP is nice and all but at very long haul does not yield a very big improvement.
        - DBP tries to invert the deterministic effects by inverting the channel. Our approach has no prior knowledge about the channel but aims to minimize the difference between sent and received symbols (using simple, linear components (that are alread there in the deployed systems)
    + #### Optimization Framework (?)
        1. Describe the physical communication system that I am modeling
        2. Describe how this system is modelled using PyTorch
Split Step Fourier Method, we transmit 3 channels but only receive 1, ...
        3. Explain which parts are optimizable and which are fixed.
        4. Say something about automatic differentiation and gradient descent?
    + #### Results
        1. We see that the end-to-end optimization makes the system approach the performance of DBP without adding **any** complexity to the overall system.
        2. The FFE can be integrated into the RX FIR.
        3. Look at the filters and what the cool new solution that we found actually looks like.
    + #### Conclusion

        *In the conclusions, summarise the key ideas and the novelty, and support them by numbers.*

        We showed ...
- low complexity - good performance - deployed systems are compatible

        This E2E approach is very powerful and can be used to tune parameters of many other components of the whole system / signal processing chain, be it optical electrical or digital (DSP).

    + #### Figures
        1. Block diagram of the communication system
        2. SER curves of `fixed-RRC CDC`, `fixed-RRC DBP` and `optimizable FIR filters` systems
        3. Frequency response of the optimized FIR filters OR filter coefficients

\+ Table with all the parameters of the system?

    + #### References
        - Sorens Paper
        - SSFM Theory (Agrawal Nonlinear Fiber Optics)
        - The two papers that explain the limits of 

    

    





### **Non included effects:**

- Quantization noise
- Photodiode noise
- Laser noise
- Dual Polarization Fiber
- Polarization mode interference

### **Literature review necessary**



### **Discussion**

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
