# Volterra Series

#### Sources

- Abdelkerim, A. - *A Survey on Fiber Nonlinearity Compensation for 400 Gb/s and Beyond Optical Communication Systems*
This one also treats the **dual polarization** case!!!!
- Pan, Z. - *Volterra Filtering for Nonlinearity Impairment Mitigation in DP-16QAM and DP-QPSK Fiber Optic Communication Systems*
- Sunish, Kumar Orappanapara Soman - *A tutorial on fiber Kerr nonlinearity effect and its compensation in optical communication systems*
This one includes a description of why the Volterra series NL compensation can be implemented in parallel



According to *Cartledge, Guiomar - Digital signal processing for fiber nonlinearities*:

> The Volterra series was first proposed for the modelling of optical fiber transmission systems in [37]. It was applied to solve the NLSE in the frequency-domain, enabling the extraction of a set of nth order nonlinear transfer functions for a single-mode optical fiber, the so-called Volterra series transfer function (VSTF).



[Derivation of the Volterra series expansion](https://people.engr.tamu.edu/s-sanchez/665_Volterra_2008.pdf)



To model the evolution of a complex slowly varying envelope in an optical fiber communication channel, a Volterra series expansion up to the third term can be used as an approximation. The second term vanishes because of symmetry properties of single mode fibers and because the Kernel does not generate in-band signals (see *Pan - Nonlinear Electrical Predistortion and Equalization for the Coherent Optical Communication System*)

![Image.png](Assets/Volterra%20Series.assets/Image.png)

Here, N is the memory length and $h_i$ are the i-th order Volterra Kernels.

A reduced version is shown in ([Pan])
 


