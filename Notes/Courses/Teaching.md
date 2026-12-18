# Teaching

# June 2025 - QuNEST Training School

### MISC

- Logistic regression vs. Rosenblatt classification
Both are almost the same, with the difference that the output of a Rosenblatt perceptron is binary $\in \{-1, 1\}$ and the output of logistic regression is a probability $\in [0, 1]$. To use it in classification, we assign a threshold (often $0.5$).
- Apparently, @ can be used to do matrix multiplication in Numpy????
- Also this: 

![Image.png](Assets/Teaching.assets/Image.png)

### Useful links:

- Using the MPPI for weight calculation in linear regression:

[https://www.pmorgan.com.au/tutorials/least-squares-solution-using-the-moore-penrose-inverse/](https://www.pmorgan.com.au/tutorials/least-squares-solution-using-the-moore-penrose-inverse/)

- Linear regression using gradient descent, example $f(x) = mx + b$

[https://www.geeksforgeeks.org/gradient-descent-in-linear-regression/](https://www.geeksforgeeks.org/gradient-descent-in-linear-regression/)

### Agenda

The course for the QuNEST doctoral students contains the first three lectures from the course 34242 Machine learning for communication, as well as excercises one, two and three.

Darko will be giving the first lecture, and I will give lectures two and three as well as oversee the assignment sessions.

[Agenda.pdf](Agenda.pdf)

### Cheat-Sheet

# Exercise Cheat Sheet

- Matrix multiplication:

    $A \in \mathbb R^{m \times n}, B \in \mathbb R^{n \times k}$
→ $C = A \times B \in \mathbb R^{m \times k}$

- To check the dimensions of a matrix in numpy use

    `np.shape( mat )`

- Matrix multiplication in numpy:

    `np.matmul( matA, matB)`  ←→

     `matA @ matB`

- Matrix transpose, inverse in numpy:

    `np.linalg.inv( mat )`

    `np.transpose( mat )`

- Sign function in numpy:

    Beware `np.sign( 0 ) = 0` 

- Weight indexing:

    $w_{ij}$: from node $j$ to node $i$

## Lectures

### Lecture 1

### Lecture 2

I don't get what's going on on slide 42 with the probabilities

Also slide 45 with the ln in the error function, derivative of E



## Assignments

### Assignment 1

**Exercise 1**: Polynomial fit to $\sin(x)$

Everything works in Python, I don't think I understood the weight updated process. I think it can be explained easily using x = ax + b

The Cross Validation is still a bit messy, especially the splitting of the datasets is a bit random.

**Exercise 2**: Rosenblatt Perceptron

Does not train properly, also I do not understand the weight update process.

It would be nice to be able to see the decision boundary

### Assignment 2

Note: `np.sign(x)` returns `0` if `x=0`

**Exercise 1**: P

**Exercise 2**: P

**Exercise 3**: P

**Exercise 4**: P

### Assignment 3

Does "Random weight initialization trick" mean that we initialize the weights of the first layer randomly and only train the weights of the second layer?

→ I hope this Bishop book has all the answers (Chapter 5.1 starting page 227)

Should the neural network be trained using gradient descent with the chain rule or just the Moore-Pensore pseudo inverse?

**Exercise 2**

The notation (indexes) of the dataset change between slides and assignments



**Forward mapping neural network**

The neural network has 6 inputs (3 wavelengths, 3 powers).

It then has N_L hidden layers with N_H neurons each.

The output layer consists of 40 neurons (one for each gain channel).





3-week period in January: [https://kurser.dtu.dk/course/34242](https://kurser.dtu.dk/course/34242)





+ ## Intelligent Systems

    ### Tuesday

  - [ ] I think there are some errors with indices in the least squares slides
    - [ ] Slides 03 slide 37, first and second equation should be x2 in second summand
    - [ ] In the weight matrix, there is a y (bottom left)
  - [ ] upload the data generation file to DTU learn
  - [ ] Decide if I want to include ex3 in the solution or not
  - [ ] Decide if I want to make a template for the students into which they have to insert code in some places
  - [ ] Prepare some slides that give context to the tasks
    - [ ] Accuracy metric
    - [ ] Scatter plot for classification (slide 27)
    - [ ] Copy Darko's least squares slides
Explain that we choose the highest value in $\vec y$ as the class and that is can be seen as a measure of probability for all classes at the same time
    - [ ] Make some kind of plot that shows a new point being placed on the grid and the calculation of y = W*x, and how we assing the point to the class that has the highest value in y
    - [ ] Say that @ can be used in numpy for matrix multiplication
    - [ ] Make sure that the solution and the slides max indexes: starting x at 0 or at 1?
    + ### Exercise 1 - 09.09.2025
        - **Task 1.1 - Generate training data**
Plot a pure sine on a uniform time axis
        - Task 1.2
Sample the time from a uniform distribution in [0, 1]
Calculate the noisy sine on this time axis
Comment
        - Task 1.3
Compare $\sigma^2=0$ and $\sigma^2=0.09$.
        - **Task 1.1 - Implement gradient descent**
Implement gradient descent for the polynomial model
        - Task 1.2
Plot MSE between predictions and data as function of iteration number
        - Task 1.3
Plot the pure sine in the same figure as the prediction for a uniform time
        - Task 1.4
Use between 10 and 100 training samples. Adjust the learning rate and number of learning iterations. What is the impact of using less training samples?
        - **Task 1.1 - Implement Moore-Penrose Pseudo-Inverse**
Implement MPPI
        - Task 1.2
Plot the pure sine in the same figure as the prediction for a uniform time. Compare to the results of gradient descent.
        - Task 1.3
Increase dataset size, implement cross-validation, get all the weight vectors
        - Task 1.4
Plot the RMSE for all of the training + test sets.
        - Task 1.5
Plot the RMSE as function of the polynomial order (no cross validation). Describe how to choose a good order.

        

        - **Task 2.1 Rosenblatt perceptron for logic gates**
Implement AND, OR and XOR tables
        - Task 2.2
Sample from the AND table to create training data
        - Task 2.3
Implement Rosenblatt perceptron. Plot the MSE on training and test set.
        - Task 2.4
Repeat for OR and XOR, comment
    + ### Exercise 2 - 16.09.2025
        - **Task 1.1 Binary classification**
Generate training data and make a dataset with classes 1, 2 (80/20 split)
        - Task 1.2
Use training data and least squares method to determine **W**
        - Task 1.3
Apply the learned weights to the test data
        - Task 1.4
Count the number of classification errors
Calculate accuracy metric?
        - **Task 1.1 Three-class classification**
Make the new dataset with three classes (shuffle)
        - Task 1.2
Split data into 80/20 training/testing
        - Task 1.3
Use training data and least squares method to determine **W**
        - Task 1.4
Classify the test data
        - Task 1.5
Calculate number of errors
        - **Task 2.1 Classification with perceptron**
Create dataset with proper labeling that can be used by the perceptro (±1)
        - Task 2.2
Implement perceptron, implement learning, learn weights using the training set
        - Task 2.3
Plot the weight evolution vs. training steps
        - Task 2.4
Predict on the test set, calculate accuracy
        - Task 2.5
Count the number of errors
        - **Task 3 ?????**
