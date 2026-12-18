# Optical Communications Journal Club

+ ### Dates

    25.03. Ask questions to Visa

    22.04.

    29.04. My presentation I

    06.05.

    13.05. Ask questions to Sameer

    27.05.

    10.06. My presentation II

    17.06.

    24.06.



+ ### Questions for presentation by Viswa (25.03.)
    - Do you think the chapter was well written, self containing and understandable?
    - Use cases?
    - Where is the fiber loss $\alpha$ in equation (4.1)?
Why can it be neglected?
    - Can you describe the dispersion length and nonlinear length in simple terms?
(*The length over which the effects become important for pulse evolution*)
    - Why is the chirp so important for pulses? (they mention chirp over and over again
    - What are the different tools (devices) that one can take and rearrange in order to get the pulse shape that I want? see slide 12
→ which figures can I control in order to get the pulse shape that I want (e.g. decreasing dispersion, length of a HNF), chirp manipulation, shaping of the initial pulse
    - How long can these pulses that retain their shape retain their shape? Are there any special conditions of the fiber that enable this?
    - Page 110: *similaritons are so interesting because the linear chirp can be fully cancelled, enabling the creation of ultrashort, high-power pulses* → how to cancel chirp? How does that influence duration and power?
    - Maybe: what are the different methods mentioned in the chapter to generate parabolic pulses? (see highlights in red)
    - What are the effects that are at interplay to form all these pulse shapes? (See wave breaking: *This evolution can be understood as arising from the frequency chirp, which makes the red-shifted light near the leading edge travel faster than the unshifted pulse parts, i.e., the pulse center and low-intensity* ***wings****. Ultimately, when* ***the shifted light overruns the pulse tails****, the wave breaks; oscillations appear in the wings of the pulse because of interference and, concomitantly, new frequencies are generated and side lobes appear in the pulse spectrum)*
    - What is the "Fourier Transform Limit"? (see page 114)
    - Pulse trains: what kind of repetition rates were possible when the article was written? Has that changed since? Are you aware of where there are new techniques? Or have the device gotten better? Slide 27: Is this outdated?
    - What are higher order solitons? (How can the be used for pulse compression, see 4.4.1.1)
    - In section 4.4.3.1, rogue waves are mentioned. Can you explain? They also talk about an initial pump pulse splitting into substructures, which then collide and progressively grow a giant soliton. Elaborate please he explained it on slide 36. New question: can these rogue waves / huge solitons be used for something?
+ ### Discussion
    - Laid a good groundwork on the NLSE, different regimes, 
    - Answered many of my questions in his presentation

    

    

    

    - Slide 8: leading edge, trailing edge, why different shift? (red/blue)
    - Slide 17: MI causes some problems, but it can also be used positively for some pulse shaping?
Also slide 28
    - Slide 18: Application
    - Slide 27: Is this outdated?
+ ### Questions for presentation by Sameer (13.05.)
    - What are typical oversampling rates in these coherent systems?
    - What is a "cycle slip" and what happens if a cycle slips?
    - What are the timescales involved here?
        - How long is the LO's phase noise constant?
        - How long is the NL-phase noise constant?
        - → both in relation to the symbol duration
        - → blind phase search for example makes an estimate based on multiple symbols
        - In pilot aided cpr, typical pilot rates are 3% (32 payload symbols for each pilot)
    - In the decision directed ML method (sec. 2.3, figure 3):
What is the advantage of estimating the phase noise, if it is based on a single symbol decision?
Error propagation
    - In pilot assisted, joint-SC CPR, since the symbol rate of the subchannels is lower, does that mean we have a much higher pilot rate? (otherwise we do not update the phase noise estimate at the same rate as in per-SC CPR)
    - Section III. C: can we combine any of the pilot-aided and blind algorithms? Are there combinations that do not work? Can we also do blind first and then pilot-aided?
    - Section IV. B, very end: why only 16 test phases with $\pi$/16? Don't we need the whole 2$\pi$?
    - Figure 13b), in the DRS (dual reference subcarrier) pilot based approach, do we transmit any information when we have N=2 subcarriers? Or are both used for the pilot?

    





