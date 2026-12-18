# Abstract



### Deep Learning enabled digital compensation of Fiber Nonlinearities in Long Haul Optical Links

Quality of transmission over fiber optic communication links is limited by multiple effects. In long haul systems, the Kerr nonlinearity is the main factor hindering error free communication. However, the intrinsically linear theory describing communication systems does not provide solutions to these nonlinear problems.

Here we show how methods from deep 



#### Version 1

Quality of transmission over long haul fiber optic communication links is limited by multiple (linear and nonlinear) effects. Optimum solutions for compensation of linear impairments have successfully been found ~~and today are part of the standard technology stack~~. However, ~~the~~ nonlinear effects, like the Kerr nonlinearity, pose a ~~different kind of~~ challenge that so far has not been met with a practical analytical solution.

In this paper, we show how **several adaptable** nonlinear filter architectures,
(that can be employed in the receiver, in the transmitter, or both,)
that can be used to compensate both linear and nonlinear effects. We leverage methods from deep learning to find the optimum parameters for the given scenario.

Our approach yields low complexity filters that improve the symbol error rate while being easily adaptable to many different system configurations (link length, repeater spacing etc.). The success of our method implies that end-to-end learning can be useful for a tackling wide variety of nonlinear problems in communications.

#### Version 2

The optical networks that constitute the backbone of the internet are facing growing demand in regard to throughput and efficiency.

Quality of transmission over long haul fiber optic communication links is limited by multiple linear and nonlinear effects. Optimum solutions to counteract the linear effects have been described analytically. However, the best known compensators (compensation schemes) for nonlinear effects require computational resources that limit large scale deployment.

In this paper, we show ~~several~~ low complexity adaptable nonlinear filter architectures, that can be used to compensate both linear and nonlinear effects. We compare performance when the filters are employed in the receiver, in the transmitter, or both.

The proposed filters / The filters we propose consist of different arrangements of FIR filters, fast Fourier transformation blocks and neural networks that operate either on time domain or frequency domain signals. We leverage methods from deep learning to find the optimum parameters for a given scenario.

Our approach yields low complexity systems that show competitive performance and are easily adaptable to a wide range of transmission scenarios. 

The success of our method implies that end-to-end learning can be useful for a tackling wide variety of nonlinear problems in communications.





Implications: maybe we can find analytical solutions inspired by the machine learned ones




