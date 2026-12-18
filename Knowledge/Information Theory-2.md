# Information Theory

### Joint Probability

The joint probability $P(A \cap B)$ or also $P(A,B)$ describes the probability of the event that both A and B are the outcome of the respective random variables.

**Example 1**: We roll one die. Event A is the outcome being even. Event B is the outcome being $4$. $P(A)=0.5$ and $P(B) = 1/6$. Then the probability of the outcome being both even and 4 is $P(A \cap B) = 1/6$ (only the outcome 4 can satisfy the joint condition.

**Example 2**: We roll two dice. Event A is the first outcome being even. Event B is the second outcome being 4. The joint probability is $P(A \cap B) = P(A) * P(B) = 1/12$. (The variables are independent)

**Example 3**: We have a binary symmetric channel with crossover probability of $p=0.1$. The transmitted bits $X \in {0, 1}$ are sent with equal probability of 1/2. The probability of the outcome P(X=0, Y=0) is $P(X=0) \cdot P(\text{correct transmission}) = 0.5  \cdot 0.9 = 0.45$.

### Conditional **Probability**

The probability of A, given that B has occured:$P(A \vert B)$

$P(A \vert B) = \frac{ P(A \cap B) }{ P(B) }$

**Example**: We have a binary symmetric channel with crossover probability of $p=0.1$. The transmitted bits $X \in {0, 1}$ are sent with equal probability of 1/2. The probability of the received bit being one($Y=1$), given that the sent bit was one ($X=1$) is

$P(Y=1 \vert X=1)= \frac{ P(Y=1 \cap X=1) }{ P(X=1) }= \frac{ 0.5 \cdot 0.9 }{ 0.5 } = 0.9$

The conditional probability $P(A \vert B)$ can be visualized as zooming onto all possible cases where the outcome $B$ hast already been met.

![image.png](Assets/Information%20Theory-2.assets/image.png)

![image.png](Assets/Information%20Theory-2.assets/image%20(2).png)

![image.png](Assets/Information%20Theory-2.assets/image%20(3).png)













Let $X$ denote a random variable with $x \in \mathcal{X}$ denoting the outcome. The probability of $x$ being the outcome of the experiment is $p(x)$.

### Information

The **information** of the event of $x$ being the outcome of $X$ is defined as

$I(X=x) = \log_2\biggl( \frac{1}{p(x)} \biggr) = - \log_2 \bigl(p(x)\bigr) \qquad \text{[bits]}$
We measure the information in **bits**. By changing the base of the logarithm, other units can be obtained. *The less probable it is, that* $x$ *will be the outcome, the larger the information gained by observing this event.* An event that occurs with probability 100% conveys 0 bits of information.

Claude Shannon in his 1948 paper set **three axioms** that describe the information:

1. Deterministic outcomes convey no information.
2. Information content increases with decreasing probability.
3. If two independent events are measured separately, the total amount of information is the sum of the self-information of the individual events.

### Entropy

The **entropy of a random variable** $X$ is the average level of information in it's outcomes. *The higher the entropy, the higher the average information obtained by executing the experiment.* It is defined as

$H(X) = - \sum_{x\in\mathcal{X}}p(x)\log_2\bigl( p(x) \bigr) = \sum_{x\in\mathcal{X}}p(x)I(X=x)$
The maximum entropy is achieved when all outcomes have the same probability and amounts to $\log_2(M)$ if $M$ is the number of possible outcomes.



A **video** that explains some of the information theory concepts very nicely can be found [here](https://www.youtube.com/watch?v=bkLHszLlH34).