+ ### My presentation 24.06.2026
    + Notes
        - Title: "Power consumption of optical data transport at a device level"
        - Conversion from fJ/bit to mW/Tbps
        - Collect multiple references of published J/bit numbers, see how they describe the estimation procedure
        - Mention that I scanned many papers which state an amount of fJ/bit but do not explicitly say which devices were included and how this was measured
        - Explain how moving a charge across a voltage dissipated potential energy
    + Sources
        + [1] Wolfgang Heni et al. - **Sub-fJ/bit Operation of 100 GBd Plasmonic IQ Modulators**, OFC 2019 (3 pages)
            + Section III:

                "The energy consumption per bit Ebit has emerged as a figure of merit to evaluate the electrical energy consumption of a modulator [7, 25]. It is the energy which the driving electronics has to provide to modulate one bit. It depends on the device impedance and the drive voltage. In case of the purely capacitive plasmonic modulator this energy amounts to 𝐸𝐸bit = 𝑘𝑘 𝐶𝐶dev𝑈𝑈pp. Using the equations with 𝑘𝑘 = 1/4 and 5/72 for QPSK and 16QAM, respectively [9], the electrical energy consumption per bit can be estimated. We assume the peak-to-peak voltage applied to the open-circuit device to be twice the 50 Ω measured voltage and thus 𝑈𝑈pp ≈ 2𝑈𝑈drive50Ω,pp. The device capacitance is simulated as described in [26]. We simulated the device capacitance with and without electrical contact pads. For simulations of the device capacitance without the contact pads 𝐶𝐶dev, we modelled the device as a 1 μm wide Au strip separated from the ground planes by the two 130 nm wide slots. Simulations resulted in 𝐶𝐶dev + 𝐶𝐶pads = 36 fF and 𝐶𝐶dev = 3.4 fF. The contact pads are adapted to our 100 μm pitched RF probes and will not be needed once the device is cointegrated with electronics. The electrical energy consumption per bit 𝐸𝐸bit is 0.6 fJ/bit at 100 GBd QPSK (200 Gbit/s), when operated without electrical driving amplifier at a drive voltage of 426 mV (measured at 50 Ω). When operating at 100 GBd 16QAM (400 Gbit/s) and a drive voltage of 1.5 V (measured at 50 Ω), the electrical energy consumption per bit is 2 fJ/bit, see Fig. 2(c-e)."

            It is difficult to obtain actual measurements from devices that are only fabricated for research (they will look different in mass production)

        + [2] D.A.B. Miller - **Energy consumption in optical modulators for interconnects**, Optics Express 2012 (16 pages)

            They evaluate the electrical power consumption of the PN junction in modulators

            + **Notes**

                2.1 Equivalent circuit and static dissipation

                - Electronic interconnects have to charge the capacitance of the wire to the signalling voltage, optical links only require the energy to drive the transmitter and maybe amps
                - Then a list of how many fJ/bit different  connection types may use (intra/inter chip)
                - External modulation has the advantage that (unlike DMLs) it does not have a threshold level.
                - Modulators seem to be more tolerant to crystal defects that arise when integrating Ge on silicon
                - Three energy consuming processes:
(i) charging and discharging of the capacitance
(ii) absorption of optical power
(iii) dissipation from photocurrent flow
                - "Silicon resonator modulators [6, 13] can also require significant powers and energies per bit for tuning, though we will not discuss this here."
                - When (dis)charging a capacitor, energy is dissipated in the Ohmic resistance of the circuit. All the capacitances (including contacts and driving circuit) are lumped into R.
                - Figure 1: CMOS inverter swings modulator signal between 0 and VDD, an additional VB bias is also applied. In the equivalent circuit, the inverter is replaced by a switch. The total current through the modulator is represented by the current source (includes photo- and leakage current, the latter is ignored here though)
                - The static voltage drop I_R*R is ignored, "presuming sufficiently small resistances"

                2.2 Dynamic disspation

                - Figure 1 together with eq. (1), how much energy ... ?
                - How much energy is dissipated in the resistor? This is independend of the value of R, hence it can also be nonlinear
                - Qualitative description just below eq. (2): an amount of $\Delta E_R=1/2 CV_{DD}^2$ is dissipated each time the capacitance is charged/discharged.
                - Understand better why the resistance does not matter!
                - The bypass capacitiy thing seems not important
                - The sequence of bits is important, as 1-1 and 0-0 dissipate no energy. All four possible sequences are equally likely.
