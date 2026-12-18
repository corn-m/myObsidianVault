# Yuhang Master Thesis 2025

### Defense notes 18.08.2025

- What is the MZM (compared it to the FFE)
- "Noise intensity is controlled be the SNR" (Slide system model - Receiver)
    - Also in the results, minumum SNR is calculated for certain BER
    - 3.8*10^(?)
- "System is sometimes nonlinear" (Slide on the FFE) 
- "GRU takes much time"

Questions

- Copper limitations: not able to answer
- IM/DD modulation formats: not able to answer
- Explain chromatic dispersion: not able to answer
- 





### 22.05.2025 Derivation of BER formula



$P_b = Q \Biggl( \sqrt{ \frac{d_{12}^2}{2N_0} } \Biggr)$

$Q(z) = 1/2 * \text{erfc} \Biggl( \frac{1}{\sqrt{2}} \cdot z \Biggr)$

$\text{SNR} = \frac{E_b}{N_0}$



### 10.04.2025 Email + Powerpoint

1. He generates random bits (looks fine) **line 12**
2. He takes the bits (called `s`) and calculates `sqrt_t` by taking $\sqrt t = \sqrt{V_{dc}}+ \sqrt{V_{pp}} * s$ **line 20**
This is supposed to create the input signal for the modulator with bias.
3. He then upsamples the bits. His approach should work. **lines 27-32**
4. He creates a "pulse" in **line 31**, using the function `pulse_shaping(t)` 

The below picture shows what that "pulse" looks like

![image.png](Assets/Yuhang%20Master%20Thesis%202025.assets/image.png)

1. He then **multiplies** the pulse with the results from bullet point 2. (`sqrt_t`). **line 32**
2. In **lines 24 - 37** he again does something with a $\cos^2(\sim)$, which he calls modulation with carrier. This has nothing to do with the modulation onto a carrier.
Bullet point 4. in his email tries to explain what happens here but does not make sense (why $f_c = R_{bits} / 2$ ?)
