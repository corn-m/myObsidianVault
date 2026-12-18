# Optimization

#### Complex valued ML

[Deep Complex Networks](https://arxiv.org/abs/1705.09792) - International Conference on Learning Representations 2018

#### 

#### Loss functions:

- MSE
- Cross entropy
- Try this implementation of a complex MSE from [here](https://github.com/pytorch/pytorch/issues/46642)
`def complex_mse_loss(output, target):`
`    return (0.5*(output - target)**2).mean(dtype=torch.complex64)`
Also look into [Nonlinear activation functions](../Knowledge/Nonlinear%20activation%20functions.md)

#### Data representation

- One hot encoding with **softmax**



#### Considerations

- Can all concepts from backpropagation be carried over to complex numbers?
For example: what about **monotonic** activation functions? Also, do **all** functions in the model have to be monotonic for the optimizer to be able to converge?