In 1-0 and 0-1, half of a full charge/discharge cycle is executed. That means that one $\Delta E$ is dissipated every 4 transitions.

                2.3 adiabatic signalling

                - Well aparently, if instead of using a switch (apprupt change of voltage V_DD) you ramp the signal over a period $t_s \gg RC$, you can avoid the dynamic dissipation. 

                3 Dissipation from photocurrent

                - For working principle of an EAM, see the [slides](https://people.engr.tamu.edu/spalermo/ecen689_oi/lecture10_ee689_eam_tx.pdf) from this Texas A&M University course and references therein
                - The timescale of moving the generated charges away from the i region is much faster than that of recombination
                - The change in bandgap energy leads to a change in absorption wavelength leads to modulation.
For the discussion of energy dissipation, we are only interested in the photons that are actually absorbed, and thus have energy $\hbar \omega$, even with changing $\omega$
                - Electro absorption devices absorb optical power
→ power loss
(i) through absorption from the light beam that we want to modulate
(ii) through a photocurrent flowing over a biased region
                - In electro-absorption modulators, the process happens in the intrinsic i-region between n and p.
Under reverse bias, commonly one electron-hole pair will be created per *absorbed* photon.

                3.1 reverse bias dissipation

                - If we have zero bias applied (see fig 2a), the photon creates an electron-hole pair and an energy of $\hbar \omega$ is fully dissipated as heat through scattering.
                - The total energy is $\hbar \omega$, which is the sum of the energy of the hole and the energy of the electron, see again fig2a.
                - We consider here the case of 0V applied voltage, so the charge flowing through the wires dissipates no energy
                - If we then apply a voltage, an additional energy of $eV_{TOT}$ is dissipated as the charges reach the energy level of the p region (holes) and the n region (electrons)
                - The power supply supplies this additional energy, which is dissipated inside the diode by electron and hole scattering (e.g. electron-phonon)

                3.2 Forward bias dissipation

                - The hole and electron would dissipate an energy of $\hbar \omega - eV_F$ and the energy $eV_F$ would flow back into the source (photovoltaic power generation)

                3.4 Energy dissipation

                - The total charge generated by photons is $Q_{PC}=eE_{abs} / \hbar \omega$ were $E_\text{abs}$ is the absorbed optical energy in a bit period. The energy associated with flowing the charge $Q_{PC}$ over a voltage $V_{TOT}$ is $Q_{PC} V_{TOT}$.
                - Two processes add to the total energy $E_\text{PCA}$ that is dissipated in the device:
- absorption of optical energy, generating photocurrent
- the flow of that photocurrent (over a voltage)

![image.png](Assets/Optical%20Communications%20Journal%20Club.assets/image.png)

                3.5 Energy per bit (from absorption and photocurrent dissipation)

                - Define $E_\text{bit, trans}$ as the average energy per bit that is actually send out (average launched energy). $E_\text{bit, tot}$ is the amount of energy we actually have to provide to generate such a bit. The efficiency is $\beta =E_\text{bit, trans} / E_\text{bit, tot}$
                - At the modulator input, we assume a constant optical power. The corresponding energy per bit is $E_\text{in o}$. Even assuming a perfect modulator (high corresponds to $E_\text{in o}$, low to $E=0$), the efficiency would be 1/2 because we have 50% ones and zeros.
                - If $\eta$ is the fraction of the input energy that is not passed through to the end of the modulator, then the launched energy becomes
      $E_\text{bit, trans} = E_\text{in, o} | \eta_\text{hi}-\eta_\text{hi} /2|$
                - The total energy that is put into the modulator is equal to $E_\text{PCA}$ from above (including optical absorption and the photocurrent dissipation) plus what we just calculated: the power the exits the modulator $E_\text{bit, trans}$
                4. Total energy dissipation
                - Eq. (21): $E_\text{bit}=(1/4)CV_\text{DD}^2 + E_\text{bit, trans} / \beta$
Here, $\beta$ contains all the factors that describe the photo current and optical absorption
This $1/\beta$ can also be called "energy magnification factor, because it is the number by which the average launched optical energy per bit has to be multiplied when calculating the total energy used by the modulator"
*"We have established one expression for β, Eq. (14), which works for absorptive  modulators, including the effects of absorbed optical power, power dissipation from the flow of photocurrent and even power recovery from photovoltaic effects in forward biased devices."*
        + [3] H.J.S. Dorren et al. - **Fundamental bounds for photonic interconnects**, OECC 2011 (3 pages)

            Considers implementation independent limits for the transport of bits. From CMOS to CMOS including E/O/E conversions. "Based on the minimum amount of detected power required for achieving a certain BER".

            + **Notes**
                - Include TIA picture / description 
                - "It has been recognized that about 200 times more energy is needed to transport a bit from a nearest neighbor chip (2-10 pJ/bit) than to operate on it (0.1-0.05 pJ/bit)"
                - Shannon limit: $C=B \log_2(1+\text{SNR})$
"For error free operation at XY GB/s, we need YZ mW of optical power" → so our light source needs that amount of power *at least*
                - The thermal noise in a receiver is constant and independent of the incident optical power
                - Receiver sensitivity: the minimum amount of detected power, required to achieve a certain BER.
                - Equation (2): "How much optical power has to reach the receiver, so that at a given {ER, TIA noise-characteristic, PD-responsivity}, we can reach a certain BER?"

![image.png](Assets/Optical%20Communications%20Journal%20Club.assets/image.png)

![image.png](Assets/Optical%20Communications%20Journal%20Club.assets/image%20(2).png)

                    - Low BER corresponds to high Q → requires high received power
                    - The first term:
low ER corresponds to better signal
Better signal makes this term small
                    - Responsivity high = less power required
Is lower for shorter wavelengths:
$R_d = \frac{\eta q}{h\nu}$
                    - High noise current → more power required
$I_{n_{eq}}^2$ is the integration over all frequencies of the freq. dependent input noise current $i_{n_{eq}}^2(f)$ filtered by the TIA's transfer function $H(f)$
                - Power consumed by the TIA: $P_{TIA} = i_{phot} \cdot v_{out} \sim R_d^2P_{rec}^2$
For a fixed BER, if you increase the bandwidth, the noise power scales linearly.

                

                My main takeaways:

                - transport of bits uses x times the amount of power of compute/bit
                - describe the receiver sensitivity, what influences them.
(also wavelength influence on responsivity)
                - If the bit rate doubles, the receiver sensitivity "degrades" by 3dB
                - Power consumption of the TIA scales quadratically with i_photo, thus a halving of the rx-sensitivity means a quadratic increase in P_TIA
                - ONE SENTENCE ABOUT THE LASER
                - show the fgure 2
                - the last part of sec. III might be an interesting fun fact (even if we stack as many lasers as we can on top of a chip, the energy density will make this infeasable)
        + [4] N. Sambo et al. - **Solutions to Increase Energy Efficiency of  Optical Networks**, OFC 2024 (3 pages)

            They list the components of an optical link (Transponder, pluggables, amps, WSSs, EO converters) and how much power these consume. 

        + [5] P. Moser et al. - **83 fJ/bit energy-to-data ratio of 850-nm VCSEL at 17 Gb/s**, ECOC 2011 (3 pages)

            These guys present a VSCEL. They also define things like energy-to-data ratio and the heat-to-bitrate ratio. They compare a few different devices in terms of fJ/bit and state how they calculate it: by measuring the power that the device consumes.

        + [6] N. Sambo et al. - **Energy Efficiency in Next-generation Optical Networks**, ICTON 2023 (4 pages)

            They compare electrical and optical aggregation of the data streams of multiple users. Quantify the power consumption of each approach.

        



**Electro-absorption modulators** ([rp-photonics](https://www.rp-photonics.com/electroabsorption_modulators.html))

*Its principle of operation is based on the *Franz–Keldysh effect* [[1](https://www.rp-photonics.com/electroabsorption_modulators.html#ref1), [2](https://www.rp-photonics.com/electroabsorption_modulators.html#ref2)], i.e., a change in the [absorption](https://www.rp-photonics.com/absorption.html) spectrum caused by an applied electric field, which changes the [band gap energy](https://www.rp-photonics.com/band_gap.html) (thus the [photon](https://www.rp-photonics.com/photons.html) energy corresponding to an absorption edge) but usually does not involve a substantial excitation of carriers by the electric field.*

*Most electroabsorption modulators are made in the form of a [waveguide](https://www.rp-photonics.com/waveguides.html) with electrodes for applying an electric field in a direction perpendicular to the modulated light beam. For achieving a high extinction ratio, one usually exploits the quantum-confined Stark effect in a [quantum well](https://www.rp-photonics.com/quantum_wells.html) structure.*



+ ### My presentation 29.04.2026

![image.png](Assets/Optical%20Communications%20Journal%20Club.assets/image%20(3).png)
