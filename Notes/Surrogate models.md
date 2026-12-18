# Surrogate models

## Sources

[1] Gianluigi Pillonetto - *Deep networks for system identification: a Survey*, 01.2023
[2] Souvik Ta - Medium article on system identification ([Link](https://medium.com/@souvikat))
[3] Alexander Waibel et al. - *Phoneme recognition using time-delay neural networks*, IEEE Transactions on Acoustics, Speech, and Signal Processing 03.1989

### Definitions
- $u(t)$ is the input to the dynamical system
- $x(t)$ is the input to the surrogate model
- $y(t)$ the output

Apparently (according to [2]) there are two distinct tasks in system identification:
1. Simulation: you try and build a model that computes/approximates the system's response to some input signal and conditioning inputs. Given the inputs $[ u(t_1), \dots, u(t_N) ]$ you generate the output $[ y(t_1), \dots, y(t_N) ]$.
2. Prediction: given the measured past inputs and outputs, you want to predict the system's repsonse $k$ steps into the future. From $[ u(t_1), \dots, u(t_{N+k}) ]$ and $[ y(t_1), \dots, y(t_N) ]$, you generate $[ y(t_{N+1}), \dots, y(t_{N+k}) ]$.

### Prediction error method (PEM)
Well this just looks like gradient descent from machine lerning. When you cannot use the closed form solution from least-squares, because you have many datapoints and would have to invert a huge matrix, you optimize the parameters iteratively.
The cost function can be $J(\theta)=\sum_{k=1}^N ( y_k^\text{true} - y_k^\text{pred} )^2$. It is also called the sum of squared errors (SSE). Then we calculate the gradient with respect to the weights and so on.

### FIR forward neural network
Just a normal neural network.
In [1], 3.1, the possible inputs to the network are considered and named depending on the input:
- **FIR neural network** when $x(t) =[u(t), \dots, u(t-m)]^T$
- **AutoRegressive with eXogenous input (ARX)** when $x(t) = [ y(t-1), \dots, y(t-m), u(t), \dots u(t-m-d) ]^T$
Skip connections are introduced and it says: *The purpose of this extra “connection” is to let the layers learn deviations from the identity map rather than the entire transformation. This property is beneficial, especially in deep networks where we want the information to gradually change from the input to the output as we proceed through the layers.*
**My simulation** `FIR_neural_network_fixed_OP`
- 04.06.26: FFNN with 2 hidden layers and activation=Sigmoid seems to work well. N_in=256, N_out=96, L_signal=512, batch_size=32, lr=0.05, n_epochs=1200, Adam optimiser.
**RRC pulses only:** final loss ≈ 12 000% (maybe even more epochs necessary), NMSE=0.1%
    - 16.06.26: FFNN with one hidden layer, N_in=256, N_out=96, 1200 epochs with lr=0.05
ReLU: 2700% final loss, 0.013% NMSE
Tanh: (after 2400 epochs) 4800% loss, 0.025% NMSE
both might slightly improve with more epochs
### Time delay neural network (TDNN)
Based on [3], which seems to be the work that first introduced TDNNs.
Instead of using a regular neuron (weighted sum + nonlinearity), they introduce a different unit cell, which also takes delayed inputs. (see [3], figure 1). This unit calculates a weighted sum of the current input + $N$ delayed versions of the input. Then a nonlinear activation is applied (sigmoid).
After some consideration (together with LLMs) I learned that CNNs are extremely similar to these TDNNs and that TDNNs do not offer any big advantage while being harder to implement.
I therefore will not implement this TDNN.

### Fully convolutional network (CNN/FCN)
**My simulation** `fully_convolutional_NN_fixed_OP`
- 08.06.26: CNN with hidden_channels=[16, 16], kernel_sizes=[7, 7, 7], hidden_activation=ReLU, lr=0.05, n_epochs=1200, Adam optimiser, batch_size=32, L_signal=512
**RRC pulses only**: final loss ≈ 150%, NMSE=0.0008% **RRC pulses only**
**RRC, sqr, rnd pulses**: final loss ≈ 230%, NMSE=0.0012%

### Vanilla recurrent neural network (RNN)
**Sources**
[CS 230 - Recurrent Neural Networks Cheatsheet](https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-recurrent-neural-networks/)
[PyTorch RNN Tutorial - Name Classification Using A Recurrent Neural Net](https://www.youtube.com/watch?v=WEV61GmmPrk)
**Notation**
	$h_t = \sigma_h \left( W_{hx} x_t + W_{hh} h_{t-1} + B_h \right)$
	$y_t = \sigma_y \left( W_{yh} h_t + B_y \right)$
Using `torch.matmul`, we need the following dimensions:
- shape( $x_t$ ) =  [ N_in, batch_size ]
- shape( $h_t$ ) = [ N_hidden, batch_size ]
- shape( $W_{hx}$ ) =  [ N_hidden, N_in ]
- shape( $W_{hh}$ ) =  [ N_hidden, N_hidden ]
- shape( $B_h$ ) = [ N_hidden, 1 ]
- shape( $y_t$ ) =  [ N_out, batch_size ]
- shape( $W_{yh}$ ) =  [ N_out, N_hidden ]
- shape( $B_y$ ) =  [ N_out, 1 ]

**My simulation**
L_signal = 512, batch_size=256, N_hidden=64, hidden_act=Sigmoid, output_act=Identity, trained with lr=0.5 for 200 epochs and then lr=0.25 for 400, final loss=32,000%
There is some transient effect. If I exlude the first 10 samples from the MSE calculation, I get 0.025%. Reflection padding will probably help.
There still is a trend in the loss to decrease after 600 episodes, so the minimum is definitely not reached yet. Also, the start up likely has a big impact on the overall loss. (reflection pad)

### Neural ordinary differential equation (NODE)
There is a reference of a comparison of the application of NODEs to system identification in [1] on page 8, top right.

### LTI state space model
From [2].
#### Model formulation
We describe the system by using the **state transition equation** as well as the **measurement equation**, where we call $X[t]$ the state of the system.
	$X[t+1] = AX[t] + BU[t]$
	$Y[t] = CX[t] + DU[t]$
These two equations describe how the systems state evolves over time and how those states map to the output that we can observe/measure.
Writing out the vectors of the measurement equation, we get
	$Y[t]=[C_1, \dots, C_n][X_1[t], \dots, X_n[t]]^T+ [d_1, \dots, d_m][U_1[t], \dots U_m[t]]^T$ 
and we can even concatenate the two parameter vectors and the two signal vectors to get $Y[t] = Z[t]\cdot W$, where $Z[t]\in \mathbb{R}^{n+m}$ is the **regressor vector** and $W\in \mathbb{R}^{n+m}$ is the **parameter vector**.
Now we can also start using multiple measurements over time, and to identify the parameters we will need at least as many measurement points as we have parameters. Expanding $Y[t]$ as a column vector where each element is the output at one point in time $k$, we can also write $Z[t]$ as a matrix with equally as many points. Including a noise term gives
    $Y=Z \cdot W+ \text{Noise}$.
The dimensions are $Y\in\mathbb{R}^N$, $Z\in\mathbb{R}^{N\times (n+m)}$ and $W\in\mathbb{R}^{(n+m)}$, where N is the number of timesteps considered.
#### Finding the weights
This estimator is called **oridnary least squares** (OLS).
To find the parameter vector that best predicts the measued data, we start by taking the squared error and selecting the weights $w$ that minimise it:
    $w = \arg \min_w || Y-Z\cdot w ||^2$
We call the squared error the **cost function** and if we expand it, we get
    $L(w) = Y^TY-w^Tz^TY-Y^TZw+w^TZ^TZw$
The goal still is to minimize this expression by selecting $w$. The expression is linear in $w$ in terms two and three and quadratic in $w$ in the last term. That means that the **cost function is quadratic and convex** and we can find it's minimum by taking it's dericative in $w$ and setting it to zero.
The solution to this is $w^\ast = (Z^TZ)^{-1}Z^TY$.
#### Bias, variance, consistency
If we assume that the noise $v$ is added to the output $Y$ and that it is unbiased ($E(v)=0$), then the estimate of the weights is also unbiased.
To estimate the variance of the OLS, which indicated the level of uncertainty in the parameter estimates, we do some steps and then get $\text{var}(\hat w)=\sigma^2 (Z^TZ)^{-1}$. The variance of the noise itself is $\sigma^2$. Among all unbiased linear estimators, OLS has the lowest variance.
#### Consistency
... is when the variance of the estimates reaches zero as the number of measurements goes to infinity. Well OLS apparently does.
#### Ridge regression
In some cases, your parameter estimates can get extremely large. One such example is when two or more of the parameters depend on each other linearly or can be expressed through one another. Ridge regression introduces a new loss function with a regularization term:
    $L(W)=|| Y-Z\cdot W ||^2+\lambda || W ||^2$
This incentivieses smaller parameter magnitudes. Finding the minimum as above yields
    $W = (Z^TZ+\lambda I)^{-1}Z^TY$
Ridge regression introduces a bias-variance trade-off, since a slight bias is introduced while significantly reducing variance.
Apparently you have to standardise (remove mean and normalise variance) of both $Z$ and $Y$ for this to work.
