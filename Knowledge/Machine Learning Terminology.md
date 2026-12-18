# Machine Learning Terminology

[Machine Learning Glossary - Machine Learning Glossary](https://machinelearning.wtf/)





### Hyper network

The idea behind hyper networks is that you have two networks called **target network** and **hyper network**, respectively. The target network is the one where the input is actually passed to and which generates the output. The hyper network's task is to provide the weights to the target network.

One use case in optical communications is to supply the hyper network with the transmission parameters (baudrate, channel number, optical power). The target network's weights can then be learned as a function of those parameters, which gives the model the ability to generalize.

First learned about the on [Monday 30.06.2025](../Notes/Journal.md#monday-30062025) because of Xiao - *Meta-DSP: A Meta-Learning Approach for Data-Driven Nonlinear Compensation in High-Speed Optical Fiber Systems*

[PapersWithCode](https://paperswithcode.com/method/hypernetwork)

### Regularization

Regularization is used when model tend to overfit on the training data. In a neural network, overfitting can lead to individual weights being very large.

Two common regularization methods are L1 and L2 norm. Both add a term to the loss functions, whose goal it is to penalize large weights.

- L1 regularization (*L1 norm, Lasso*)
Calculate the additional loss term by taking the sum of the magnitude of the weights
$\mathcal L = \text{. . .} + \, \alpha \cdot ||W||$
This can lead to some of the weights being reduced to zero, which effectively makes for a sparse network.
- L2 regularization (*Ridge regression, weight decay*)
Calculate the additional loss term by taking the sum of the squared magnitude of the weights
$\mathcal L = \text{. . .} + \, \alpha \cdot ||W||^2$
This does not lead to pruning like L1 does, but penalizes larger weights more than smaller ones.

The term $\alpha$ is a hyperparameter in the range $[0, 1]$ that determines how big of a role regularization should play during training and needs to be tuned.

Other regularization methods are drop-out regularization, early stopping, data augmentation.
