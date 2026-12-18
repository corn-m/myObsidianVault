# Research question

### More details

- [ ] Which optimzer will I use to fit the parameters?
Depends on model choice, Adam for all the NN models, matrix inversion thingy for reservoir computing, ...?
- [ ] Should I actually go into more details on the model structures? Give each one a mathematical formulation?
- [ ] References





### Structure

1. Background on the research area
2. What is the research question that I am trying to answer?
How can I maximize transmission quality without adding hardware overhead?
3. State of the art
4. Why does my research matter
5. What is/are the hypothesises
6. How will I improve upon the SOTA, what is the contribution of my research?
7. Success criteria (improved BER or other metric of transmission, but also accurate models of SOA, MRM etc., new techniques for modelling that can be applied to other devices)
8. What are the research **methods**
9. Sequence of steps / deliverables





1. Risks
2. Collaboration
3. How is the idea novel/original in addressing the problem?
4. What other questions can we answer along the way
5. What do I need to carry out the plan? What is already in place





### Thoughts

Timeline:

1. Surrogate model based on Erwan's model: comparison of different black box architectures (describe what I mean by black box: don't include physical intuition)
Model list: state space, ARX/ARMAX, CNN (Unet), TDNN, RC, FNO, transformer, Bi-LSTM, RNN
2. 



- Model the MRM "locally-accurate" → in the operating regime in which we will use it for communication
- How is the scientifically sound way to inject the parameters additionally to the time series?





- Use either numerical model as training-data-source or experimental data
- How do I find out whether the input waveforms are covering the entire necessary space of input functions?
- From Sergio:
![image.png](Assets/Research%20question.assets/image.png)
    - The main goal in data-driven modeling is to estimate the underlying dynamics of a system solely by means of its input-output relations.

### Text








