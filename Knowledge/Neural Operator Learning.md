# Neural Operator Learning

Also Deep Neural Operator, Fourier Neural Operator, Operator Learning.



### Literature

Introduction

- Zongyi Li - Fourier Neural Operator for Parameteric Partial Differential Equations
- Lu Lu - DeepONet: Learning nonlinear operators for identifying differential equations based on the universal approximation theorem of operators

Applied

- Xingchen He - Fourier Neural Operator for Accurate Optical Fiber Modeling With Low Complexity
- Xingchen He - Low-Complexity Fiber Nonlinearity Compensation Based on Operator Learning Over 12 075 km Single Model Fiber

### Fourier Neural Operator

![Image.png](Assets/Neural%20Operator%20Learning.assets/Image.png)

ToDo: check how the multiplication with **R** works, make sure the dimensions of Q and P are correct.
Other dimensions should be checked as well, consult table I in *Low-Complexity Fiber NLC…*

This is what the model looks like. $a(x)$ is the input in it's natural (sampled) domain. It can have mutliple dimensions, for example a dual polarization complex valued signal can be split up into four real dimensions (see *Low-Complexitiy ...*). The signal then has dimensions $[n, d_a]$.

The first operation is called lifting and is performed by multiplication with the matrix $P$, which has shape $d_a \times h$, where $h$ is the number of hidden dimensions, sometimes number of channels. The purpose of this step is to create higher dimensional embeddings of the original signal.

Next comes the Fourier layers. They have two paths, whose outputs are simply added and the sum is passed through a pointwise nonlinear activation function $\sigma(\cdot)$.

The bottom path is a simple 1D-convolution, in which one set of weights is applied to each of the $h$ hidden channels. This path is expected to handle higher frequency features of the embedded signal.

The top path starts with a Fourier Transform, and since all the signals are real valued, a real valued FFT can be used which puts out $n/2+1$ samples (instead of $n$ for complex FFT). We are more interested in lower frequency information here, so we select only the first $N$ modes (samples) of the RFFT output, leaving us with a signal of shape $[d_a, n/2+1]$. Note that we perform one RFFT for every of the hidden dimensions $h$ along the dimension of length $n$. Then we multiply with the freq. domain weight matrix/kernel $R$ of shape $[?, ?]$. Afterwards we add empty rows (zeros) for all the modes that we did not include and perform the IRFFT, giving us a signal in the high dimensional embedding space.

Finally, we perform the *inverse observation* and project the signal back into it's natural domain by multiplying with a matrix $Q$ of shape $h \times d_a$.


