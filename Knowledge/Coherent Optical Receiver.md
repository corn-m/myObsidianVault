# Coherent Optical Receiver

#### Sources

The paper *K. Kikuchi - Fundamentals of Coherent Optical Fiber Communications* is a reviews the principles of coherent optical detection. It is the basis for the Video [Optical Coherent Detection - Implementation,](https://www.youtube.com/watch?v=SEYFNw7AENw) which gives an overview of the ideas.

The use of a 90° optical hybrid is explained more comprehensively in *Agrawal - Fiber-Optic Communication Systems*, page 369/Ch. 10.2.4.



#### 2x4 Optical Coupler / 90°-Hybrid

We need this device that combines the signal field and the field coming from the local oscillator and splits/combines them to four output ports. The paper *Miniaturization of 2 × 4 90-Degree Hybrid Optical Couplers* by Alessio Miranda describes that we can design a MMI (multi mode interference coupler) to produce the following input-output relationship (1):

![image.png](Assets/Coherent%20Optical%20Receiver.assets/image.png)

In *Fundamentals of Coherent Optical Fiber Communications* by Kazuro Kikuchi, the following setup is used to produce these output fields, although with a different output port numbering (Fig. 6) :

![image.png](Assets/Coherent%20Optical%20Receiver.assets/image%20(2).png)

The fields from Kikuchi that fall onto the upper photodiodes are $E_1$and $E_4$, while $E_2$ and $E_3$ fall onto the lower photodiodes.

#### Mixing the signal with a local oscillator

In the coherent receiver, we feed both the received signal $E_S$ as well as the field from a LO (local oscillator) $E_{LO}$ into the 90° hybrid. We write

$E_S = A_s \exp \bigl( -j (\omega_St+\phi_S ) \bigr)$

$E_{LO} = A_{LO} \exp \bigl( -j (\omega_{LO}t+\phi_{LO} ) \bigr)$

The field that is incident on PD1 (photodiode), is $1/2 (E_S + E_{LO})$. The photodiodes perform the operation $I=R|E|^2$ where $R$ is the responsivity. We can calculate the output current by taking the sum of the fields and calculating the magnitude squared via $|\underline{E}|^2 = \underline{E} \cdot \underline{E}^*$. For the output current of PD1, we get

$I_1 = R/4 \bigl( A_S^2 + A_{LO}^2 + 2A_S A_{LO} \cos ( \omega_{IF}t+\phi_S - \phi_{LO} ) \bigr)$

where $\omega_{IF} =\omega_S - \omega_{LO}$. For PD2, we get the same result but with a minus before the $2A_SA_{LO}$-term.

#### Balanced detection

The in-phase current $I_I = I_1-I_2$ does not contain the squared amplitudes and reads

$I_I \sim R A_S A_{LO} \cos \bigl( \omega_{IF}t + \phi_S - \phi_{LO} \bigr)$

Similarly, the quadrature current $I_Q$ is found to be (see eq. (22), (23) in Kikuchi)

$I_Q \sim R A_S A_{LO} \sin \bigl( \omega_{IF}t + \phi_S - \phi_{LO} \bigr)$

In homodyne reception, we assume the local oscillator to have the same frequency as the carrier of the signal, so $\omega_{IF} = 0$. We can then see, that $I_I+jI_Q $  is directly related to the slowly varying (information carrying) envelope of the signal.

$I_I+jI_Q = A_S(t)\text{e}^{j\phi_s(t)} \cdot RA_{LO} \text{e}^{-j\phi_{LO}}$






