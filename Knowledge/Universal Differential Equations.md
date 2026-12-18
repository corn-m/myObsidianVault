# Universal Differential Equations

There is a paper written by Chris Rackauckas, titled *Universal Differential Equations for Scientific Machine Learning*. It came out it 2021. According to Wikipedia, the concept called Universal Differential Equation (UDE) was introduced earlier though (I will use the term here referring to the concept from the paper).



#### Sources

Chris Rackauckas talks about the idea and explains it in this [blog post](https://www.stochasticlifestyle.com/how-to-train-interpretable-neural-networks-that-accurately-extrapolate-from-small-data/). There is a collection of examples of the software package being used on [this website](https://sciml.ai/). There is also [a talk](https://www.youtube.com/watch?v=bBH8HVEr0-A) by the author.

There is a good [Youtube video](https://www.youtube.com/watch?v=BxQEMuk9Anc) that explains the concept using the example of a mass-spring-damper system where one of the terms in the differential equation is being replaced with a neural network.



#### Explanation from the Youtube video

- We want to predict the function $x(t)$ which describes to position of a mass in a mass-spring-damper system.
- We assume that we know two terms of the ordinary differential equation that describes the system and actually has three terms:
$m \ddot x + c \dot x + k x = 0$
- Each of the terms represents a force acting on the mass $m$. Because we only know how to describe physical laws for the first and third term, and we want to predict the position $x$ of the mass, we replace the unknown term with a neural network.

![Image.png](Assets/Universal%20Differential%20Equations.assets/Image.png)

- Finally, we have to numerically integrate in order to derive the quantity that we actually try to predict (the position, not the forces).
- We find the weights of the neural network by calculating the gradients with respect to the loss between prediction and experimental/training data

![Image.png](Assets/Universal%20Differential%20Equations.assets/Image%20(2).png)

- What we obtain is a model that can make predictions about the system, based on the know parts of the differential equation and a learned term.
- Then I watched [a talk](https://www.youtube.com/watch?v=bBH8HVEr0-A) by Chris Rackauckas, who is the first author of the 'Universal Differential Equations for Scientific Machine Learning' paper.
→ I think the other video was more informative, gonna read the paper now for a bit
- But what I took from the talk was, that this framework is especially useful if you have limited amounts of data and try to use your physics knowledge in order to get accurate predictions nonetheless.
