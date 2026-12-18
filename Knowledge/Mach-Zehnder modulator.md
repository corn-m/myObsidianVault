# Mach-Zehnder modulator

### Sources

[1] Kumar, Deen - *Fiber optic communications: fundamentals and applications*, section 4.6.2.2



### Field transfer function in push-pull mode

We define push-pull mode via the voltages that are being applied to the phase shifters in the arms of the Mach-Zehnder modulator:

$V_1(t) = -V_2(t) + V_\text{bias}$= m(t)$

We consider $m(t)$ the electrical, data carrying signal. The envelopes $A$ of the input and output electrical fields are related as

$A_\text{out} = A_\text{in} \cos \Bigl( \bigl[ m(t) - \frac{V_\text{bias}}{2} \bigr] \frac{\pi}{V_\pi} \Bigr)$





+ ### Archive

    The Mach-Zehnder modulator (MZM) is a two port device, made up of a Y-splitter, followed by a phase modulator at each of the splitters’ outputs followed by a Y-combiner that merges the two optical signals again. 

!![Image.png](Assets/Mach-Zehnder%20modulator.assets/Image.png)
    We analyse the device from left to right by first noting that the signals in both arms after the splitter are equal and can be written as $1 / \sqrt 2 \cdot E_{in}$. The phase shifters are operated in push-pull mode, meaning that the phase shift applied to the signal in the lower arm is the negative phase shift applied to the signal in the upper arm. The signals after the phase modulators are denoted as $E_1$ and $E_2$ and can be expressed as:

        $E_1 = \frac{1}{\sqrt 2} e^{-j \theta } E_{in}$

        $E_2 = \frac{1}{\sqrt 2} e^{j \theta } E_{in}$

    After the combiner, the resulting output signal is calculated, using the complex trigonometric identity, as

        $E_{out} = \frac{1}{\sqrt 2} E_{1} + \frac{1}{\sqrt 2} E_{2} \\ = \frac{1}{2} E_{in} ( e^{j \theta} + e^{-j \theta} ) \\ = \cos(\theta) E_{in}$

!![Image.png](Assets/Mach-Zehnder%20modulator.assets/Image%20(2).png)