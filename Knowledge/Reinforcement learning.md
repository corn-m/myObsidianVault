# Reinforcement learning

### Material

- [1] Youtube course from David Silver (Google Deepmind) [Link](https://www.youtube.com/playlist?list=PLqYmG7hTraZDM-OYHWgPebj2MfCFzFObQ)
- [2] Sutton and Barto - An Introduction to Reinforcement Learning
- [3] Ronald J. Williams - Simple statistical gradient-following algorithms for connectionist reinforcement learning
- [4] [https://orbit.dtu.dk/en/publications/mode-mismatch-mitigation-in-gaussian-modulated-cv-qkd/](https://orbit.dtu.dk/en/publications/mode-mismatch-mitigation-in-gaussian-modulated-cv-qkd/)



+ ### Some unsorted handwritten notes

![IMG_4524.heic](IMG_4524.heic)

![rl3.jpg](rl3.jpg)

![RL2.jpg](RL2.jpg)

![RL1.jpg](RL1.jpg)

![IMG_4525.heic](IMG_4525.heic)

![IMG_4526.heic](IMG_4526.heic)



### Tutorial using the `gymnasium` package

[Policy Gradient Algorithm’s Mathematics Explained with PyTorch Implementation](https://towardsai.net/p/artificial-intelligence/policy-gradient-algorithms-mathematics-explained-with-pytorch-implementation)

Here, they use `torch.optim.SGD`, it tried replacing it with Adam but then would not get any improvement in the return! I guess SGD is what the algorithms are based on, so Adam might be doing too much stuff in the background that we do not need.





#### Environment state, agent state and history

The history is the sequency of observations, actions and rewards:

$H_t = A_1, O_1, R_1, A_2, …, A_t, O_t, R_t$ up to time t.

The next action of the agent depends on the history. Formally, the current environment state is a function of the history: $S_t=f(H_t)$.

The environment state is not necessarily visible to the agent, but the observation is.

The agent state is the information that the agent used to decide what the next action is.

A state is a Markov state, if the next state can be inferred purely by the last state. In other words, the history of states before the last state does not matter, because the Markov state contains all information that is necessary to determine the next state.
*" The future is independent of the past, given the present "*

The environment state is Markovian per definition. If we define the agent state well, it can also be Markovian. For an agent moving around in space, a state that does not contain the current velocity but only the position is not Markovian, since the next position is influenced by how the agent is moving at the current timestep. The next position could only be determined by calculating the velocity from the past positions. 

#### Components of an agent

**Policy** is a map from state to action, determines the agent's behaviour.
     Deterministic policy $a = \pi(s)$
     Stochastic policy $\pi( a \vert s) = \mathbb{P}[A=a \vert S=s]$

**Value function** is a prediction of the expected future reward. There is a state value function and an action value function.

$v_\pi(s) = \mathbb{E}_\pi [ R_t + \gamma R_{t+1} +  \gamma^2 R_{t+2} + … \vert S_t=s ] $ 

**Model** predicts what the environment will do next. The transitions model predicts the next state while the rewards model predicts the next reward.



#### Definitions 

**Return** $G_t$ is the total discounted reward from time-step $t$ on, where $\gamma$ is the discount value.
    $G_t = \sum^{\infty}_{k=0} \gamma^k R_{t+k+1}$

The **state value function for policy** $\pi$ gives the expected long term value of being in a state $s$.The expected value is calculated given that the agent follows the policy $\pi$ [2, ch. 3.7].
    $v_\pi(s) = \mathbb{E} [ G_t \vert S_t=s]$

The **action value function for policy** $\pi$ then is the expected return from following the policy $\pi$ from state $s$ after taking action $a$.

    $q_\pi(s, a) = \mathbb{E} [ G_t \vert S_t=s, A_t=a]$

The **Bellman equation** relates the value of a state to the values of its successor states. It decomposes the value function into the sum of the current reward and the value function of the successor state:

    $v(s) = \mathbb{E} [G_t \vert S_t=s] = \mathbb{E} [ R_{t+1} + \gamma v(S_{t+1}) \vert S_t=s ]$
It averages over all possible paths, weighting them by their probability. The Bellman equation can also be written in a matrix form, which leads to a direct form of solving the equation linearly for the vector $\vec{v}$ of value functions.

A **policy** $\pi$ is a distribution over actions given states and fully defines the behaviour of an agent.
        $    \pi(a \vert s) = \mathbb{P} [ A_t=a \vert S_t=s ]$
It is independent from time and only depends on the current state.

One policy A is better than another policy B, if for every state $s$, the resulting state value function of A is larger or equal to the one of B.
     $\pi_A \ge \pi_B$ if $v_{\pi A}(s) \ge v_{\pi A}(s), \forall s$
For a finite Markov Decision Process, there exists an optimal policy $\pi_\ast$ so that it is better or equal to all other policies. There can be multiple optimal policies and they all achieve the optimum value function. All optimal policies share the same optimal state-value function, denoted $v_\ast$[2, ch. 3.8].
    $v_\ast (s) = \max_\pi v_\pi (s)$

There is this Bellman optimality, which, as I understand it, means that if I am in one state $s$ and I wonder which action to take next, the optimum decision is to take the action which has the highest action value function. The Bellman optimality states, that this concatenation of greedy steps maximizes the overall return. However, the term greedy here refers not to the immediate reward, but rather to taking a greedy step in regards to the value function. The value function does not only consider the immediate reward but the sum of all future (discounted) rewards.

In order to find the optimum policy in this way, we need to calculate the value function for all possible states. We can do this in an iterative way, by setting the initial state value function to zero for all states and then updating all values in each iteration. We are guaranteed to find the optimal state value function $v_\ast$ in this way.

→ **Value Iteration**

Theorem: Principle of Optimality

A policy $\pi(a\vert s)$ achieves the optimal value from state $s$, $v_\pi(s) = v_\ast(s)$, if and only if for any state $s'$ reachable from $s$, $\pi$ achieves the optimal value from state $s'$, $v_\pi(s')=v_\ast(s')$.

    - **Iterative policy evaluation**: we calculate the state value function $v_\pi$ by choosing an arbitrary $v_0$ and applying the Bellman equation to get $v_1$, $v_2$, … iteratively.
    $v_{k+1}(s) = \mathbb{E}[ R_{t+1}+\gamma v_k(S_{t+1}) \vert S_t=s ]$
It can be shown that using this procedure, $v_k$ converges to $v_\pi$ as $k \to \infty$.
    - **Policy improvement**: say we have calculated the value function $v_\pi$ for a given deterministic policy $\pi$. If for any given state $s$, the policy takes an action $a$ but there is an action a' that has a higher action value function $q_\pi(s, a')$, the policy should be updated to take the better action $a'$.
    $\pi'(s) = \argmax_a q_\pi(s, a)$.
Again, this is is greedy in respect to the value function but not the immediate return.
    - **Policy iteration**: Once a policy, $π$, has been improved using $v_\pi$ to yield a better policy, $\pi'$, we can then compute $v_{\pi'}$ and improve it again to yield an even better $\pi''$ and so on.
    $\pi_0 \rightarrow{E} v_{\pi_0} \rightarrow{I} \pi_1 \xrightarrow{E} v_{\pi_1} \xrightarrow{I} \pi_2 \xrightarrow{E} \cdots \xrightarrow{I} \pi^* \xrightarrow{E} v^*$

### Lecture 4 [1] - Model Free Prediction

- There are two different tasks that will be discussed in lecture 4 & 5. The first one is **prediction**, where we estimate or approximate or calculate the value function, just as before. In the **control** task, we will try to derive policies that maximise the returns. Both are part of **model free reinforcement learning**.
Two methods are introduced for prediction, Monte-Carlo policy evaluation  and Temporal-Difference learning. Both methods form an estimate $V(s)$ of the true value function $v_\pi(s)$ via sampling, i.e. they let the agent run for multiple episodes and average over the results. In contrast, the methods to calculate $v_\pi(s)$ from above (dynamic programming) explore the entires state space iteratively, taking into account all possible trajectories.
- In **Monte Carlo policy evaluation**, we let the agent complete a full episode until termination. For each state, we count in how many episodes this particular state was visited and sum the total following return. The estimate of the value function of this state becomes the average of the return:

>     Every time-step that state $s$ is visited in an episode,
>
>     - Increment counter $N(s) \gets N(s) + 1$
>     - Increment total return $S(s) \gets S(s) + G_t$
>
>     Finally, $V(s) = G(s) / N(s)$

    It can be shown, that $V(s) \to v_\pi(s)$ as $N(s) \to \infty$

- The mean can also be computed incrementally after each episode.

        $\mu_k = 1/k \sum_{j=1}^{k} x_j$= \mu_{k-1} + 1/k( x_k - \mu_{k-1} )$
    $V(S_t) \gets V(S_t) + \alpha(G_t-V(S_t))$
In the above formula, we replaced $1/N(s)$ with a step size parameter$\alpha$, which leads to 'forgetting' older episodes.

- On the other hand, in **temporal difference learning**, we learn from incomplete episodes by updating $V(S_t)$ using the immediate return plus the current estimate of the value function of the next state, $V(S_{t+1})$. Below is one example of TD, called TD(0).

        $V(S_t) \gets V(S_t) + \alpha ( R_{t+1} + \gamma V(S_{t+1}) - V(S_t))$

    This way, we can update our current estimate of the value function during the episode, just after progressing to the next state and collecting the reward.

- In MC, we update our estimate by taking small steps towards the true return $G_t$. In contrast, TD updates the current estimate towards another estimate for the return, $R_{t+1} + \gamma V(S_{t+1})$. This term is called the **TD-target**.
- While Monte Carlo works only in episodic environments, temporal difference can work in non-terminating environments as well. Both approaches eventually converge to the true value functions.
- There is also an extension to temporal difference learning, called $n$**-step TD prediction**. When $n \to \infty$, this actually turn into Monte Carlo policy evalutaion. The idea here is to not only look one step into the future, but rather $n$ steps. They update the estimate of $V(s_t)$ based on the next $n$ returns and the current estimate of $V(s_{t+n})$.
In MC methods, we update our estimate in the direction of the complete return $G_t$. In TD(0), we update towards the TD-target, see above. The target in $n$-step TD prediction, also called the $n$**-step return**, can be written as
    $G_t^{(n)}=R_{t+1}+\gamma R_{t+2}+ ... +\gamma^{n-1}R_{t+n}+\gamma^n V(S_{t+n})$
If the episode ends before all $n$ steps are complete, we end up with the true return $G_t$.
- The next extension we can do to this approach is the **TD(**$\lambda$**) algorithm**. Here, we average over multiple $n$-step backups. We have to make sure that while averaging, the weights we use for each summand add up to one. For TD($\lambda$), we define the $\lambda$-return as [1]:
    $G_t^\lambda = (1-\lambda) \sum_{n=1}^{\infty} \lambda^{n-1} G_t^{(n)}$
Consider what happens to this term, when $\lambda$ goes to zero or to one. In the first case, we end up with the one-step return or TD(0), in the second case we get MC.
This $G_t^\lambda$ is a weighted average of all $n$-step returns.
- We can then use this $\lambda$-weighted average return as the target to predict the value function of a state $s$.
    $V(S_t) \gets V(S_t) + \alpha ( G_t^\lambda - V(S_t) )$



- There is some talk about bias/variance trade-off which I did not understand yet [see 1 around 50:00].
    - TD exploits the Markov property and therefore is more efficient in Markov environments. MC does not exploit the Markov property.
- Also the eligibility traces followed but I find it hard to really say what they are and so on. The way they were introduced seems to only work as an extension for TD(1), not for other procedures.
- In Lecture 5, at 1:00:39 he motivates eligibility traces in a different context, sounds interesting and reasonable
    - In TD($\lambda$), we have to wait until the end of the episode in order to update our value function. However there might not even be an end to the episode or it can take a very long time to reach it, so we will not update our weights for a long time (forward view).
So we come up with eligibility traces, that if we formulate them in the right way, we end up with value function updates that are equivalent to TD($\lambda$) while doing the updates in a backward looking way. cool!

### Lecture 5 [1] - Model Free Control

- Here we want to find an optimal policy withoug having knowledge of the whole model, but rather by sampling trajectories and learning the optimal policy from experience.
- If we want to do so by policy iteration (calculate the state value function, define the policy to act greedily towards it), we still need a model the MDP, because we need the probabilities of ending up in the next state.
\pi \prime (s) = \argmax_{a \in A} \mathbb{R}_*s^a+P*{ss \prime}^aV(s \prime)
- Acting greedily in regard to the action value function is model free
\pi \prime(s) = \argmax_{a \in A} Q(s, a)
- One problem with updating the policy greedily is that we might end up in a local optimum because we do not explore. To counter this, the $\epsilon$-greedy exploration chooses the greedy action with probability $1-\epsilon$ and a random different action with probability $\epsilon$ (the greedy action can also be chosen in this case.
It can be shown that this policy update always leads to a larger or equal state value function and therefore an improvement.
- **GLIE** (greedy in the limit with infinite exploration)

![Image.png](Assets/Reinforcement%20learning.assets/Image.png)

- **SARSA** for updating the action value function
We start at a state-action pair S, A and aim to update it's action value function $Q(S, A)$. We do so by sampling the environment, receiving the return $R$ and ending up in a new state $S\prime$, and then sampling our current policy to get the next action value function $Q(S\prime, A\prime)$. We then take a small update $\alpha$ towards the target, which is this return plus the discounted action value function of the next action value function.
    $Q(S, A) \gets Q(S, A) + \alpha (R+\gamma Q(S\prime, A\prime)-Q(S, A))$

![Image.png](Assets/Reinforcement%20learning.assets/Image%20(2).png)

    There are two conditions that have to be met in theory, so that SARSA converges onto the optimal action value function. In his lecture, David Silver says that in practive we often don't really care and it still converges

![Image.png](Assets/Reinforcement%20learning.assets/Image%20(3).png)

- Again, we can extend this SARSA algorithm to take into account $n$-step returns and go further to SARSA($\lambda$), where we average over all $n$-step returns. Before of course we have to define the $q^\lambda$-return using the $n$-step Q-return $q_t^{(n)}$
    $q^\lambda_t = (1-\lambda) \sum_{n=1}^\infty \lambda^{n-1}q_t^{(n)}$
    $Q(S_t, A_t) \gets Q(S_t, A_t) + \alpha( q_t^\lambda - Q(S_t, A_t))$
- This is the forward view of SARSA($\lambda$), and if we introduce eligibility traces here we again can get a backward view, which leads to the following algorithm:

![Image.png](Assets/Reinforcement%20learning.assets/Image%20(4).png)

- Finally there is some talk about **Q-learning**, which is part of off-policy learning. Off-policy learning means updating your own policy $\pi$ (target-policy) by learning from a different policy $\mu$ (behaviour policy). This could for example be a policy that was used in the past.
- Q-learning is off policy learning for action values $Q(s, a)$. The next action is chosen based on the behaviour policy $\mu$.
- I don't get it from the lecture really, in the book it is described via the update rule (6.6) and they also state that it directly approxiamtes $q_\ast$.
    $Q(S_t, A_t) \gets Q(S_t, A_t) + \alpha [ R_{t+1} + \gamma \max_{a} Q(S_{t+1}, a) - Q(S_t, A_t) ]$
So I guess we update the action value function $Q(S, A)$ by using the maximum return from all possible actions as a learning target.
They also state that, while the policy is not consulted in the update step, it still determines which of the states are visited and updated.



### Lecture 6 [1] - Value Function Approximation

- There are many problems in which it is not possible to store a value function for every possible state-action combination. Therefore, we will use parametric function approximators
    $\hat{v}(s, \mathbf{w}) \approx v_\pi(s)$
- Definition of **feature vector**, which is a representation of a state using a number of features. Does not have to have the same information as the full state but can reduce the state to some features that are of special interest to the RL agent.
    $\mathbf{x}(S) = ( \mathbf{x_1}(S), …, \mathbf{x_n}(S))^T$
- Then we can represent the value function as a linear combination of features.
    $\hat{v}(S, \mathbf{w}) = \mathbf{x}(S)^T\mathbf{w}$

    We can use gradient descent in order to wind the weight vector $\mathbf{w}$ that lets $\hat{v}(s, \mathbf{w})$ most closely approximate the true value function. Minimizing the (root) mean squared errors leads to the update rule
    $\mathbf{w} \gets \mathbf{w} - \alpha ( v_\pi(S) - \hat{v}(S, \mathbf{w}) ) \nabla_\mathbf{w}\hat{v}((S, \mathbf{w})$

- However, since we do not know $v_\pi(s)$, we rely on the methods from before in order to get an estimate. We can use Monte Carlo, TD(0) or TD($\lambda$).
    MC: $\Delta \mathbf{w} = \alpha (G_t - \hat{v}(S, \mathbf{w}) ) \nabla_\mathbf{w}\hat{v}((S, \mathbf{w})$
    TD(0): $\Delta \mathbf{w} = \alpha (R_{t+1} + \gamma \hat{v}(S_{t+1}, \mathbf{w}) - \hat{v}(S, \mathbf{w}) ) \nabla_\mathbf{w}\hat{v}((S, \mathbf{w})$
    TD($\lambda$): $\Delta \mathbf{w} = \alpha (G_t^\lambda - \hat{v}(S, \mathbf{w}) ) \nabla_\mathbf{w}\hat{v}((S, \mathbf{w})$
- Again, there is also a backward view for TD($\lambda$), which is equivalent and based on eligibility traces. In this case, there is an eligibility vector that has one entry for every value of $\mathbf{w}$
    $\Delta \mathbf{w} = \alpha \delta_t E_t$    with
    $\delta_t = R_{t+1} + \gamma \hat{v}(S_{t+1}, \mathbf{w}) - \hat{v}(S_t, \mathbf{w})$
    $E_t = \gamma\lambda E_{t-1} + \mathbf{x}(S_t)$
- The same logic applies to control, where instead of the state value function, we approximate the action value function.
- There is some more interesting stuff coming from slide 34 and following, but I don't want to summarize it right now

### Lecture 7 [1] - Policy Gradient Methods


