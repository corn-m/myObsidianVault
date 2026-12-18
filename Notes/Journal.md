# Journal





Link to [Daily Biznez,](Daily%20Biznez.md) [Meeting Notes,](Meeting%20Notes.md) [Lab Journal,](Lab%20Journal.md) [Simulation](Simulation.md).

### Ideas

- Make a system that has different pulse shapes for every constellation point at the transmitter, one filter for all at the receiver
- When going back to the lab to test the optimised pulse shapes:
    - record a new SOA dataset and use that one for surrogate building
    - on the same setup, use MRMs to build surrogates for that
    - on the same setup, combine both and build a surrogate mode
    - 



### Plan

- [ ] Full study of the electrical b2b signal:
  - [ ] Look at the tx and rx traces' spectra
  - [ ] Simulate multiple different filter lengths + BW limits
  - [ ] Repeat the same study with el. b2b in the lab
- [ ] Load the trained surrogates, save them again so that they can be used for inference with arbitrary signal lengths
- [ ] Re-organize my lab journals into one note/folder.
- [ ] Suggest changes to the assignments of course 34242
- [ ] Make diagram of which system the interactive eye is actually showing
- [ ] Implement PRBS polynomials for longer sequences.
- [ ] Send the updated slides to Christophe, make sure he has access
- [ ] Make interactive plot for spectrum, BER as well

### Today

- [ ] Fix timing recoverer (also finish reading the Oerder-Meyr paper)
- [ ] Interactive plot: go through sequence again, the square law is being applied in the wrong place
  - [ ] Ask myself: which physical quantity do the signals actually represent?

### Thursday 17.12.2026

Apply the 3B1B visualisation of a the outcomes Xi sampled from a probability distribution with the probability P(Xi=xi) being bars with that width on the unit interval [0,1]. Use that for understanding maximum likelihood, then the ML criterion for timing recovery

I ran the interactive eye-diagram plotter with a signal that was generated at 2sps and the upsampled to 8 sps after the pulse shaper. I could not find a set of transmission parameters that made the timing recovery break. I then went back to and looked at the eye diagrams of the electrical signals and saw this:

![Image.png](Assets/Journal.assets/Image.png)

![image.png](Assets/Journal.assets/Image%20(2).png)

Aligning the first eye opening at t=0*Ts so that the eye is perfectly centered on that vertical line leads to the second eye opening being too far on the right (too late). When I align the eye openings at 1.0*Ts, the left opening is not aligned anymore. I will need to consult Francesco on this.
I made an interactive spectrum analyser as well, what I think is very cool about it is the fact that I can drag the slider for fiber length and see the spike caused by chromatic dispersion coming into the signals bandwidth, just like Alan demonstrated the other day.
After that I started to play around with Github Copilot CLI a bit, to see what it would say about my code. I have not really determined a useful way to interact with my code through this interface, but it is nice to get started. I also exported all my notes from Craft as markdown files, then opened them in Obsidian. There, I think using an LLM to create tags and links between the notes makes a lot of sense and should be quite easy. I could then also add papers and have them automatically summarized in a markdown file.
### Wednesday 16.12.206

Tried all day to fix the timing recovery in the frequency domain. I realised, that since I am only looking at real valued signals, the component at $f=-1/T$ will be the complex conjugate of the one at $f=+1/T$. I therefore do only have to take into account the one at a positive frequency. The class is now more in line with the paper by Oerder & Meyr. On simulated data, it works really nicely. I added it to the interactive plot, and I keeps the symbol timing aligned very accurately, even with strong noise or other impairments. When trying on real data though, it fails. I tried it on the electrical back to back signals from the No-SOA dataset, and it does not work, it always underestimates the actual time shift. I have made sure that I look at the spectra of the experimental signals. I can see the component/peak at 1/T. Still, the timing recovery is off. It must have the wrong phase.
The only thing that comes to mind right now is that maybe it is because of the signal generation at 2sps and the short filters. I should try to make a simulation that does exactly this, to see whether that breaks the timing recovery.
### Tuesday 15.12.2026
I got accepted for OFC, oral presentation. The MRM chip that Pierre and me broke in spring, and which has been sent for repackaging, will not be back to DTU before the end of March 2027. I will therefore not be able to use it for an experiment together with the SOA. Can I get a useable MRM somewhere else?
I really want to apply the surrogate modelling methods to the MRM and the SOA+MRM system as well. I should carefully push for getting a MRM to DTU.
Had a supervisor meeting, only Alan and Darko were there (apart from my very self). Alan wants to hand in his thesis before Christmas and is off to Japan on 3rd January. He suggested to use very long PRBS sequences in the future (order ≥23) in order to avoid patterning effects. Darko wants me to start working on online optimization as soon as possible, but agrees that we should finish this project on surrogate based optimization first. Nevertheless, it could be good to involve Svitlana early on, maybe I can even use her methods for finding the right MZM bias etc. Another point that Darko brought up is that I should train on cross entropy by using one-hot encoding.
We also talked about transmitting the signals over some distance of optical fiber, rather than back2back only. While it would be interesting to have the fiber length as an auxiliary parameter of the surrogate models, this would require a substantial amount of extra work. Therefore, we decided to build surrogate models for two to three different transmission distances, e.g. [ 0, 2, 10 ] km. I think that makes the project more relevant and is quite doable, since I can re-use the entire workflow.
In the next couple of weeks, I will thoroughly prepare the experiment. That means getting the entire workflow ready, so that I only need to record the data and push it through my pipeline, once the experiment is properly set up.
### Monday 14.12.2026

What is the overarching goal right now? What can I do today, in order to get closer?

Wrote an outline for the journal paper.

Also talked to Christophe, both about the timeline I made on Friday and about my ideas for the journal paper.

### Friday 11.12.2026

Put some more things into the interactive simulation. I now consider it done. I also made a timeline from now until the end of my PhD.

### Thursday 10.12.2026

Worked on my DFE, seems finished now. The below graphs are generated by employing the equalizers at 2sps.

![image.png](Assets/Journal.assets/Image%20(3).png)

![image.png](Assets/Journal.assets/Image%20(4).png)

Looked at the timing recovery again and (accidentally) found out that it does not work as expected:

![Image.png](Assets/Journal.assets/Image.png)

Okay okay, the above one was generated with a batch size of 1, the following with 128:

![Image.png](Assets/Journal.assets/Image%20(2).png)

Well actually, I introduced an artificial shift and looked at the angle that the timing recoverer produces. In batch mode, the shift is calculated from the mean of these values, which clearly does not work. Will have to investigate further next week.

![Image.png](Assets/Journal.assets/Image%20(3).png)

Finished coding up the interactive eye diagram on the Flixbus. I'm kinda proud, because it works really well. Let's see how it behaves once I run it on the HPC via ssh. The next things to add would be a MZM bias and Vpp, later the SOA (see ToDo list above).

### Wednesday 09.12.2026

Checked how the different possibilities of downsampling compare:

![image.png](Assets/Journal.assets/Image%20(5).png)

I went on to implement my own DFE, using claude to guide me. This seems to be a workflow that works well for me, because I do not trust LLM-code blindly. This also makes the code look similar to the style I write in. The next step will be to implement the train function. Claude already produced the code, I now have to understand and review it and possibly make changes.

### Tuesday 08.12.2026

The freq. domain timing recovery works very well with simulated signals. In the case of actually recorded signals (no-SOA case), the eye-diagrams from below can be observed. The left eye is the output of the freq. domain timing recovery. The right eye is the output of an additional, learnable timeshifter.

![Image.png](Assets/Journal.assets/Image%20(4).png)

Started to implement a DFE. Basically, I copied the code for that from Edson (OptiCommPy) and made an interposer for it to work with Pytorch. Seems to do something, although I really haven't looked at what actually happens under the hood. Currently, it only takes a single signal. Also, the constellation is hardcoded, among other things that need to be changed. I think the approach is ok, wrapping Edson's DFE into a pytorch based class and learning the filter taps at init(). I could also just use Edson's code to get the feed forward and feedback coefficients, then use some pytorch implementation for the forward pass. That would maybe also allow for gradient backpropagation, although I am not 100% sure about that given that we have a feedback loop. Claude can probably implement this.

I am seeing an error floor that I do not have an explanation for at the moment.

![Image.png](Assets/Journal.assets/Image%20(5).png)

### Monday 07.12.2026

Worked on frequency domain timing estimation. Implemented a component that is able to recover a shift of up to 2 samples (@8sps), have not tried it on lower sampling rate signals.

Talked about lab arrangement. I have now booked a table (that I will have to share with Christian Saggau for some of the time). All equipment will have to be moved over to that table. Software to control all the devices will have to be installed on my laptop.

### Friday 04.12.2026

Had a meeting with Alan, who managed to get the eye diagrams much cleaner (using a 2sps FFE). We discussed the pulse shaping I used in the data collection, and I realized that the FIRs have 15 taps only, for both 0.5 and 0.1 roll-off. I think that is a very low number, and I already saw in the simulated system, that short filter have a big negative impact on BER.

I then started to recreate this in simulation in `notebook.ipynb`, so far it is not as obvious as in the simulations that Alan did during the meeting. I should also plot the spectrum of the actual TX signal that I used in experiment. 

Also talked to Pierre about the experiment, he will be using most of the table for the next months, however almost all of the equipment that I need will not be used by him. Meet with Francesco on Monday to discuss this further.

### Thursday 03.12.2026

Schedule a meeting with Christophe to talk about simulation details.

Put OSNR on slides

Discussed the eye diagrams, also the ones for the electrical signal, both with Darko and Francesco. From the electrical ones, it seems like there is a bandwidth limitation. The MZM might also not be driven in the right biasing/peak-to-peak configuration. Francesco suggested that I simulate both these impairments and try to fit the recorded signals to it, just to understand all these impairments better and to be ready to look out for them in the lab.

Opened a new jupyter notebook called `simulate_experimental_impairments`. I will implement a simulated commsys with sliders that allow me to play with the parameters, like bandwidth limitation and later modulator bias and Vpp.

What do I need for that?

- Slider functionality and immediate plotting (using plotly I think)
- A commsys class that can work with the slider variables (not sure if class attributes can be changed using the slider, maybe work with setter functions)

What does the commsys contain?

- Stage 1: symbol source, upsampler 8sps, pulse shaper (variable alpha), bandwidth limitation (variable BW)
- Stage 2: add noise source (variable amount), photodetection, matched filter (same alpha as PS, needs to be updated, maybe just use the same filter)
- Stage 3: add Mach-Zehnder (variable bias, Vpp)
- Stage 4: add SOA

### Wednesday 02.12.2026

Wrote an email to everyone to explain the slides that I shared, which contain a lot of eye-diagrams. Also made BER curves for the noise-averaged case, in which the BER increase vs. SOA input power is much more clearly visible.

Took Edon's Gardner clock recovery class from OptiCommPy. It works, also with torch tensors, however it takes incredibly long for the sequences that I use in the test datasets. Impractically long, especially for optimisation. Don't really know what to do about that.

I wonder whether there is some drift in the signals, or whether it is enough to find one scalar timeshift for the entire signal.

### Tuesday 01.12.2026

Re-run the SER/BER curves. Check against theory. Find good noise level for the surrogates. Document, then go on with the actual surrogates.

I was wondering why there is this error floor in the experimental no-SOA data, and why it changes with the roll-off factor of the RRCs. On the left hand side, the BER is dominated by AWG noise. Then, as the noise influence gets less important, my hypothesis is that it is a bandwidth limitation that sets the lower limit for BER. A signal with roll-off factor of 0.1 occupies less bandwidth than one with 0.5, which would explain the below curves.

![image.png](Assets/Journal.assets/Image%20(6).png)

It would make sense to have a train-test split in the no-SOA-data `BER_reference` class. Right now, I am training the FFE/FIR on all symbols, to then use the same data to calculate BER.

Also I should start collecting the trained `state_dicts`, so that I can start comparing trained params.

### Monday 30.11.2026

FIR filter length was giving me trouble. Lower roll-off factor generally means longer tails on the filter response, so now I set all RRC filters to length 128 symbols.

Another thing that was messing with my simulated BER curves was the rescaling. I think the output of the matched filter had zero mean, but the targets of the optimization were strictly positive. The FFE did not have a built in bias, it could only apply one indirectly through the FIR weights. Now it also has a learnable bias.

Before I realized that the filter length might pose a problem, I changed the way that the signal power is normalized before adding noise: before, the signal was rescaled to [-1, 1] before setting the signal power, now it is being scaled to [0, 1]. Then the signal power is set and noise is added. This way, the signal is positive in the following.
Even with the longer filters, I need to keep this positive rescaling, which I really don't like because it is not consistent with the definition of signal power (I think). In practice however, setting the signal power in the end is just a multiplication with a scaler, so that should not matter too much.

Maybe I should try and get some time with Francesco or Christophe to discuss these things.

### Friday 27.11.2026

- Talk to Francesco about the curves
- Consider relationship between SER and BER with Gray coding
- Go over simulative system again, make sure I know whats going on.

Apparently, an rrc-$\alpha$ of 0.1 will produce some errors, even if there is no noise, while a value of 0.5 goes through perfectly. Longer filter lengths also seem to help

### Thursday 26.11.2026

Using the non-SOA dataset, without noise-averaging and with just optimizing the 1-sps FFE, I can see the **BER** curve beautifully following the **SER**-theory curve. Curves for all prbs orders look very similar. However, the fact that the experimental lines are BER and the theoretical one is SER gives me some headache.

![Image.png](Assets/Journal.assets/Image%20(6).png)

![Image.png](Assets/Journal.assets/image%20(7).png)

Below, I use $\alpha$=0.5. The dashed lines are theoretical SERs. There is no square law being applied. I am just not able to fit the BER curve, while the SER seems to work in the low power region. The only thing I do, in the system that simulated the below curves, is add a fixed amount of noise, and then sweep the rx power.

![Image.png](Assets/Journal.assets/image%20(8).png)

### Wednesday 25.11.2026

FFE was implemented for the surrogate-based BER calculation yesterday. Implemented it in the `BER_reference` notebook as well, by splitting up the `get_BER_from_datapoint` function.

I have not been able to explain the BER floor of ~3e-3 in the no-SOA dataset. It does not seem to come from transient behavior of the FIRs, I checked that by removing some symbols left and right. In the experimental setup, I was modulating the laser with the MZM, using full swing. Then into the EDFA, VOA1+OBPF, skip the SOA into the VOA2+OBPF, then photodiode

All 6 datapoints were recorded in a span of 20 minutes.

I just saw that the dataset also contains the electrical signals, **maybe I can learn something from them tomorrow**

*The SNR at the EDFA output is constant. I assume that the amount of* 

From the dataset that has no SOA (note that the x-axis now is the received optical power):

![image.png](Assets/Journal.assets/image%20(7).png)

![image.png](Assets/Journal.assets/image%20(8).png)

### Tuesday 24.11.2026

![Image.png](Assets/Journal.assets/image%20(9).png)

![Image.png](Assets/Journal.assets/image%20(10).png)

![Image.png](Assets/Journal.assets/image%20(11).png)

![Image.png](Assets/Journal.assets/image%20(12).png)

Comparing different models, $\alpha = 0.5$

![Image.png](Assets/Journal.assets/image%20(13).png)

![Image.png](Assets/Journal.assets/image%20(14).png)

![Image.png](Assets/Journal.assets/image%20(15).png)

![Image.png](Assets/Journal.assets/image%20(16).png)

![Image.png](Assets/Journal.assets/image%20(17).png)

### Monday 23.11.2026

The problem with the saved surrogates spitting out nonsensical outputs was that I reshaped the aux-parameters wrongly. The optical input power was being copied into both columns, overwriting the injection current.

I do get very different results for all models. The qualitative trends seem to be all right, with the BER increasing for higher injection current and the curve flattening slightly towards higher powers.

![image.png](Assets/Journal.assets/image%20(9).png)

![image.png](Assets/Journal.assets/image%20(10).png)

![image.png](Assets/Journal.assets/image%20(11).png)

Next I will have to be able to get more consistent BER readings from the recorded data, at the moment it is very jumpy:

![image.png](Assets/Journal.assets/image%20(12).png)

### Friday 20.11.2026

I need to extract the BER curves from the test-dataset that I recorded in the lab. The current approach was written in a chaotic way. There surely is a smarter way to do this, maybe something that involves saving intermediate results or signals so that it can be repeated later. First, I want to get the BERs for a system without FFE. Maybe the PAM2 data can be helpful to start with.

The only model that works to some extend is the Agrawal model. I am afraid that the other models now have a baked-in dropout. In the communication system, comparing the surrogate input and output waveforms, the signal does not make any sense for FiLM and LSTM. For FIR-NN, it looks noisy, but I believe that comes from the dropout. The Agrwal + HN is also pretty off, although closer to the actual waveform.

I guess that means I have to go back to the training notebook. While I am at it, I should make the signal length variable before saving, so that I am not limited to 256 samples signal length. 

Also, the BER calculation from the test dataset still looks like shit.

### Thursday 19.11.2026

I need to show the effect of end-to-end optimization on a point to point fiber link that employs an SOA. I have a surrogate that models a good part of the link (laser + modulator, SOA, photodiode). I know the expected bit error rates from this setup, because I recorded them in the lab. 

Today, I need to build a simulator for the entire link that matches the expected bit error rates. That includes the signal generation, feeding the TX signal through the surrogate and then the RX-DSP. The simulator will be used to generate tx symbols and the resulting rx samples (before hard decision). Those can be used to either optimize the system's parameters (minimise MSE between TX syms and RX samples) or to predict BERs. Every inference will receive an optical SOA input power and SOA injection current.

1. Adapt the simulator to
`forward()` returns tx symbols, inds and rx samples
`get_BER()` performs the symbol decisions and counting
`optimize()` minimizes MSE
2. Using TX and RX DSP like in LAB_BER_counting, calculate BERs as fct(PSOAin, I_inj) and fit the additive noise power to match those
3. Optimize FIRs in TX and RX

### Wednesday 18.11.2026

Cannot call `model.eval()` on models that I load from disk. I have not been able to figure out whether the dropout layers are still active in the loaded models. One way to find out would be to get the nmse for all models. Alternatively, I could look at the predictions of the Agrawal hypernet, but if the dropout is deactivated in those, that does not guarantee the same thing for the other models.

Signal length should be added to the parameters that have "flexible-shape" during model saving.

### Tuesday 17.11.2026

Doing a literature review of short reach optical links that use SOAs, using (site.ai). The first source that I am reading the summary of is about metro-access networks. The use one SOA for each wavelength, in order to avoid cross gain modulation and four-wave mixing. I find this very interesting, as I have been wondering about the limited gain that SOAs can provide when using multiple WDM channels.

### Monday 16.11.2026

First day back after my holiday. Preparing my supervisor meeting for tomorrow (handwritten notes).

I plan to write a journal paper next. Today I started to get an overview of what that paper's message should be or could be. Working on this, it is really important to me have a plan laid out. In the past I have often started my working day without a clear goal in mind, and have just worked on things that popped up in my head. Now, I want to have a much clearer agenda with intermediate goals. I hope that this will enable me to get to the end goal in a straight line.

### Saturday 10.10.2026

Learning about hyperparameter optimization and regularization, which go hand in hand with each other.

- There is L1 and L2 weight regularization, which penalises large magnitude weights (L1) or large squared magnitude weights (L2)
- Using `AdamW` in pytorch instead of `Adam`, there is a more sophisticated version of weight decay implemented, which decouples the momentum of SGD and the decay of the weights. [stackoverflow](https://stackoverflow.com/questions/64621585/pytorch-optimizer-adamw-and-adam-with-weight-decay)
- Using a smaller batch size increases the level of noise in the gradients. This can lead to regularization
- Early stopping explained nicely in [this video](https://www.youtube.com/watch?v=CODw8292uqE), [this post](https://www.geeksforgeeks.org/deep-learning/how-to-handle-overfitting-in-pytorch-models-using-early-stopping/)
- I confused *pruning* with *dropout*.
Pruning is done to remove the least important N% of a model's weights, for example by calculating the L1 norm and removing the smallest weights
Dropout are layers that randomly block inputs from passing through. In pytorch, they outputs are automatically scaled during training, so that no rescaling is necessary during inference. It is just necessary to use model.train() and model.eval() to register trianing and inference mode.

### Wednesday 30.09.2026

> `\ait-pdfs.win.dtu.dk\Services\ELEC\comm\CoherentTransmission\Experiments\Cornelius 2026 SOA surrogate modelling\OpticalSurrogateModelling\data_loaders.py:194: UserWarning: Creating a tensor from a list of numpy.ndarrays is extremely slow. Please consider converting the list to a single numpy.ndarray with numpy.array() before converting to a tensor. (Triggered internally at C:\actions-runner_work\pytorch\pytorch\pytorch\torch\csrc\utils\tensor_new.cpp:256.)`
>
> `return signal, torch.tensor([alpha], dtype=torch.float)`

![Image.png](Assets/Journal.assets/image%20(18).png)

[https://www.keysight.com/us/en/assets/7121-1092/brochures/Infiniium-UXR-Series-Oscilloscopes.pdf](https://www.keysight.com/us/en/assets/7121-1092/brochures/Infiniium-UXR-Series-Oscilloscopes.pdf)



### Friday 28.08.2026

Meeting with Francesco. We discussed the experimental setup.

Francesco suggested I investigate why the ODE solver surrogate model has any modelling error at all if the training data is generated using the same ODE.

Concerning a mathematical notation, Francesco mentioned that I am not looking at dynamical systems, since the operating condition does not change while the signal is being forwarded through the system, hence the one-step-ahead prediction does not translate 100% to my system.





+ ### Tuesday 25.08.2026

    Yesterday Alan told me that their DSO had broken down and he will not be able to record any more training signals.

    Supervisor meeting.

    Alan said he has a second tabletop SOA that he could ship over to us. Also he has a second DSO (which he described as worse) that he might be able to use to capture more traces.

    We agreed that I should book some lab time and equipment so that I can actually carry out the gathering of experimental data myself. I will proceed with that this week, starting the experiment on 7th of September. I will have to consult Francesco on this as well to find out which SOA we have at DTU.

    Maybe I could start the experiment with our SOA if the one from Alan does not make it here on time, then switch to his one later on.

    Alan might come to DTU to help me with the experiment.

    In other news, we talked about generalisation, overfitting and regularisation. In order to make sure the models (especially the black box models) do not overfit to the training data, some regularization methods might be necessary. The first step of course is to find out whether my models are actually overfitting in the first place. In order to do so, Isidora suggested I track the validation error (MSE) along side the training loss (also MSE), at every epoch. If the model is overfitting, the training loss should go down further while the validation loss would go up again.

    I tried really quick and could not see that for my models. However I should track the validation error also in future optimization runs.

    Isidora suggesed drop-out for neural network regularisation. Darko suggested reading page 12 in the System Identification (Theory for the user) book for the scaling of the parameter count vs. validation error (or somehting)

![IMG_5669.jpeg](IMG_5669.jpeg)



### Monday 24.08.2026

Did not get the BER estimation to work yet. The last fault I found was that the `components.PAM_detector` returned the indices of the symbols rather than the actual symbols.

### Friday 21.08.2026

Started writing some code to estimate BERs using the trained models. I will have to find the right amount of noise to add by using the experimental data without the SOA.

Then the current problem is the detection of the symbols from the received signal. Scaling is messed up. I need to find a way to rescale the received, downsampled signal, so that it fits the constellation without training, i.e. deterministicaly. The signal that leads to the downsampled signal comes out of the SOA and is always scaled to the range [0, 1]. To find the correct scaling factor, I could not add any noise, and then rescale the tx signal without any distortions to [0, 1] and then find the scaling factor that leads to zero errors.

### Thursday 20.08.2026

Tried some different configurations for the input and output converters in the surrogate wrapper. The results are listed below. The FIR-NNs in [1, 2, 3, 4, 5, 6] had 1 hidden layer an 32 in- and outputs. In [7, 8], the FIR-NNs have 2 hidden layers. I used all available datapoints from samper_train. In [9, 10], the FIR-NN has 16 in- and output and 1 hidden layer. In the models that employ a MZM, the learned MZM is still very similar to before. In all cases, the FIR-NN does **not** use the signal power as an aux-parameter


`1 [MZM] -> Agrawal -> [FIR] with 133 optimizable parameters              | 2.90e-03 loss | -21.08 dB NMSE`
`  [MZM] -> Agrawal -> [FIR] with 133 optimizable parameters              | 2.74e-03 loss | -21.30 dB NMSE`
`2 [FIR-NN] -> Agrawal -> [FIR] with 3283 optimizable parameters          | 2.37e-03 loss | -21.92 dB NMSE`
`  [FIR-NN] -> Agrawal -> [FIR] with 3283 optimizable parameters          | 2.31e-03 loss | -21.88 dB NMSE`
`3 [MZM] -> Agrawal -> [FIR-NN] with 3158 optimizable parameters          | 3.04e-03 loss | -20.71 dB NMSE`
`  [MZM] -> Agrawal -> [FIR-NN] with 3158 optimizable parameters          | 2.51e-03 loss | -21.56 dB NMSE`
`4 [MZM, FIR-NN] -> Agrawal -> [FIR] with 3285 optimizable parameters     | 2.53e-03 loss | -21.58 dB NMSE`
`  [MZM, FIR-NN] -> Agrawal -> [FIR] with 3285 optimizable parameters     | 2.53e-03 loss | -21.63 dB NMSE`
`5 [MZM, FIR-NN] -> Agrawal -> [FIR-NN] with 6310 optimizable parameters  | 2.19e-03 loss | -22.21 dB NMSE`
`  [MZM, FIR-NN] -> Agrawal -> [FIR-NN] with 6310 optimizable parameters  | 2.30e-03 loss | -22.06 dB NMSE`
`6 [FIR-NN] -> Agrawal -> [FIR-NN] with 6308 optimizable parameters       | 2.16e-03 loss | -22.25 dB NMSE`
`  [FIR-NN] -> Agrawal -> [FIR-NN] with 6308 optimizable parameters       | 3.05e-03 loss | -20.89 dB NMSE`
`7 [FIR-NN] -> Agrawal -> [FIR-NN] with 11012 optimizable parameters      | 1.99e-03 loss | -22.69 dB NMSE`
`  [FIR-NN] -> Agrawal -> [FIR-NN] with 11012 optimizable parameters      | 2.10e-03 loss | -22.39 dB NMSE`
`8 [MZM, FIR-NN] -> Agrawal -> [FIR-NN] with 11014 optimizable parameters | 2.05e-03 loss | -22.45 dB NMSE`
`  [MZM, FIR-NN] -> Agrawal -> [FIR-NN] with 11014 optimizable parameters | 2.11e-03 loss | -22.34 dB NMSE`
`9 [FIR-NN] -> Agrawal -> [FIR-NN] with 3204 optimizable parameters       | 2.12e-03 loss | -22.38 dB NMSE`
`  [FIR-NN] -> Agrawal -> [FIR-NN] with 3204 optimizable parameters       | 2.17e-03 loss | -22.25 dB NMSE`
`10[MZM, FIR-NN] -> Agrawal -> [FIR-NN] with 3206 optimizable parameters  | 2.39e-03 loss | -21.89 dB NMSE`
`  [MZM, FIR-NN] -> Agrawal -> [FIR-NN] with 3206 optimizable parameters  | 2.52e-03 loss | -21.71 dB NMSE`

### Wednesday 19.08.2026

Started to work on a `surrogate_models.Sequential` class in order to chain surrogate models and pass forward the `aux_params` along with the signals. It does not work properly yet. The fitting result is different when I use the Sequential class instead of directly adding the `mzm` and `FIR`, also the modules do not show up when I print the model structure (see below).

![Image.png](Assets/Journal.assets/image%20(19).png)

### Friday 14.08.2026

I was a bit hectic in the end of the day. I took the Agrawal model and slapped a trainable FIR filter on each side. Not a lot of success yet, I am reaching -6 dB validation error with the experimental dataset.

Finished pre-processing the data set. When using it to train all different models with 256 training samples, I see that the black box models suddenly outperform the gray/white box models. With the FIR filters, I am between 1 and 2 dB better.

### Thursday 13.08.2026

Continued with Alan's dataset. I have now established the workflow for loading tx and rx traces, extracting the periods from the rx signal, averaging all the periods in one take and also averaging the takes, resampling the tx signal and aligning tx and rx signals. This is for one take only.

Tomorrow I will have to implement these things:

- The loop over all 100 IDs
- The signals often still are slightly misaligned, like by one to five samples. Later, I will have to slice the signals into samples of length 256. In order to remove this last misalignment, I want to first slice the signals into samples of length 256+2N, align TX and RX again on this smaller scale, and then cut away the padding of 2N in order to reach a length of 256 samples.
- The packaging of the samples into a dataset together with the aux_params

### Wednesday 12.08.2026

Exploring the data that Alan sent this morning:

- The files `dataset.npz` and `data_summary.csv` go hand in hand
They contain 300 entries. The summary contains the columns:
    id | soa_temp_c | soa_current_ma | soa_pin | ber | snr_db | period_id
- The folder `rx` contains many csv files. They have the names `ID-N-Take-M.csv`, where `N` ranges from `0` to `99` and `M` is either `0` or `1`.

    The rx files contain a table/array of length 1 599 999 samples.

- The folder `tx` contains many csv files. They have the names `ID-N-S.csv`, where `N` ranges from `0` to `99`  and `S` is one of [`bits`, `pulse`, `samples`, `symbols`, ` `].
The shapes are:
    - bits: 65 535
    - pulse: 100
    - samples: 65 535
    - symbols: 32 767
    - no name: 65 535



### Tuesday 11.08.2026

I started to make new dataset in which the input signals are normalized. This is for me to have a better overview. All the models that need the signals to be scaled correctly (Agrawal, Agrawal + HN, ODE) will now get a rescaling to the actual signal power.

I ran into a problem with those models not being able to work properly with this rescaling. The problem was the scaling range: [0, 1] messes with the signal power. The below image shows what happens when I generate a signal $a(t)$ with some power, scale the signal to the range [0, 1] to obtain $b(t)$ and the rescale this signal to the same power as $a(t)$. Both signals have the same power!

![image.png](Assets/Journal.assets/image%20(13).png)

I therefore decided to use [-1, 1] as the new range for all signals, input and output!

### Monday 10.08.2026

Supervisor meeting

I tried to optimize the FIR-NN model. I tried a lot of different configurations in order to minimise the validation NMSE and the number of trainable parameters. I saw that the model can get to a validation NMSE below -17dB. I reduced the input and output sizes. However, I could not find any configuration that significantly reduces the number of parameters while keeping the performance. It seems like three layers of size 48 are necessary. Also changing the hidden activation from LeakyReLU to Tanh does not have any measurable impact.

### Tuesday 04.08.2026

To use MLflow:

    - Use windows terminal to connect to the hpc via ssh
    - on the login node, actiavte `corn_env` run `mlflow ui --port 60597`
    - Open browser with `http://127.0.0.1:60597`

### Thursday 30.07.2026

Analysing the results of my study: validation NMSE vs. number of samples used for training:

Figure: *Minimum NMSE after 10 fitting runs:*

![Image.png](Assets/Journal.assets/image%20(20).png)

Figure: *For a fixed numer of training samples, how much do the NMSE and final training loss spread?*

Figure: *Number of trainable parameters per model*

![Image.png](Assets/Journal.assets/image%20(21).png)

![Image.png](Assets/Journal.assets/image%20(22).png)

Observations:

    - I do not see the expexted trend (falling NMSE with larger number of samples) except for the LSTM and FIR-NN models.
Possbily is visible for even lower number of samples. The LSTM and FIR-NN have loads of parameters, so that might explain why they need more data than other models.
    - There is quite a big spread in convergence for [ FiLM CNN, Agrawal+HN, Agrawal]. The ones that converge more reliably are [RNN, LSTM, FIR-nn]. These last three have a lot of parameters actually.
I feel like I need a better set of training parameters, and different learning rates for different models. Esecially the ODE solver cannot run with the same learning parameters as the other models.

### Wednesday 29.07.2026

I realized today that the `Gbar` parameter in `components.SOA_Agrawal_lumped` was actually taken to be linear instead of in dB. Changed that, I'm not sure whether this changes anything in other contexts that the one I was working in today.

### Thursday 23.07.2026

Running the LMS fitting of the RC model multiple times would give me varying values of validation NMSE. I made sure that the reservoir forward pass and all other operations are deterministic. It seems that the one-step-weight-calculation is not deterministic, according to copilot. Tiny floating point differences can lead to different results. I switched to using `torch.linalg.lstsq`, which takes much longer for many nodes but always gives the same validation NMSE, and also the lowest that I have seen so far for RC.

### Wednesday 22.07.2026

Implemented a reservoir computing models, namely an echo state network (ESN). I used the reservoir from `pytorchesn` but I was not happy with the fitting in there (i.e. didn't get it running) so I resorted to using the reservoir only and implementing the linear readout layer myself. I however forgot to add a bias but will do that tomorrow.

This now does work, but it uses a lot of memory, since for the LMS fitting of the weights (see lecture slide below) I have to mulitply two huge matrices. The readout layer uses the same weights $W_\text{out}$ for every individual sample. Therefore the $\phi$ matrix has length batch_size * L_signal. I achieve that by flattening the output of the reservoir (it has shape [ batch_size, L_signal, N_nodes ] before that) in the first two dimensions.

Well when I try to pass 100k samples of lenght 256, that is a lot of numbers. However with the direct inversion LMS approach, there is no way around this. I should talk to Francesco about this, once he is back from holiday (in three weeks). I could also consider reducing the accuray by using `float16`.

What I have not really tried yet is optimizing the density/sparsity of the reservoir and other hyperparameters like the number of nodes.

![IMG_5328.heic](IMG_5328.heic)

![Image.png](Assets/Journal.assets/image%20(23).png)



### Tuesday 21.07.2026

Vanilla RNN achieved 0.86% NMSE after 3000 epochs of training, lr=0.01 with scheduler. The hidden state has dimension 32 and the input sample is concatenated with the input power in dBm. Hidden activation is Sigmoid.

I then used the RNN class that is buikld into pytorch and that one is much much faster and comes to the same result. Using 2 layers in the RNN i get down to 0.76% (after 6000 epochs).

### Monday 20.07.2026

In the FiLM-CNN, adding more channels seems to improve performance quite a lot. I trained for 30.000 epochs using 64 hidden layers and kernels of size 21 and got the validation NMSE down to 0.75%.

### Friday 17.07.2026

I see that training the lumped + HN model can be trained further and further to improve performance. I have now trained it for around 20.000 epochs and get a NMSE of 0.20 %, where before my best was 0.71 % with the same architecture.

Implemented the FiLM layers and the CNN+FiLM network. Could get the NMSE down to 1.17 %, using tanh as the CNN hidden activation. I get a similar result for sigmoid. When using FiLM layers, I don't think it makes any sense to have ReLU as activations, because that limits the capabilities to modify the output of the activations.
I have not really played with all the dimensions of the networks.

### Thursday 16.07.2026

Meeting with Francesco

> Discussed my OFC submission timeline, I wanted to find out whether it is detailed enough. He suggested I write more mathematical formulations on what the models model. Apart from that he did not have any complaints.
> He said that you write the story once you have the results. And that you should have an idea of what results you need. So the results is what I have to go for first.
>
> Generally, having a consistent mathematical notation of input signals, output signals, parameter etc. would be really helpful so it is consistent over publications and also for my thesis finally.
>
> To the slide that has diagrams of the synthetic dataset generation + what the models try to model, I should add the mathematical notation. And then also make a slide that shows how it is different from the modelling with experimental data.
>
> Since we use normalized signals, we are not modelling the actual amplification, but rather the distortions of the waveform. This is and important distinction that I should note in the final paper.
>
> Francesco commented that using the instantaneous power does not make sense because of the timescales: the carrier density, which determines the amplification characteristics, changes on the timescale of the carrier lifetime $\tau$ while the instantaneous signal power changes with $T_S$ which is the symbol duration. He generally said I should always consider the physics.
>
> Oversampling rates are important, and at one point I should consider them in more detail. The experimental data will have a fixed sps rate and I will have to try my models with simulated data of the same oversampling rate at one point.
>
> Finally, we talked about physical models vs. black box models, I said that I lost my hope in physical models, Francesco argued that black box models are inherently worse because they always are made from finite data and can only capture whatever information this data contains. Also, their outputs are not necessarily physical quantities. I added the thought that physical models can extrapolate better.

### Wednesday 15.07.2026

Today I will be reading reading reading. What I like to learn more about is how to condition neural network models with auxiliary parameters.

I came across the term sequence transformation and the paper *Sequence to Sequence Learning with Neural Networks* which has been cited over 30.000 times. LSTMs seem to have been the main architecture in this field for a long time. Then, attention mechanisms and transformers solved some of the problems of these models. [Some description from geeksforgeeks](https://www.geeksforgeeks.org/machine-learning/seq2seq-model-in-machine-learning/).

In the paper, they use one LSTM to read the input sequence of length $T$. They last hidden state $v$ of this **encoder LSTM** is a vector of fixed length (8000 in their case) that serves as a fixed length encoding of arbitrary length input sequences. The **decoder LSTM** then takes $v$ as the initial state and produces an output sequence of length $T \prime$.

They say that LSTMs do normally not suffer from vanishing gradients. However they run into exploding gradients sometimes, so they constrained the norm of the gradient by scaling it if it exceeds a threshold.

Well I think that some of the things described in the paper are not relevant for my work. However the encoder-decoder architecture seems interesting, even though I have input and output sequences that generally have the same length. This could however change when I use waveforms at different sampling rates! And I will transition from vanilla RNNs to LSTMs anyways, so this thing could be interesting and straight forward to implement at one point.

I noticed that the scaling of the output from the surrogate models was sloppy! Rescaling the signals from the Agrawal + hypernetwork model to the range [0, 1] lead to a new record NMSE of 0.19%. 

In the CNN approach, removing the $m\cdot  x + b$ and instead just returning $x$ (the output of the CNN) gives 2.0% val. NMSE, so adding the hypernetwork only improves this number by 0.4%. I think that adding one more layer and maybe some more channels to the CNN might give the same result as when using this additional hypernetwork

[Sequence-To-Sequence, Attention, Transformer — Machine Learning Lecture](https://hannibunny.github.io/mlbook/transformer/attention.html#simplernn)

From ChatGPT:

>     ### Different communities use slightly different terminology
>
>     Depending on the field, you might see:
>
>     - **Conditioning** (deep learning, generative models)
>         - "The CNN is conditioned on temperature."
>         - "A temperature-conditioned convolutional network."
>     - **Context variables** or **contextual inputs**
>         - Common in system identification and reinforcement learning.
>         - Temperature is treated as context that determines the system dynamics.
>     - **Exogenous variables**
>         - Common in control, econometrics, and time-series analysis.
>         - Temperature is an exogenous input that affects the system but is not part of the excitation signal.
>     - **Parameter-varying systems**
>         - In control theory, if the system dynamics vary continuously with temperature, the device might be described as a **Linear Parameter-Varying (LPV)** or **Nonlinear Parameter-Varying (NPV)** system.
>         - Here, temperature is the **scheduling variable**.

FiLM conditioning (Feature-wise linear modulation)

[FiLM: Feature-Wise Linear Modulation](https://www.emergentmind.com/topics/feature-wise-linear-modulation-film)
    - ChatGPT conversation from today
[Feature-wise linear modulation-conditioned convolutional neural network for site amplification prediction](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6794461)
[Arxiv](https://arxiv.org/pdf/1909.06628)

### Tuesday 14.07.2026

Trained some surrogate models and added the results to the slide deck. As of today, I have optimised the architectures of the Lumped Agrawal + Hypernetwork model, the plain Lumped Agrawal model and the m*CNN+b model. I've also tried to make the networks as small as possible in case of the CNN. The hypernetwork for the lumped Agrawal can likely be a lot smaller than it is right now.

### Monday 13.07.2026

Had some success using the lumped Agrawal + hypernetwork model. I get the NMSE down to <6% on the validation dataset. It seems like the only parameter that the network actually needs to predict is $\bar G$. Even if I fix all other three parameters, the NMSE gets to below 6%.
Using the instantaneous power $P(t)$ as an input to the hypernetwork does not lead to better results. 

Using a small CNN to extract features from the instantaneous power $P(t)$ did not show any success yet. The lowest NMSE I could get was 6.4%, which is also not bad.

![Image.png](Assets/Journal.assets/image%20(24).png)

I switched the loss function in the `surrogate_model_parent.fit()` function from MSE to NMSE.

With the CNN, it is often necessary to restart the fitting many times, because the network runs into some nan-containing state.

### Wednesday 08.07.2026

Changed the SOA sample generator! Now it returns target signals that are normalized to the range [0, 1] at the output of the SOA. This is because in the experimental setup, the signal that the DSO reads does **not** scale with the actual signal power, as we have a VOA in front of the photodiode.

Started to train surrogate models for the varying operating point case. The Agrawal-model-based models did not work out of the box.

I can get the CNN to get really close, as in <0.2% final MSE loss. That translates into a NMSE of 1.35%. (see `cornelius_notebook.ipynb`). For this, the hidden activation in the conditioning network was really important: is now set to Tanh.

It should be noted that the above description is valid for a dataset that contains no square pulses.

Next week, I should continue to try architectures for conditioned surrogate models. The CNN + conditioning-net architecture that I have at the moment is quite basic. Conditioning the kernel weights themselves could work a lot better.

When using the signal generators and the samplers, the ratio of signal types is hard-coded. Keep an eye out for that.

The FIR neural network also seemed to somewhat work nicely.

Changed the `helpers.rescale_signal` function so that it now scales all signals in the batch dimension independently.

### Tuesday 07.07.2026

Talked to Alan to further align on requirements and data format for the collection of training waveforms. He will record a small batch of data and get back to me with those in order to see if that format works.

We agreed to add functionality to the input signal generator that allows to distinguish the type of waveform (rrc, random, square). This is done by returning also an aux-parameter tensor that contains this information ( 0→rrc, 1→sqr, 2→rnd ).

Alan suggested to already set up an overleaf project with the OFC template. Also to work in reverse, as in decide on the figures first and then do the work that leads to these figures. One figure will be the experimental setup, and there will likely be enough space for two more figures, if not one.

### Monday 06.07.2026

Requirements for the dataset, to be collected by Alan: see [SOA project 1 (OFC)](SOA%20project%201%20%28OFC%29.md)

Looking again into convergence of the parameters when using the lumped Agrawal model. I want to initialize the model with parameters that lie in a big range and see whether the optimizer always finds the same set of parameters after convergence.

Made a notebook that does exactly what I described above. Will run it tomorrow for 1000 times, then see and save the results.

Next I should see how well models converge depending on the number of training samples.

### Friday 03.07.2026

Trying to understand what `torchdiffeq.odeint()` actually does.

It solves an initial value problem using one of many solvers, iteratively. The initial value problem is defined by a differential equation $dy/dt = f(t,y)$ and by the initial value $y_0=y(t_0)$.

In `torchdiffeq`, we use the function `odeint( func, y0, t )`. The callable `func` implements the differential equation $dy/dt = f(t,y)$. `y0` and `t` are the initial value and the time grid.

Finished implementing the torchdiffeq surrogate model. I feel like it runs faster on cpu than on gpu. I should test that on Monday.

### Thursday 02.07.2026

Spent some time today looking at tau in the Agrawal model again. I can tell that there is some influence on the waveforms. The influence is relatively tiny though. This might be due to the low symbol rate that we are using. At 32 GBd, the duration of one symbol is 31.25 ps. If the value of tau is 200ps, it is much larger than this duration and hence the effect of tau is small (???).

### Wednesday 01.07.2026

Meeting with Alan, Christophe, Isidora, Darko to determine submission to OFC 2027

- List of things to align with Alan on, regarding the recording of experimental data:
    - Input signal variety
    - Data format
    -  Noise averaging?
    - Waveforms at full sample rate please
    -  
    -  
    - 
- Darko asked me to make a timeline for the submission
- I will focus only on the modelling of the SOA dynamics, not on the end-to-end optimization of a commsys
- Isidora mentioned again that one can estimate the necessary amount of training data from the number of model parameters

Made utilities to

A. use one of the `data_loaders.sampler` in order to create a dataset and save it to disk

B. load a dataset from disk and sample from it

Those two share the same file format. When getting the waveform data from Alan, I will have to convert that data into the format that I use in A. and B., which I will do in a jupyter notebook.

### Tuesday 30.06.2026

Supervisor meeting + Isidora

- I feel like I lost all hope to every recover physical parameters from experimental data by fitting a model based on equations. We discussed the Agrawal (Saleh) model in some more detail with Christophe. He says that $P_{sat}$, $\tau$ and $\alpha$ are physical parameters and only $\bar G$ changes based on operating conditions. He also showed that the standard Agrawal model is not valid for high input powers. I should re-read the paper from Hartmut to see what he has to say about this (does he re-calculate all parameters for each $P_{in}$ or just the $\bar G$?
- It turns out that the SOA we have here at DTU (Thorlabs SOA1013S, see email from Francesco on 22.06) is the same one that Alan is using ([Thorlabs S7FC1013S](https://www.thorlabs.com/benchtop-fiber-coupled-booster-semiconductor-optical-amplifiers?pn=S7FC1013S&aID=5b56c35efff159356ab5c9af60551504&aC=1&aE=1&aN=1&tabName=Performance%20Plots))
- We agreed that I should get the raw traces from Alan with no signal processing applied. And maybe the code that he uses in the signal processing, so that I understand what is going on. The traces at the full 256 GSa/s would be nice to have.
In general, I have to talk to Alan again to make sure I know exactly what the setup looks like, there must not be any uncertainty.
- Is the temperature of the SOA controlled and kept stable in the setup?
- Christophe suggested to check the NMSE not only on the $P_{out}(t)$ but also on the instantaneous frequency of the signal $d/dt \arg(E_\text{out}(t))$.
- For the differential ODE solver, Francesco and Isidora suggested using JAX for faster computation ([guide to using JAX](https://cloud.google.com/blog/products/ai-machine-learning/guide-to-jax-for-pytorch-developers)). There is some existing code that Isidora has from Francesco that uses JAX
- Concerning the convergence of the Agrawal model parameters:
    - When initialising the parameters with a low amount of noise, I might always land in the same local minimum. → add more noise
    - Generating a new dataset on the fly adds uncertainty to the parameter estimates. → generate dataset on disk, load for training
    - The parameters did not fully converge after 250 epochs → stop the optimization when the parameters change by less than X %

When I use the Agrawal model and calculate the loss on $|E_\text{out}|^2$, the parameter $\alpha$ actually cancels out, because it only leads to a phase rotation of the field. Thus it is also not relevant to the optimizer.

### Monday 29.06.2026

Meeting with Isidora, Francesco, Darko:

- We discussed the overlap between Isidora's and my work and started to talk about possible submissions to OFC, which will take place in March 2027 in Los Angeles and the submission deadline will likely be around the **20th of October**.
- For OFC, we will have to make sure that all three of us (Alan, Isidora, me) are happy with what we get out and that we can clearly distinguish all three works.
Between Alan and me, two separate works could be on A. the modelling of the SOA and B. the E2E optimization of a link using said SOA.
- **I need to keep this goal of submitting to OFC in mind. I will have to be aware of what the end goal is and work towards that, without getting side-tracked.**
- MLiPS have published a handful of papers on modelling of optical amplifiers. I should make a collection of these works and summarize what they did **without going into too much detail**. (consider the end goal!)
- Also make a literature review of data driven SOA modelling (using an AI tool possibly)

In the MRM modelling efforts, I should also parametrize the model from Erwan and fit it to experimental waveforms, much like with the SOA. This would be gray-box modelling and more interesting to publish than a pure black box approach.

Started porting Alan's torchdiffeq forward pass of the SOA to my surrogate modelling toolbox. Does not work so far. First thing to check is what the dimensions of `tdeq.odeint()` have to look like.

### Thursday 25.06.2026

Looked into fitting the lumped model to the RK45-generated waveforms. I again get numerical overflow, most likely due to the way that the initial gain is being applied.

The sanity check that I am doing right now is to make sure that both the RK45 and the lumped model exhibit the same waveforms at their output, given that the parameters are the same. So far that is not working at all.

Well I didn't really go through with the sanity check, because I still do not understand the different gains and so on. I will have to ask Alan to make sense of this for me.

Currently however, the model is able to replicate the waveform with an NMSE of a few percent, even when the target and learned parameters do not match up.

### Wednesday 24.06.2026

Tried to train the lumped Agrawal model with data coming from the Runge-Kutta 45 solver. It seems like the initial , random parameter choice plays a big role. Often, the loss will diverge and go into numerical overflow, causing NAN to fill the signals.

Re-initializing the model a few times can lead to the loss converging, no numerical overflow.

### Thursday 18.06.2026

+ My group meeting presentation on Friday
    0. Intro, overview
        - This will be a bit jumpy in the beginning, will all go together in the end
    1. Neural networks in supervised learning
    - [x] Neuron, stacking layers
    - [x] Input, prediction, target (label)
Output is function of input and weights
→ loss is also function of that
    - [x] Mapping n.dim input vector to m-dim. output vector as fct of weight
    - [x] Universal function approximator
    - [x] Loss minimization → derivative of the loss → chain rule → error backpropagation → stochastic gradient descent
    - [x] Show video of gradient descent
    - [x] We need differentiability
    - [x] → refer to 34242 (great course)
    2. My project
    - [x] Show diagram of a communication system
    - [x] This is sequential processing
    - [x] Some of the blocks are parametrized (create new version of the diagram with $f_{XY}( \theta, x(t) )$ )
    - [x] We use error back propagation to optimize the parameters $\theta_{all}$
    - [x] Hypothesis: by doing global / end-to-end optimization, we can find better parameters than by trying to equalize individual distortions
    3. Modelling of photonic components
    - [x] Microring resonator as modulator: interference based, no nonlinear effects, Sacher Poon model, we don't care how the field evolves along the ring circumference
    - [x] Microring resonator as comb source: thermal chaos, full field along the ring circumference
    - [x] Xiaojing: use some full field FDTD methods to solve Maxwell's equations (used in design of optical devices)
    - [x] Semiconductor optical amplifiers: model using differential equations, lumped model also exists with a set of parameters, but different set for each operating point (show figure from Hartmut)
    - [ ] → message: there is a plethora of ways to model systems like these. Do they all full fill the criteria for use in my project? no (differentiable, high throughput)
    4. System identification
    - [x] What is it? → building mathematical models of dynamical systems based on measured input/output data
    - [x] Show workflow diagram, foundational diagram
    - [x] Does my model structure contain the true model? → trying to approximate a third order poly with a second order model
Is there even a true model?
    - [x] Parameter identifiability: structural vs. practical
+ simplified examples
    - [x] Overparametrisation: model learns the noise
    - [x] Is very similar to regression problems in machine learning
Mention the deep neural networks for SI paper
    5. Back to my project:
    - [x] I want to use MRMs/SOAs in communication systems
Perform global optimization to mitigate their respective distortions
    - [x] Requires: fast, differentiable models
    - [x] Obtain them from experiment (not from physics-based models, I don't want to base my model on another model)
    - [x] SOAs: we have a fast, d'able model. This requires 4 parameters but these change based on the operating point
This is a mapping from u(t) to y_hat(t, theta)
    - [x] For a single point, we can use the lumped model. Introduce a **hypernetwork** that estimates those parameters
Hypernetwork: a NN that produces the weights of the main network
u(t), OP → y_hat(t, theta)
    - [ ] MRMs: CNNs work fairly great for stationary operation (one operating point)
What is a CNN? → mnist image classification
    - [ ] My idea: hyperconvolution, where the kernels are learned
    6. My code
    - [ ] My class structure: usable for all kinds of surrogate models
independent of the datasource
    - [ ] Github: it's not that hard
    - [ ] Show diff in VS code → use an IDE
    - [ ] Write good comments, there aren't many conflicts, github copilot free



### Wednesday 17.06.2026

+ My group meeting presentation on Friday:
    - Project overview
        - Neural network, error backpropagation, differentiability as a requirement
        - Look at a communication system like a neural network (sequential)
        - (My goal is to apply error backpropagation and gradient descent to a model of a fiber optic communication system.
        - Hypothesis: by doing global / end-to-end optimization, we can find better parameters than by trying to equalize individual distortions
        - I need every component to be **differentiable**: generally, differential equations are not
    - Modelling of optical components
        - Microring modulators: using the Sacher-Poon equations
        - Differential equations (LLE (Lugato-Lefever solver like Viswa)
        - Maxwell equations 3d solver
        - Black box models, data driven
        - → bridge to the next topic: the set of models is $M(\theta)$, since all of these model types are parametrized
    - System identification
        + 18.6.3 SYSTEM IDENTIFIABILITY from *Principles of System Identification, theory and practice*

            A natural question that follows is: if the model is identifiable, will the identified parameters equal the “true” values? This question is valid, of course, assuming that a “true” description of the system exists.

            As remarked above, three factors determine the answer to this question:

            1. The true system contained in the model structure: Denoting the true system by S, we are asking if S ∈ M(θ)? For example, if the true system is second-order, with a third-order model contains S ∈ M, while with a first-order model, S < M. This aspect is detailed in §21.3 with examples, where the convergence properties of PEM estimators are studied.
            2. Consistency of the estimator: This aspect has been studied in detail in different sections earlier, in §13.10, §14.3.3 and §15.1.4. For identification of parametric models using PEM methods, consistency of PEM estimators is necessary. This aspect is studied in §21.3.
            3. Resolvability between two model structures: Resolvability is the ability to discriminate between two competing model structures and to be able to conclude that one is better suited than the other for a given process. The input is the key to achieving this discriminatory ability. In a broader sense, it depends on the information contained in the data, which is usually generated by the probe signals. Recall Example 2.2 in this regard. A formal study of this point lays the foundations of input design. Section 22.2 is devoted to this purpose.

When all the three requirements above are met, the system can be identified uniquely; this is the condition of system identifiability.

        - System identification workflow (diagram)
        - Does a true model even exist?
        - Structural identifiability
        - Practical identifiability
        - Overparametrisation → model learns the noise
    - SOA, MRM modelling
        - I made a nice github repo, class structure
        - Fixed operating point: FFNN, CNN, RNN
Model learns a nonlinear mapping: x(t)→ y(t), the operating point stays constant
        - Moving to flexible operating points: how do we pass these on to the network?
        - SOA example: introduce the extended Agrawal model
Show the idea where the hypernetwork produces the four parameters
        - MRM example: learn the full convolutional weights with a hypernetwork
    - Github
        - Branches
        - Merging is easier than you think
        - Write good comments
        - Using an IDE makes it much easier
        - Github Copliot pro for free

        

MRM multi operating point thing:

Maybe limiting the range of the aux parameters for now would make it easier to converge

Started a Claude chat about conditioning, also has some system identification information

In the y=mx+b thing, check whether the network actually learns the right modulation amplitude

Maybe there is something wrong with how the aux parameters are handeled? Make sure they behave exactly as I want them to

### Tuesday 16.06.2026

Supervisor meeting:

- In the SOA, to avoid transient behaviour, one could calculate the gain from the input power of the signal and take that for h_t(0). That would likely shorten the transient.
- I will have to check the resampling in the MRM, because I remember it creates some artifacts, especially for rectangular signals
- To the presentations, add a slide that shows what I am actually surrogating (block diagram)
- Darko asked how hte performance of what I'm doing is usually evaluated in the system identification community. Do people for examle plot the NMSE vs. the number of parameters?
- Francesco suggested **measuring the NMSE as a function of the amount of training data used**.
I think this actually would be very informative. Especially when moving to experimental data, being able to estimate how much data I really need becomes crucial, as this would (possibly) allow me to minimise the amount of time I spent collecting data.
- Francesco stressed that the more stress-testing I do before the lab, the better
- There was some discussion about how much accuracy, in terms of NMSE, is actually needed.
An interesting graph could be: SNR on the the x-axis, BER on the y-axis, multiple curves obtained by simulation, each representing one trained model with a different NMSE. How low does the NMSE need to be, in order to converge to the true BER of the full system?

The kernels in the CNN are only size 7, while I have 8sps. Larger kernels will likely lead to even better performance.

Tried implementing a CNN with hypernetwork for the conditioning parameters. Claude confused me, maybe I should try prompting another model.

One problem is that every row in batch needs a different set of weights. Usually, conv1d applies the same weights to all rows of batch. The options then are to use a loop that runs over all rows of batch and forwards the signals individually. I think there might be a smarter way though by using groups. Right now this is breaking my mind though, so I will stop it here. I should read up on how this group thing works. Essentially, I think using groups I could pass many signals through the CNN at once where there are many parallel steams.

### Friday 12.06.2026

Implemented a vanilla RNN today. The loss was diverging, actually going into a numerical overflow, until I switched the hidden activation from ReLU to Sigmoid.

### Tuesday 09.06.2026

PhD reflections meeting with Christophe:

In the SOA project, the signal generator produces signals that lie in the interval$[-1, 1]$. Right now I am sending those through the SOA after rescaling them, essentially treating them like complex electric fields that have no imaginary part. I am not sure if that makes sense or if I should add something like a MZM in front, and the rescale the signal for power.

### Monday 08.06.2026

Studied TDNNs a bit more, decided that I can also just use a CNN instead.

### Thursday 04.06.2026

Implemented the FIR neural network today. It reshapes the signals internally so that the input and output lengths are always the same while not making predictions into the future.

It turns out that once I have implemented any surrogate model architecture, the training is *extremely* easy because of the nice abstractions I have.

So far, I only implemented this for a fixed operating point, so no auxiliary parameters are taken into account.

I also received and downloaded the code for generating SOA data from Alan, but did not have the time to really look into it.

Made a toy data generator class in `data_loaders` that I can use in the future to test whether models can learn to replicate the input and it also comes with two auxiliary parameters, a scaler and a bias that can optionally be learned.

### Tuesday 02.06.2026

Meeting with Isidora

- She suggested meeting with some DTU Compute professor who is an expert on system identification. We could ask a lot of questions
- We both think it is a bit arbitrary to just throw black box models at these problems, also the fact that there is no theory that would tell you whether or not e.g. a transformer is better than a CNN.
Even if you can show empirically that one works better, you might not have exhausted the entire hyperparameter-space, so a general statement is not possible (?)
- We will share a lot of the code, I will make my system identification stuff into a github repo

Meeting with Darko

- I should find out whether a TDNN is the one from Alexander Waibel or if it is just a shift-register-FFNN
Maybe a ML textbook can point me into the right direction
- From the Deep Neural Networks for System Identification paper, Darko referred to the problem over overparametrisation.
- He said splitting up the supervisor meetings into three does not make sense, because the alignment would go missing.

### Monday 01.06.2026

I am a bit confused still when reading system identification things, because of the term prediction. Do I actually predict things in my modelling task? Prediction to me sound like estimating $f(t+1)$ when having seen $f(t-1), \dots, f(t-k)$. I however want to estimate $g(u(t), u(t-1), \dots, u(t-k), \phi, \theta)$, so the input signal up to the current time is available, which would indicate this is not predcition (not looking ahead in time).

Found this guy [Souvik Ta on medium](https://medium.com/@souvikat) who wrote a few articles on system identification using optimization. Very few likes on his posts and it's hard to judge whether these things are actually legit. Maybe it can give me some better intuition for these topics, I will have to confirm using legti sources.

### Friday 29.05.2026

Read through the supporting document that Erwan sent me about his MRM-simulator. He argues that the PN junction needs to be driven in the range of $[-14, 0]$ V, otherwise the physical component will be damaged. In the graph that shows the polynomial approximation (Figure 2), the x-axis is titled *Reverse applied voltage* and ranges from 0 to 14.

For now, I will assume that the model is valid as long as the voltage that is actually applied stays within these bounds. For the operating point analysis, I will therefore set the range for V_bias so that it does not leave the range, given a certain V_pp, which I should also keep varying.

Studied Runge-Kutta methods a bit. This [video](https://www.youtube.com/watch?v=dShtlMl69kY) gives some intuition by starting with Euler's method for solving initial value problems: $\dot x(t) = f(x, t), x(t_0)=x_0$.

As I understand it: with Euler's method, you discretise the time axis and then calculate the derivative $\dot x$ at the initial value, take a small step, calculate $\dot x$ at the next point, take another small step and so on. This does however accumulate quite some errors.

With Runge-Kutta-N (RKN), you use the same principle, but calculate $\dot x$ not only at $t_i$ but also at $t_{i+1}$ and take their average in order to get to $x_{i+1}$. When using RK2, you stop after these two, but a more commonly used version is RK4, in which you average over 4 points in time.



### Thursday 28.05.2026

Reading G. Pillonetto - *Deep networks for system identification: a Survey*

- Methods from deep learning will be introduced, tailored for people coming from system identification
- *There are some differences between parameter estimation through optimization in system identification and deep learning that will be discussed in this survey*
- The number of parameters is $m=\dim \theta$ and the number of observations in the dataset is $N=\dim Z$
- **Section 2**: overview of modelling of dynamical systems

    System identification has three parts:

    1. A family of parametrized models: mapping $g(\cdot)$ from past observed input/output data available at time t: $Z(t)$ to a prediction $\hat y (t+1|\theta, Z(t)) = g(\theta, Z(t))$ of the next output $y(t+1)$.
    2. A parameter estimation method: determining the parameter that minimises the error between observed outputs and the predictions. (*empirical fit*)
    $V_N(\theta, Z) = \frac{1}{N} \sum_{t=1}^{N} || y(t)-\hat y(t, \theta) ||^2$
The estimate for the dataset is
    $\hat \theta_N = \arg \min_{ \theta \in D_\theta } V_N(\theta, Z)$
    3. A validation process by which the model is validated or falsified.
- **Bias and variance**
    - Given a dataset, we can increase the number of parameters in the model until we reach $V_N=0$, apparently typically for $m=N$. More parameters give less **bias**.
    - Having more parameters tens to lead to a better fitting to the particular disturbances in the dataset, which might be stochastic and thus we would like to avoid this **overfitting** to the training data.
    - Around equations (7) and (8), they describe how the expected value of the validation error scales with $m$ and $N$:
    $\mathcal E V_\text{valid} \approx \mathcal E V_\text{e} + 2\sigma^2 \frac{m}{N}$
The statement here is: *the model variance effects will be proportional to m/n. Many parameters are bad for the model's generalization properties.*
However, this has to be taken with a grain of salt since these statements are reached using asymptotic analysis.
- **Model validation**
    - Residual analysis, where you analyse the independence of the prediction errors
    - You can also take a validation dataset that is not part of the training data and evaulate the empirical fit on this unseen data.
- **Parameter identifiability**
    - The estimate $\hat \theta_N$ is a random vector, because of the random fluctuations in the observed data. We call it's covariance matrix $P_\theta$.
    - If the minimum $\hat \theta_N$ is uniquely defined, then the parameters are **identifiable**.
    - This requires that the N|m-dimensional gradient $\frac{d}{d\theta} \hat y(t|\theta)$ with $t=1, \dots, N$ has full rank at the minimum *(hä?)*
- **Optimization and regularization**
    - This is a very general formulation, in which $\{x(t), y(t)\}$ are the input/output tuples and $\mathcal L$ is a smooth loss function:
    $\min_\theta \mathcal{F} (\theta) := \sum_{t \in \mathcal{T}} \mathcal{L} ( y(t), f(x(t), \theta) )$
    - If you want to introduce a regularization, you can write
    $\min_\theta \mathcal{F}(\theta)+\mathcal R (\theta)$
    - The main goal is to reduce generalisation error.



### Wednesday 27.05.2026

When using plotly.graph_objects.surface, if x has shape [n] and y has shape [m], z has to have shape [m, n].

This is very unintuitive for me and I will likely forget about this the next time I try and make a 3D plot.

**Key rule:** `z.shape == (len(y), len(x))` 



I have been exploring the modulation amplitude of Erwan's MRM model as a function of operating point. I see that with ever increasing V_bias i can get ever higher modulation amplitude. When having E_in=1 as I always do, and calculating I_PD = |E_out|^2, which assumes R=1A/1W, I get a current of more than 1A. This shows that the model is not valid for these high voltages.

That is an important take-away! Very good that I did this operating point analysis.

I guess now I have to figure out in which regimes the model is valid and accurate. I will start by evalutating the polynomials that are calculated inside the ring simulation.

### Monday 25.05.2026

The microring modulator has to be simulated at ~64sps. Now I wonder at which oversampling rate I should have the surrogate models trained. I will implement the data generator with two sps-parameters, one for input/output and one for internal simulation, then I can decide later what an adequate oversampling rate is. 

I think a suitable set of parameter values ranges is:

    - $V_\text{bias} \in [ -10, 10 ] \, V$
    - $V_\text{pp} \in [ 0, 6 ] \, V$
    - $\Delta \lambda \in [-2.5, 2.5 ] \, nm$

In the Sacher-Poon data generator, I am now returning the photocurrent in mA.

### Thursday 21.05.2026

I should figure out a way to hand over the conditioning parameters, which is not appending them to the signal.
A different name for these parameters could be auxiliary inputs, context variables or exogenous variables.

### Monday 18.05.2026

Cramér-Rao bounds, Fisher information matrix, sensitivity analysis, Lie-matrix
Auto-correlation of the residuals

![image.png](Assets/Journal.assets/image%20(14).png)

Is it only possible to do a structural identifiability analysis if my system is modelled using state space equations? Or can I do it with general nonlinear models?

### Tuesday 12.05.2026

Whether we use a white-box or a gray-box or a black-box model, using the methods of system identification will give us some model that replicates an input-output behavior. Once we have a model that is sufficiently accurate, we can use it to make output predictions on input data.

However, I have not read anything about parameter identification yet, as in: even if I have a good model, how can I make sure that the parameters that I get out actually match the underlying physical quantities?

Looking at the microring modulator: I can use data that I acquired experimentally and fit the parameters of the microring model from Erwan. However I have no way of verifying that the parameters I get out are actually the ones that the ring possesses, because there might be ambiguity. Can I rule out ambiguity somehow?

Also, since I am always leaving out some of the physical details when using an equation-based model (it is an approximation), but the experimental data does not approximate anything (it is the true 100% physical response), I feel like it is almost ruled out that the model will find the correct physical parameters.

Maybe it is possible to add some extra parametrized terms that can simulate the physics that are not represented by the analytical model. Then it probably makes sense to have some regularization procedure in place.

Terms that I found based on some LLM querying:

- Structural identifiability, practical identifiability, gray box modelling
- Sensitivity analysis
- Fisher information matrix
- Correlation matrix

I also started to wonder how big the overlap between physics informed neural networks and this topic of model identification is.

### Thursday 07.05.2026

Now that I start getting into this topic of system identification, I should be really careful not to make the same mistake I made with reinforcement learning, where I spent a lot of time on basics and theory that I then never really used.
How do I find out on what to spend my time and when to move on?

Has anyone ever done system identification on MRMs? Or has anyone ever done data driven modelling?

### Tuesday 05.05.2026

Thermo-optic effect in silicon: $~1.8$ to $1.9 \times 10^{-4}\text{K}^{-1}$. When using SiO2 as waveguide cladding, the coefficient is around $9\times10^{-6}$.
The phase change in a waveguide of length L can be described using $\Delta\phi = \frac{2\pi}{\lambda} \frac{\partial n_\text{eff}}{\partial T} \Delta TL$, where $\partial n_\text{eff} / \partial T$ is the thermo-optic coefficient from above.
Source: DOI 10.1117/1.APN.3.4.044001

### Monday 04.05.2026

So far I only considered linear optical effects when modelling MRMs. The paper *Rigorous dynamic model of a silicon ring resonator with phase change material for a neuromorphic node* lists some of the effects that can additionally be taken into account (two photon absorption, free carrier absorption, free carrier dispersion, thermo optic effect etc.).

In *Silicon-Based Microring Resonator Modulators for Intensity Modulation*, a set of differential equations is used to describe the dynamics of an MRM, and the Sacher Poon approach is mentioned as an alternative version. They propose to solve the diff-eq. using Eulers Method. The also mention that the *negative chirp assists signal transmission over single mode fibers*.

The article *Optical Nonlinear Dynamics of High-Speed Silicon Microring Modulators* describe a bandwidth enhancement when using more optical power in a MRM. They describe a model of an MRM that includes some nonlinear optical effects.

The dimension of *optical input power to the ring* is something that I have not taken into consideration at all while working on the experiment.
Maybe this opens up a new set of possible investigations, since at higher power the nonlinearities might be so profound, that the autoencoder approach gives some advantage.

### Wednesday 21.03.2026

For the NMSE (normalized mean square error), I will use the [definition I found on matlab.](https://www.mathworks.com/help/comm/ug/normalized-mean-square-distance-measure.html)

NMSE = \frac{1}{N} \sum_{n=1}^{N} \frac{}{x_n^2}

### Friday 20.03.2026

Had a meeting with Darko and Christophe to update them on the current status

- SOA collab with Alan
    - The SOA model needs to be discussed and verified. I will schedule a meeting with Christophe and Alan in order to do so.
    - I should include a MZM and also have the peak to peak and bias voltage optimized.
    - I need a higher sampling rate for the signals of the SOA in order to capture the spectral broadening.
- Experiment with MRM communication
    - We talked about the need to get the system into an operating point that is reasonable. Darko suggested metrics like TDEC or TDECQ for that. In general, I should make sure that the benchmarking systems have the best eye-opening that I can get.
    - Before trying to get a dataset, I should also look at the electrical signals in more detail, Christophe and Darko would love to see some eye diagrams. It would also be nice to see the freq. domain transfer function of all the hardware between the two digital waveforms.
    - Only then should I start with the optical signals. Also here, I should use the DSO's real time eye diagram functionality in order to find a good operating point. We talked about repeatability. Christophe suggested two things:
        1. Sweep the laser wavelength in order to monitor the resonance and the extinction ratio
That way I could make sure it is the same every time I use the system.
        2. Track the WL of interest on the OSA while changing the polarization.

In both cases, he suggested to set the WL-span of the OSA to zero, so that I actually only track the signal that is of interest to me (if I track the power on the PD, I include all optical frequencies it can detect). He said I might be able to display that WL's power as a function of time.

    - The polarization problems can be solved by taping down the fiber and not touching it again. 
    - I should discuss with Francesco whether we should insert a steeper Optical Bandpass Filter

### Friday 13.03.2026

- Started to work on the batch job workflow for the Alan collab on the cluster. Copied all the files, watch out for git conflicts!
- I set the learning rate for the FIR case with high SOA input power quite low, that means I need to train for more episodes, but the weights don't go loco.

### Wednesday 11.03.2026

- Talked to Alan about our SOA project. He implemented the photo diode. It adds noise that is dependent on the received optical power. I could easily include it in my rescaling of the signals.
The responsivity of a photodiode is somewhere in [0, 1] A/W and the dark current is on the order of nA, so a value of 0 is not a bad approximation, according to Alan.
- The lab setup they have in Cambridge can do 50, maybe 60 GBaud. 
- Future communication with him via discord.
- In upstream PON, people use this kind of setup with an SOA. A potential selling point (in a paper) could be the power budget improvement that we gain from our optimization.
- SOAs have a saturation power. You can see the effect by plotting the actual gain (output power vs input power) vs. the input power.
- Alan explained that in SOAs, the distortion is larger for low baud rate signals, while signals with high rate are effected less. We can can/should also investigate this dimension in analyzing the impact of an SOA in the transmission quality.

### Monday 02.03.2026

- Started working in the lab today
- Did some reading on RL and how to do updates after each reward. Using Gemini, I got reminded of eligibility traces. Then I went into the notes I took while watching the course from David Silver. Just before the notes for lecture 5 start, there is something on eligibility traces. I wrote that by introducing the, we can update on every step, and that this would be equal to TD($\lambda$) if we formulate it right. Should look into that some more when I work on reinforcement learning the next time.

### Friday 27.02.2026

- *Any learning algorithm having this particular form will be called a REINFORCE algorithm. The name is an acronym for "****RE****ward* ***I****ncrement =* ***N****onnegative* ***F****actor x* ***O****ffset* ***R****einforcement x* ***C****haracteristic* ***E****ligibility"* - from Williams: Simple statistical gradient-following algorithms for connectionist reinforcement learning

### Wednesday 25.02.2026

- Re-wrote the entire thing, made it more so I like it with classes and shit. Took me until 10pm to actually make it work. The last problem was that while in the updates, I was using a large batch size, I tried to to the updating in one step. In the code from openai, they use a smaller batch size, but call the update function 50 times, so the polyak updates are also carried out much more frequent. It makes sense that this would lead to better results.
- I should track down what kind of datatype I need in the buffer. The openai replay buffer implementation stores data as np-arrays but at the sample call returns them as torch-tensors. I have to look at what is done with the sampled data and what type the data has at time of storage.
→ made everything into tensors, should still go ahead and try to look at it systematically
- State and action will be torch-tensors.
Check whether the buffer now stores them as tensors as well
- When I sample an action from the actor, I do not need to calculate gradients. Only in the update function, when I calculate the Pi-loss. 
- In the update functionality, I never need to add noise. The only time I add noise is while exploring the environment, so during training while I fill the replay buffer.

### Tuesday 24.02.2026

- Made DDPG work for the scaler communication system today 🎉🍾🥂
- I first tried to apply it to the mountain car case. It never reached the top though, so it never saw the big reward on the top of the hill. It did however converge pretty quickly to a policy that minimized the action magnitude, since the reward from the env is negative and scales with the action magnitude, so doing nothing is considered better than doing something unless you reach the top.
- That lead me to think that with a dense reward ( ≠ sparse reward) it should be possible to make this work. And since my communications case has a dense reward, I just tried it out.
- It did take some bug hunting and a bit of a rewrite, but in the end I made it work! Here some implementation details:
    - The reward is (almost) one when the smallest possible SER is reached. In the example that I am using (4-PAM, N0=1e-1), the minimum SER is ~1.17e-3. Taking the log10 of that gives around -3. So what I do is use the following to calculate the reward: `r = - log10(SER) - 2`. There is no need right now to add an $\varepsilon$ to the SER, since it cannot go below 1e-3. In the lab however, that could become necessary because the number of bits that is transmitted might be too low and result in SER=0.
    - I  made a terminating condition, which is that the average of the past 50 rewards is higher than 0.95. This number is highly dependent on the achievable SER and how the reward is caluclated based on SER. The ideal way would be to have the reward be at it's maximum of 1 whenever the theoretical limit for the AWGN case is reached.
    - I put the communication system onto the GPU, the rest is done on CPU. On my macbook this is pretty fast, I will have to see how it performs on the HPC. In a more complex communication system, the forward pass on the GPU will probably lead to a more significant speedup.
I am not sure whether putting any other part of the algorithm onto GPU will have a large impact.
    - I think it's cool that we do off-policy learning. That means that if an episode terminates early, that just means we filled the replay buffer a bit more and can use that experience for more learning, it does not mean that we run meaningless simulations.
    - In the current state, a good initialization is required. An episode is ended when the SER is above 0.4, so if we get a bad staring value for the learnable scaler, the episode just stops and no experience is gathered. I do not think this is a problem though, because I will only consider the communication system in a state where transmission is possible. In other words, I will make sure that the initial state is reasonable.

### Monday 23.02.2026

- Should I use a done flag / terminal state that is reached if the SER is above a threshold, like above 1/M_PAM or 1e-1?

### Friday 20.02.2026

- Continued the playlist from *Mutual Information* with the videos on function approximation and policy gradient methods.
    - He says at one point, that he will only consider the episodic case, since going continuous would require **a complete rethinking of the discount**.
    - Am I doing on-policy or off-policy learning?
    - REINFORCE update rule
$\theta \gets \theta + \alpha g_t^m \nabla \pi ( a_t^m \vert s_t^m, \theta )$
We update the parameters $\theta$ of our policy $\pi$. We take a step of size $\alpha$ in the direction that the gradient gives us in $\theta$-space. The gradient $\nabla \pi( a_t^m \vert s_t^m, \theta)$ tells us, in which direction in $\theta$-space we will find the steepest increase of the probability for selecting  $ a_t^m$, given we find ourselves in the state $s_t^m$. We scale the update step also by the return $g_t^m$.
    - The next trick is to normalize the gradient like this $\frac{\nabla \pi(\sim)}{ \pi(\sim) }$. This is done, because it kind of equalizes for different probabilities. If we were not doing that, we will apply bigger changes where the probability is already large. This normalized gradient, by some law of calculus, then turns into $\nabla \ln ( a_t^m \vert s_t^m, \theta) $ .
    - The REINFORCE algorithm as a big problem, which surfaces if the rewards always have the same sign. If the reward is always positive, the algorithm will never learn to *not do things*.
    - That is why we use a baseline $b(s_t^m)$, which is subtracted from the return like this:
        $    \theta \gets \theta + \alpha (g_t^m - b(s_t^m)) \nabla \pi ( a_t^m \vert s_t^m, \theta )$
We can choose many different things for the baseline. It cannot be a function of the action though. A reasonable choice would be the value function (or it's approximation). The difference between return and baseline then is positive for actions that lead to a higher than expected return and negative for actions that lead to a lower than expected return, and the weight update punished the latter while favouring the former.
    - Quote: *Since the value function needs to be learned before we can properly judge actions, we give the value function a larger step-size.*
    - He then introduces the policy gradient theorem.
- Viswa this morning recommended DDPG to me, since it is kind of a basics approach with one actor and one critic that estimates the action value function. It is also the algorithm I saw being used in the other RL-in-communications papers.
[Deep Deterministic Policy Gradient — Spinning Up  documentation](https://spinningup.openai.com/en/latest/algorithms/ddpg.html)

    This is the description of DDPG from openai spinningup.
DDPG is used for continuous action spaces. It uses an estimator for $Q^\ast(s, a)$ and can be seen as the extension of Q-learning to the continuous action space case.

- We cannot take the action that maximizes the Q-function, because there is an infinite number of actions. Instead, we rely on taking the gradient of the Q-function with respect to the action.
- I left way more notes on DDPG in my physical notebook. Together with the spinningup documentation and the code they have on github, I think I should be able to understand exactly what is going on. Some things I already noticed:
        - All updates to the target networks are done strictly using the polyak update rule
        - What we call "loss" in ML does not necessarily have to be [prediction - target] or, more generally, be based on the difference between two numbers/tensors. Rather, it is something that we minimize using whatever optimizer.
In DDPG, the actor network update does not calculate any difference between target and prediction. Instead, the "loss" that we calculate is the expected value (actually: the mean) of the Q-function (actually: it's approximation), given that we take the actions that the actor provides. We then use the negative of this loss, give it to our optimizer, and it will try to minimize this term by updating the weights of our actor.
        - In the neural network analogy, the input to the actor is the state. We take the actors output, feed it through the Q-network and then minimize the negative output of this Q-NN. In the gradient step, we fix the parameters of the Q network since we do not want to update them here.
This can be seen in lines 200-204 in the ddpg.py file on github.
[Github](https://github.com/openai/spinningup/blob/master/spinup/algos/pytorch/ddpg/ddpg.py)

[Github](https://github.com/openai/spinningup/blob/master/spinup/algos/pytorch/ddpg/core.py)

### Thursday 19.02.2026

[Reinforcement Learning By the Book](https://www.youtube.com/playlist?list=PLzvYlJMoZ02Dxtwe-MmH4nOB5jYlMGBjr)

    Watched this playlist from *Mutual Information* on reinforcement learning. I found out that what I actually have is a non-episodic environment, since there is no terminal state in my lab-problem. I can also not observe the whole state. Having a temperature measurement for example would be very beneficial for the agent's input.

- I also learned what the term in "soft" in "soft policy" means. It refers to the fact that there is a non-zero probability of taking each action from each state, kind of like $\epsilon$-greedy. This leads to exploration.
- I also feel like I understand TD-1 and Q-learning a bit better now. I am wondering whether those methods help me advance in my problem. Well they can be used for non-episodic cases I guess because they do not wait for the end of the episode in order to make an update. However I think that, by nature, they try to learn the action-value function in a tabular case.
- Maybe I should really make sure to understand those two properly and then extend them to function approximation in my head. Because I feel like I am finally starting to bridge the gap between the theory and how to use `loss.backward` here.
- In the videos he sometimes really pointed out the target in the function updates. In the case of the state value function with TD-1, you take a step, observe the reward and new state, and then you update the value function from the first state by calculating the loss between **a** the approximation of your value network for the value of the current state and **b** the prediction of the value of the next state (also from the network) plus the actual (discounted) return.
- These methods in the end give you a pretty good estimate of the state/action value function. What do we do from there?

### Wednesday 18.02.2026

[Soft Actor Critic is Easy in PyTorch | Complete Deep Reinforcement Learning Tutorial](https://www.youtube.com/watch?v=ioidsRlf79o)

    Watched this video on SAC in PyTorch. He mentions that TD3 is pretty equivalent to SAC. The soft in soft actor critic means that we have a standard actor critic but at the same time we control the exploration using a temperature parameter. It controls how much we try to maximise the policy's entropy vs. the reward (entropy refers to how uncertain/non-deterministic the policy is)

- 4.8

### Monday 16.02.2026

- Sign up for Leif's Journal club for 5 ECTS
- When using the scaler communication system, the N0 should be 1e-1, since that gives me a SER of 1e-3. Also, do not confuse log and log10 anymore!

### Friday 13.02.2026

- There are some things that are not going right with the RL in communications notebook.
So eventually, the agent will have to rely on the SER as a part of the state (maybe with history, maybe a function of the SER) in order to sample actions. Right now I am simply learning a position in state space were it should go, which does not even work properly.
- Then there is something else which I don't understand, namely the policy NN, which gives me a tensor of shape [1, 300] back when I feed one of shape [100, 1] into it. I would expect something like [100, 3].

→ on Monday, make an overview on paper of what I am actually doing, what the policy and value net are trying to achieve and so on. I need the overview which is scrambled in my head right now.

### Tuesday 20.01.2026

- Met with Francesco to do some planning for my lab work, was added to the lab booking system, booked a table and some equipment. Current to-dos:
  - [ ] Get familiar with the booking system and the equipment
  - [ ] Do the laser safety training
  - [ ] Register for access to the lab (QR code next to the door)
- Francesco recommend studying three papers:
  - [ ] Ognien: Gradient-Free Training …
  - [ ] Experimental validation of machine-learning based spectral-spatial power evolution shaping using Raman amplifiers ([Link](https://opg.optica.org/oe/fulltext.cfm?uri=oe-30-25-45958))
  - [ ] Optimization of frequency combs spectral-flatness using evolutionary algorithm ([Link](https://opg.optica.org/oe/fulltext.cfm?uri=oe-29-15-23447))

### Wednesday 14.01.2026

- In assignment 4 of course 34242, the provided code in `CommySys.py` does not make sense at one point:
The calculation of error rate compare the symbols the were decoded (which come from `sym_map_ref`) to the transmitted symbols, which come from `sym_map_W`. So for any $\mathbf{W}$ other than $\vec{1}$, all the symbols will be wrong.
- To fix this, the symbol generation function should not only return s_k but also a_k (see lecture slide 43). Then the h_fun should compare a_k to what comes out of the decoder.

### Monday 22.12.2025

What I learned from Proakis chapter 8.6.2 today:

- Zero forcing equalizer: imagine a communication system described by the pulse shaper, the channel response, some additive noise, the matched filter and an equlizer (see figure 8.36). The pulse shaper and receiver filter are matched to each other to jointly form a raised cosine. Then, the equalizer has to be chosen in a way that exactly cancels the channel response $G_E(f) = \frac{1}{C(f)}$. This will completely cancel any ISI at the receiver. The coefficients can be found via the zero-forcing condition, where we set the total impulse response to be zero at all sampling times $t=nT$ other than $0$, hence the name.
- The zero forcing totally eliminates ISI, but can lead to noise enhancement in the bands where $C(f)$ is tiny. This is due to the fact that zero-forcing only considers inter symbol interference but not the additive noise.
- An alternative is to miminize the combined power of the inter symbol interference and the additive noise, called minimum mean squared error (MMSE) criterion. Under known channel conditions (or by using a pilot sequence) we can calculate the optimum filter coefficients for the FIR filter equalizer.

### Friday 19.12.2025

- Proakis: Communication systems engineering chapter 8.6 talks about designing filters for zero ISI when there is a know channel distortion. Also it contains a part about equalization and including DFE and MLSE, which I should study both.
- Found this part about noise and filtered noise interesting:

![Image.png](Assets/Journal.assets/image%20(25).png)

### Tuesday 09.12.2025

- The RRC benchmark performs worse than the NRZ case. This should be invesitgated from inside a jupyter notebook. The roll-off coefficient is currently at 0.5, this could incluence the result. I also adapted the training-SNR to a higher level, without success.

### Monday 08.12.2025

- RRC is another benchmark that is missing, with the same number of taps as the FIR-AEs

### Thursday 04.12.2025

- Ported all the optimization and whatever of the benchmark and the autoencoder system to a notebook that runs everything as batch jobs.
Also made a template for batch jobs so that it will be easier to run stuff that way
- I also started to make a file where I make the autoencoder and benchmark systems children of a parent communication system. The advantage is that I don't have to keep track of two different files when I want to change e.g. the way the SER is obtained.
This has not been tested yet
- Results look good at the moment, almost too good as the pulse shapes kind of look like RRC
I have so far only run the back-to-back case, would be interesting to see how CD changes the results. Also the oversampling in the DSP is quite high.
- One thing that I cannot totally process yet is the correct index shift. So far this is just guessing. I think the ideal point will be different depending on the modulation format and probably also the symbol rate.
- The shift should also be part of the optimization. However the way I implemented it right now does not work for optimization, since the index shift is discrete. I should check out how far a learnable phase shift behind the MRM can actually shift the signal and if that is enough to find the optimum opening.

### Wednesday 03.12.2025

- Quickly discussed filter bandwidths with Francesco. It makes a big difference whether we consider a filter to be in the optical or the electrical domain. See [Filters](../Knowledge/Filters.md). All the lowpass filters in my current system are electric / operate on real valued signals. Therefore I will reconsider how I define their bandwidth.
- Make sure to only use complex valued signals where I actually need them!
- Make sure that Vpp is actually the peak-to-peak voltage
- Make sure that Vpp and Vbias have realistic values (clip)

### Monday 01.12.2025

- What I read in the paper *Silicon-Based Microring Resonator Modulators for Intensity Modulation* by Lin Zhang:
    - The input fields to a MRM experience a sharp phase transition near the resonance, which leads to chirp.
This is not a problem for very short reach transmission but with increasing accumulated dispersion becomes worse.
    - MOS capacitor electrodes operate at hole accumulation regime. […] The carrier density in the electrode is modulated over time. Spatially, the carrier density is a 2-D distribution over the electrode cross section. It can be modeled to obtain the effective index change of a guided optical mode.
    - Three operation regimes:
        - **Type I (undercoupled)** when the coupling between ring and WG is weaker than the round trip loss
        - **Type II** **(overcoupled)** when the coupling between ring and WG is stronger than the round trip loss. (this is me, round trip attenuation ~0.94 at 0V)
        - **Type III** when we consider a dual waveguide structure.
    - The cavity Q-factor relates to the photon lifetime via $\tau=Q/2\pi f$.
    - "There is an overshoot at rising edges of the pulses for types I and II, which results from interference between the CW input field and the optical wave coupled out of the ring. When coupled out of the ring, the optical wave interferes with the CW, resulting in the overshoot. The cavity of an overcoupled MRM stores enough energy to deplete the CW."

My ring is overcoupled. At 0V, the round-trip attenuation is 0.06 (=1-0.94). Since sigma is 0.919, a fraction of 0.081 is coupled into the ring from the waveguide. After one roundtrip, (?)

- Capacity Limits of Optical Fiber Networks by René-Jean Essiambre has a good section on signal to noise ratio, see section III. C.

### Friday 28.11.2025

- Find out on Monday: what is noise equivalent bandwidth?
- Today's noise considerations:
    - The lowpass-filtering in the photodiode does shave off some of the power of the signal, even when most of the signal power lies inside of the LP-filter's bandwidth
    - The noise power is bandwidth times noise-PSD, and so since this PSD is $N_0/2$, we get $P_\text{noise} = BW_\text{PD} * N_0/2$.
    - What I am doing now is to apply the receiver sided filter (at the moment RRC) to the signal and to some noise separately. Then I rescale the noise to match the SNR, however if I do that I am off the SER theory by 3dB. So what I do is rescale the noise to fit 2*SNR, which is really frustrating because I don't understand.
The way I calculate the noise power now is $ SNR = \frac{P_\text{sig}}{P_\text{noise}} \Leftrightarrow P_\text{noise} = \frac{P_\text{sig}}{\mathbf{2} \cdot SNR}$
- When I use the above (stupid) SNR calculation, I exactly reach the SER theory, when using RRC filters, no other bandwidth limitation and square law detection.

### Thursday 27.11.2025

- It's actually the NRZ shaping that fucks up my signals:

![image.png](Assets/Journal.assets/image%20(15).png)

![image.png](Assets/Journal.assets/image%20(16).png)

    Not only is the eye opening much lower, also I have to shift the signal (`torch.roll()`) in order to align the opening with the sample times.

### Wednesday 26.11.2025

- The filtering is a big problem still. Especially the RC-filters mess up my eye diagrams. I have actually no idea what I am doing, like is a filter supposed to attenuate the field or the power by 3dB at the cutoff frequency? What about single sided / double sided bandwidth? 
What is going on with the phase? And what about low-pass filtering a current rather then an electric field? Do I take the absolute or the real value of the filter output?
→ Speak to Francesco about this
- ~~Right now I switched to 4th order gaussian freq. domain filters for the ADC and DAC and 4th order bessel filters for both RC-LPFs~~ 
Right now I have disabled both RC LPFs and am only using 4th order Gaussian freq. domain filters. I am also shifting the signal by 3 samples (@N1_sps) but still have no idea where the shift comes from 
Now I actually use brick wall filtering

### Monday 24.11.2025

- Make sure that all filters work as expected (looking at you GaussianFIR)

### Saturday 22.11.2025

- Implemented a class called `RC_lowpass` in `lib_v02.filters`. It's total (two-sided) bandwidth is defined at initialisation. The power of an incoming signal is attenuated by exactly 3dB at the cutoff frequency ($\pm \text{BW}/2$).
I will use this LP-filter for the photodiode modeling as well as for the MRM-RC-junction

### Friday 21.11.2025

- Some definition of OMA and EO-bandwidth (or rather S21):

![Image.png](image%20(26).png)

        Hui Yu - Trade-off between optical modulation amplitude and modulation bandwidth of silicon micro-ring modulators

- Does the model from Erwan accurately (or at all) model chirp? He has this paper called *Frequency Chirp Characterization of Silicon Ring Resonator Modulators* from 2022.

### Tuesday 18.11.2025

- From Christophe and Francesco, I got the following comments:
  - [ ] Placing the noise source after the channel is ok, as this is physically closer to modeling the thermal noise of a photodiode. Noise in the channel could come from amplifiers.
**→ I should transition into calculating noise as thermal noise**.
  - [ ] Christophe talks about the lowpass behaviour of the PD, which according to him leads to a tradeoff between noise and ISI. He says that the impact of ISI is studied by introducing a LPF. Modeling the PD with an analog bandwidth limitation could relieve somewhat the job of the following FIR.
  - [x] Francesco asks why I am using both a NN-decoder as well as a FIR filter in the receiver, when the NN can also do the FIR's job.
  - [ ] What is the physical meaning of the FIR after the MRM
  - [ ] What is the EO bandwidth of the MRM
  - [ ] What are the TX and RX FIR compensating for? Bandwidth, nonlinearity?
  - [x] Is the noise just AWGN? What is the theory line?
  - [x] What are Vpp and Vbias, do they change between RRC and FIR?
  - [x] I assume you keep in mind that the dephaser PN junction works in depletion (and limit the voltage range accordingly)?
  - [ ] How was RRC chosen as a reference? Is it a good reference?
  - [ ] Is the case which we are considering a transmission over BW limited channel?
  - [x] How are the MRM parameters chosen, where does the a/phi vs. V curve come from
  - [x] Is there a RC BW limitation in the ring?



### Monday 17.11.2025

- Added chromatic dispersion before the lowpass channel select filter. I am not sure whether to model this system in the O-band or in the C-band. Both come with different advantages and disadvantages.
In the O-band, I will have to consider nonlinear effects because of phase matching. However the effect of dispersion in the linear regime is less pronounced. In the C-band, the effect is more equal for all channels, once I got to WDM.
- I started to use an additional FFE in the RRC-system today, behind the downsampler so at 1sps. It showed some mixed results in terms of convergence. This should be investigated further. Since a timing error can clearly be seen in the eye-diagrams, the RRC system should get the ability to compensate for that.
- In future optimization runs, I will have to pay attention to which of the parameters are enabled for the optimizer. Before, I used to freeze the constellation points for the first 75 epochs and the unfreeze them. Now they are optimizable by default, however they should be initialized equispaced and the decoder should have time to find some sensible decision regions.
- I constrained the peak to peak voltage parameter to a maximum of 20V. In some optimization runs, I would see something like 45V which I do not think makes sense.
- I often see the detuning being decreased linearly for multiple hundred epochs and the loss is not really going down. It does not seem to slow down after many epochs, so far I have not found a number of epochs that allows the detuning to stop being increased (negatively).
I think a negative detuning generally leads to higher extinction ratio, so it is preferred here. I could try and find detuning values that the RRC system converges to normally and use those as initial values. Then maybe the optimizer won't need to keep changing it. A value between -1 and -2nm seems reasonable, at least for 80GBd, PAM2 at 3km.
- I now also discard 5 symbols at the end and the beginning to avoid transient effects.

### Saturday 16.11.2025

- Implemented the LPF as a brick wall filter, it's only job is to limit the bandwidth that the trainable FIRs use. I can clearly see some improvement in terms of SER when also optimizing those.

### Friday 14.11.2025

- The source wavelength could also be subject to the E2E-optimization. It would probably make sense to optimize the detuning rather then the source wavelength directly and the optimizable parameter should be measured in nm or even pm for numerical stability.
- In the system that has a DSP sampling rate that is not strictly 2sps, the scaling by the resampling process has to be inspected again. It worked for 2sps but now it seems that the signal power is not maintained in the resampling process (can be seen from the spectra).
- I inserted a low pass filter somewhere because the filters otherwise do not have any bandwidth limitation when they are optimized. I opted for a AWG filter as an optical channel select, because that makes sense physically. I now still have to make sure that the system converges with this filter and find a suitable bandwidth.
→ remove the ring from the simulation again and see if the system converges onto the theoretical curve when the filter is there, decrease the bandwidth as much as possible

### Thursday 13.11.2025

- I built a system without an MRM and without CD now, which seems to be working. It is located in the notebook 'notebook' in section 'blab lab'. Makes sense.
- I went through a lot of trouble to make sure this actually is able to reach the theoretical SER that I calculated on Tuesday. Well I just noticed that the roll off of the RRC has to be high, like above 0.5 for the system to work. Other than that I think it works for all kinds of PAM-M constellations as well as sampling rates sps above 2.
The noise source was a mess that took me all day to fix and I'm still not convinced this is a good way of doing it. I have no idea how the symbol rate influences the noise PSD/variance. It makes sense that it would scale with the oversampling factor. 
I even have the square law in there now and it still works. The constellation points are frozen until the decoder has found something sensible and then converge to compensate the square function.
The constellation points are constrained to the interval [0, 1], which is good I guess because then the received signal also always has the same scale, no matter the number of constellation points. At the receiver I also want to have the signal limited to [0, 1] in the absence of noise. To achieve that, I have to multiply the output of the RX filter by 4 (??????) for whatever reason, this is stable across different sps. Also, all this only works if the pulse shaper is **not** normalized but the RX-filter is.
- I guess the only thing left to do now is to resample the signal so that I can use the MRM, and once this works I can actually add the MRM. Then of course the theoretical SER will not be valid anymore.
Maybe I will have to change to the received optical power as the sweep parameter and actually model the thermal noise of the photodiode.
- Worked on the MRM model as well, implementing what Erwan told me yesterday, the direct calculation of a(t) instead of going via $\alpha(t)$ first. Also the ring now is a bit different, as in it has a radius of 10$\mu m$ now and not 20 anymore.
- In the forward pass, I also added $\lambda_\text{source}$ as a parameter, so it is more explicitly specified now and not only implicitly via the detuning parameter.
- When I modulate the ring with a NRZ signal, I see an optical output power that is greater to 1, which also probably means that the electric output field in these moments is larger than 1, which I am not sure whether this is physically plausible. I should check in Matlab with Erwan's simulation whether the output looks the same. (see interactive plot in `playing_around_with_MRMs`)

### Wednesday 12.11.2025

- I want to now think again about what the next steps should be for a CLEO submission:
    - The MRM model from Erwan considers an electric input field of a single wavelength, defined be the parameter `MRM.detuning`. This parameter is used in the calculation of $\phi(t)$ from $V(t)$.
I believe I should adapt this model so that is is capable of handling any kind of input electric field, especially for the case of multiple cascaded MRMs for WDM.
However this seems unnecessary for CLEO. The system I am considering here uses an MRM to modulate the field of a single laser. I should plot the input spectrum (RRC shaped pulses) vs. the output of the MRM and see how similar they are, or rather make sure that the spectral content of the modulating voltage gets forwarded through the ring.
    - Before I optimize a system that has all the stuff including a MRM, I should make sure that everything else works properly. So reconsider the system architecture, and then gradually include all the elements one by one always making sure the system behaves as I would expect it and converges.
- When using both a NN encoder and decoder, I often saw that the encoder learned to have multiple constellation points at 0. I think this is due to the fact that the decoder is initialized randomly and both networks are not matched at the beginning of the optimization. I then disabled optimization of the encoder for the first 50 epochs and enabled it after, so now the constellation converges more reliably.

### Tuesday 11.11.2025

- I figured out a way to calculate theoretical values for symbol error rate in M-PAM when the symbol points are in {0, 1, 2, …, M-1}. I did so by reading through Proakis - Communication Systems Engineering and adapting the derivation to the changed symbol points, see [Bit Error Rate / Symbol Error Rate](../Knowledge/Bit%20Error%20Rate%20_%20Symbol%20Error%20Rate.md). Now I can make sure that the IM/DD system simulation works as expected.
- I also made some nice analysis of the microring modulator. In the figure below, the bias voltage is swept and the transmission of a constant signal is plotted vs. the detuning of the wavelength.

![image.png](Assets/Journal.assets/image%20(17).png)

- I achieved this by changing the detuning parameter in the calculation of $\phi(t)$. However this left me with some questions
    - When I want to simulate an array of rings, in which each ring modulates one wavelength of a frequency comb, I need to calculate the electric field at the output of the first ring, forward that through the second and so on. However the MRM model calculates a transmission coefficient as a function of time, depending on the applied voltage. So far, I always used a constant value of 1 as the input electric field. If I have an actual signal, the multiplication with 

### Monday 10.11.2025

- Asked Francesco about my considerations about where to add noise in the system and he confirmed it would make sense to add noise just after the photodetection. This makes it a lot easier for me to make sure my IM/DD system works properly, since the noise is still Gaussian.
He also mentioned to note that while the thermal noise has different levels, the shot noise PSD is always the same.
- Read the paper with the cascaded microrings from Stephan Pachnickes group. They do not modulate the rings themselves. And they also consider effects like change of temperature due to ingested power and nonlinear optical effects like Kerr, two photon absorption and free carrier dispersion.
I'm not so sure anymore whether my model can actually help them in their optimization.
- Their work is numerical only (at least their JLT publication is). They do name a lot of parameters that I could use for my simulation set up though. They operate in the O-band.
- I also went to this lunch-talk given by a neuroscientist about how to train your brain. It had some parts about the brain itself and about how to improve it's functionality and the memorization ability.
- One interesting point was the 'get out of your comfort zone' part, which states that your brain learns from mistakes (just like a neural network). If you want to learn something new, you can 1 choose to do something completely novel, i.e. something that you don't know how to do yet, you can 2 choose to get better at something that you are already able to do or 3 perfect/master a skill that you are good at already.
- He also talked about desensitizing the brain. In an experiment, participants had one eye covered by a patch for an extended period of time. When comparing how much light intensity was necessary to excite a reaction in this eye, it took a lot more light after the eye had been in the dark for a while.
A similar (way more cruel) experiment was when young kittens also had one eye covered while growing up. When the cover was removed once they had grown up, they were left blind on that eye, showing that the brain does not retain functionality if it is not used regularly.
He mentioned those examples to explain how we can judge whether or not to use Chat-GPT for certain tasks. If you use LLMs to do a certain task for you, you will eventually becomes worse at performing this kind of task yourself.
- One last thing that I want to remember here is 'Bloom's taxonomy'. Die kognitive [Bloomsche Taxonomie](https://de.wikipedia.org/wiki/Blooms_Taxonomie) besteht aus sechs Stufen, die in wachsendem Maße die Komplexität des Denkens beschreiben. Die Stufen sind:
    1. erinnern: Fakten und grundlegende Konzepte abrufen. 
    2. verstehen: Ideen oder Konzepte in eigenen Worten wiedergeben.
    3. anwenden: Informationen in neuen Situationen nutzen.
    4. analysieren: Verbindungen zwischen Ideen herstellen.
    5. bewerten: Einen Standpunkt rechtfertigen.
    6. erschaffen: Eine neue oder originelle Arbeit entwickeln.



### Friday 07.11.2025

- One thing that probably went wrong so far in my SER calculations is that I did not implement an optical filter for noise rejection! So I was taking in all the noise outside of the band of interest, heavily reducing the signal to noise ratio
- What is self-biasing in MRMs?
- Was ist eigentlich gerade mein Ziel? Ein Paper einreichen bei CLEO
In dem Paper möchte ich zeigen, dass E2E learning die Übertragungsqualität von IM/DD Systemen die MRMs nutzen verbessern kann. Metrik dafür entweder BER bei gleichem SNR und Distanz oder gesteigerte Distanz bei gleicher BER und gleichem launch power.
Was muss ich dafür erreichen? 
    1. Brauche ich eine Simulation, in der die Filterkoeffizienten und die constellation points konvergieren und nicht irgendwelchen Müll ausspucken
    2. Das Signal das ich auf die Glasfaser schicke muss sinnvoll sein. Ich muss also sicherstellen, dass ich tatsächlich in der Intensität moduliere. Wenn ich den MRM benutze ist das auf jeden Fall gegeben. Wenn ich eine Simulation ohne MRM baue, in der das Signal in der Glasfaser ausschließlich reelle Werte annimmt, dann muss ich sicherstellen dass diese immer positiv sind.
    3. Ich brauche sinnvolle Benchmarks.
    4. Ich möchte gerne sicherstellen, dass die Simulation valide ist. Das finde ich gerade noch etwas schwierig. Ich habe nämlich keine theoretische Referenz-BER, die ich einfach so auf dieses System anwenden kann. Selbst wenn ich OOK benutze und das Rauschen hinter die Photodiode verschiebe, dann sind meine Signallevel nicht mittelwertfrei, also wenn ich eine Null sende kommt nicht ein Strom von 0A aus der PD. Dadurch ist dann die Energie pro bit nicht direkt proportional zum Abstand der empfangenen Level für 0 und 1 und die BER Berechnung von Proakis nicht mehr gültig.
Eigentlich müsste es ja möglich sein, mit einem MRM die optische Intensität am Ausgang auf null zu bringen, bzw. auf einen extrem kleinen Wert (-20 dBm oder so). Um zu verstehen wie ich dahinkomme ist es sinnvoll, den MRM noch besser kennenzulernen.

### Thursday 06.11.2025

- Started to read Kumar and Deen - *Fiber optic communications: fundamentals and applications*. Starting on page 368, the derive the bit error probability for direct detection OOK systems, which I think is nice and important for me
- Added this line to my offline copy of symbol source:
`if type( constellation ) is list: constellation = torch.tensor( constellation )`

### Tuesday 04.11.2025

- For the last two days, I was struggling with making an system work really. I would always have systems that did not converge during trainnig, even if they were just a pulse shaper, AWGN channel and matched filter. I tried to make a minimal system with only a symbol source, AWGN channel and a neural network decoder. It works perfectly if I use constellations that are symmetric around zero, but if I use for example [0, 1, 2, 3] as PAM-4 levels, the SER is much worse.
I now believe that the calculation of power is not accurate in these cases. The `calc_signal_power` function was written for coherent detection. I have to make sure I understand how to caluclate power in a case where the signal in the fiber is represented by real numbers only, and also how to calculate $N_0$ and the SNR in those cases.

### Friday 31.10.2025

- I did a lot in the MRM simulation. One thing that definitely needs double-checking is that I implemented the interpolator to upsample the signal in the analog domain, but right now I'm just taking the magnitude of it's output. The output normally is complex because it operates by using the Fourier transform. However I don't think I want a complex signal there. Make sure this part works as we would like it to

### Thursday 30.10.2025

- I removed the last loop from the MRM model, now it is so much faster hehehe, great success!
- It is a bit hand wavy though, I am not sure that I am handling the indices right, especially since in the big sum, we are run from n=1 to nmax and in the big product we go from m=0 to n-1, really confusing. However, they way I have implemented it right now seems to be working fine when checking against the small signal approximation
- I have started to optimize V_bias and V_pp in the communication system that employs a MRM, with one-hot symbols and a neural network decoder. I am not entirely sure what I actually built, so I should make a schematic of the system just to be sure. Also I am not sure what exactly I am optimizing.
- When looking at the eye diagrams, I see that the ideal sampling point is shifted against the actual sampling period. I am not sure whether this is something that is wrong with the communication system implementation, some error from drawing the eye diagrams or whether it is just due to the MRM distortions. I should try an ideal modulator to check whether it is the latter.

### Friday 24.10.2025

- Working mostly on the presentation for ACP 2025.
- Took a look at the simulation model verification part in Erwan's thesis. Noticed that I have no idea what the detuning actually means and how it incluences the transmission calculation. This is something I will also have to understand better and note down in my model description document.

### Thursday 23.10.2025

- Talked to both Darko and Francesco today about the accuracy of the MRM models. Because yesterday, I found out that even Erwan's model has a dependency on the oversampling rate. In the Matlab code, he uses 2048 samples per osciallation (spo). That leads to transmission coefficients that are extremely close to the small signal model. However, I can see that his model deviates from the small signal model even at 256 spo (in which case my model seems to be more accurate).
- Well Darko asked me why I am suspicious of the models accuracy. Well I don't really know, but the dependency on the oversampling rate makes me suspicious. He also asked me at which point the sampling frequency enters the equation, which is something I have to think about again.
- Francesco later mentioned that Christophe had talked about some methods he used to validate his model. They should be described in his thesis. I should also look them up and see how I can run the same tests.
He also suggested for me to write kind of a report on the MRM model. He said that a lot of my work in the next 2 years will be based on this model, so anything that is wrong with it right now will be an even bigger problem in the future. Bernard apparently wrote like a 30 page document early in his PhD and was able to use that for the theory part of both some publications as well as his thesis.
- This is something I also already considered, because I want to make sure that I myself understand the model completely and also understand it's limits. Francesco mentioned something like "under these conditions, I know I can trust the model", and that I can/should dedicate multiple weeks to this, again because this model is so important for my work.
- Well anyways, since I want to submit something to CLEO soon, this validation has to be kind of quick or be postponed to after that submission.

### Wednesday 22.10.2025

- How I generate the time vector for the small signal analysis makes a huge difference! Below you can see the resulting spectrum from the same simulation, with the only difference being the time vector. On the left, where we have artifacts, the time is generated as `time = torch.linspace( 0, N_samples, N_samples ) * dt`. On the right hand side, where the spectrum looks like we expect it to, we use `time = torch.linspace( 0, N_samples-1, N_samples ) * dt`.

![image.png](Assets/Journal.assets/image%20(18).png)

![image.png](Assets/Journal.assets/image%20(19).png)

### Tuesday 21.10.2025

- I had some interviews today (and one yesterday) with my colleagues to get some input on my ACP presentation. See [ACP Conference 2025](Conferences/ACP%20Conference%202025.md).
- I ran the modulation frequency sweep in Matlab using the code from Erwan. Then I exported the transmission coefficients at the three frequencies of interest and loaded them into python. What I saw was that these *exactly* match the small signal approximation, while my simulation shows a difference of multiple dB, especially towards higher modulation frequencies.
- When I showed these results to Darko and Christophe in my supervisor meeting, we agreed that I should implement it more like Erwan. That means resampling the signal to match the round trip time as a time step.
- I started to do that, but running cubic spline interpolation requires loads of memory. At 16 samples per oscillation, I was only able to forward 2^6 oscillation cycles through my model before the GPU ran out of memory. I switched to linear interpolation and that works a bit better
- Still, the results of the model that uses interpolation a way more off from the small signal results. I guess I half-assed the interpolation approach anyways, so some more investigation and dedication wouldn't hurt.
- However, I noticed that,
-  often enough, the resampling is not even necessary, or rather that the resampling factor is 1 (which happens more at higher modulation frequencies). In those cases, the resampled signal is the same as the original signal, so the resampling should not make a difference. In that case, Erwan's and my simulation should converge to the same result. Well they don't.
- Something else I noticed, although it was already late and hard to think straight, was that when I ran the frequency sweep, I would get a different result for the transmission coefficients than when only simulating a single frequency point (at the same modulation frequency). That is something that should definitely not happen. I am assuming a small typo or error is hiding somewhere. **Tomorrow I should find out where**.

### Monday 20.10.2025

- Made a plot of the full spectrum with the scattering of the three Sacher transmission coefficients. But now I see some artifact noise-floor in the spectrum from Erwan. It sits at -80 dB close to the center frequency, while before it was more like -300 dB, at least in Matlab. I already checked the datatypes, and they all are at least `numpy.float64`.
- I should run the modulation frequency sweep in Matlab again, just to make sure I do not change anything about the calculation.

### Friday 17.10.2025

- When modulating $\phi(t)$, the initial phase of the cosine directly relates to the phase of the transmission coefficient. I added an initial phase of  $ \pi$ and now the phases overlap much more closely with the small signal approximation:
`phi = phi0 + phi_ss * torch.cos( 2*np.pi * f_mod * time + np.pi )`

![image.png](Assets/Journal.assets/image%20(20).png)

    *Remark: I just found that in the paper, the modulation has a negative sign:*

![image.png](Assets/Journal.assets/image%20(21).png)

    Now even without an initial phase, the transmission phases overlap better.

- On Monday, I should make a plot of the full output spectrum for a fixed modulation frequency and scatter the theoretical small signal values in there as well, so that Darko and Christophe can understand what I am actually plotting in the frequency sweep.

### Thursday 16.10.2025

- To further validate the models from Erwan and myself against the small signal model from the Sacher, Poon paper, I now implemented a sweep of the modulation frequency. I sweep it between 1 and 100 GHz and record the ring's transmission function at the points $f \in \{ -f_\text{mod}, 0, f_\text{mod} \}$. Then I make three plots each for the phase and the magnitude of these coefficients, one for every frequency.

![Image.png](image%20(27).png)

![Image.png](image%20(28).png)

    I am not sure how to proceed here, because Darko and Francesco suggested to me that I benchmark against the model of Erwan, since it has been extensively validated.

- I guess I will focus on other stuff until my next supervisor meeting, namely the group meeting presentation for tomorrow, the presentation for ACP and then I can also start to build a communication system that includes the ring modulator and see if I can backpropagate through it.

### Wednesday 15.10.2025

- Implementing the small signal approximation from the Sacher, Poon paper today. They do it separately for modulation of $a(t)$ and $\phi(t)$. I'm starting with index modulation, in which the modulating signal is described as  $\phi(t) = \phi_0 - \phi \prime \cdot \cos( \Omega_m t)$ with $\phi \prime$ being the modulation amplitude.
Equation (24a) gives a transmission formula in the frequency domain for a specific modulation frequency and amplitude. In the formula, there is a $\delta(0)$ which I don't understand and which is not explained or defined. I am assuming it's value to be $1$.
- In order to compare this with my implementation and the one from Erwan, I have to generate $a(t)$ and $\phi(t)$ separately, because only one is modulated in the small signal approximation. I will have to also copy each mapping from those functions to the transmission and move them to the notebook for easier comparison.
- Well I did all of the above now. Took me a while to understand that Sacher and Poon only calculate the transmission coefficient for $f \in \{ -f_\text{mod}, 0, f_\text{mod} \}$. So now what I do is create $a$ and $\phi$ for the index modulation, pass them through the model from Erwan and myself, calculate the FFT of the transmission function and get the values of $T(f)$ at $0$ and $\pm f_\text{mod}$. Then I make a scatter plot and compare the results with the one from the small signal approximation. I don't think I can really say anything about the result yet. The phases seem to be ~~a bit~~ very off, but I think this might not be that important, especially compared to the magnitude. I am also just unsure how big $\phi \prime$ can actually be before it is no longer $\ll 1$.

### Tuesday 14.10.2025

- I asked Jasper about my problem and we tried to increase the precision of the variables (from float32 to 64 and complex64 to 128). This works now, although the noise floor is still higher than in Matlab.
- I then translated the Matlab code from Erwan into Python and set it up as a class. I also copied the E_out from Matlab over to the hpc as a .mat file to make sure my Python copy works properly. The NMSE between the Python E_out and the one from Matlab is 1e-31, which is reasonably small.
- Now that I have the benchmark in Python, I can more quantitatively describe the differences. The following is a screenshot of the signal modulated at 1 GHz:

![image.png](Assets/Journal.assets/image%20(22).png)

- So I guess there is some scaling difference between my and Erwan's simulation, and there might be a phase shift. I am not entirely sure whether my output signal is a true sine. Started to fit a sine wave to it by hand but I should do it a more systematically, especially the initial phase.
- Right now I don't have any intuition as to what could be going wrong here and causing the difference between my signal and the one from Erwan.

### Monday 13.10.2025

- I tried all day to get the MRM model right. I cannot seem to avoid high frequency artifacts in the output of the modulator. For the same electrical and optical input, I get the spectra seen below as the optical output, on the left from Erwan and on the right from my own simulation. I guess -100 dB is quite low, and I am not sure if it just a matter of numerical precision.

![Image.png](image%20(29).png)

![Image.png](image%20(30).png)

- Well the output signal actually looked *way* worse until the end of the day. The thing I used to come here was to not calculate the cumsum of phi and use this as the exponent of the complex rotor in the last term of the transmission equation. Instead, I calculate a cumprod of complex rotors where each term is a complex rotor itself. It does not make any sense to me why there would be a difference, but maybe there is an overflow or so at one point? No idea.
- Still, this result is not very satisfying. While I do avoid some of the high frequency artifacts, at the same time the amplitude of the signal seems too large? More on that tomorrow.
- At the beginning of the day, the startup behaviour was also messing stuff up. I often saw a transmission larger than 1, which is not physical. The problem is that at the beginning, I have to apply some value of $a(t)$ and $\phi(t)$ for negative times. The way it is implemented right now, the end of the signal is taken for those negative times, but this is also not very good and has to be fixed.

### Friday 10.10.2025

- Started to validate my MRM model vs. the Matlab simulation from Erwan. I can see that there is some weird but expected transient behaviour at the start up. Also, something is going wrong with the calculation of $a(t)$. It is larger than one always, which is non physical. That also leads to the transmission $T(t)$ being larger than one, which makes the output power larger than the input power.
- My first guess is that this is because of the polynomial fit and the negative voltage drive, as the biasing is -7V and the peak-to-peak driving voltage is 1V. I should inspect that on Monday. It does confuse me a bit, because if $a$ is larger than one in my simulation, it should also be in the Matlab version from Erwan. Also something to look out for next week.
- I think that if my model works correctly, I should be able to validate it fully on Monday, so that I can start optimizing from Tuesday. I am still working in a messy way as I have not yet decided on a suitable folder structure.
- Something else to properly write down and document is the calculation of $a_0$ and $a(t) = a_0 + \Delta a$, so far I just freestyled it to make the simulation run somehow. Maybe that's actually the reason why something is going wrong!

### Wednesday 08.10.2025

- Continued the work on modeling microring modulators today. I now pre-calculate the cumulative product of $a(t)$ and the cumulative sum of $\phi(t)$, which before were calculated for each `k` and for each `n`. Then I also removed the for loop for `k` by making it into a torch matrix multiplication, which significantly reduced the computation time. I think I should also look into whether I can remove the for loop for $n=1$ to $n_\text{max}$. Right now, computation time is very low but once I run hundreds of simulations, it might become a problem.
- I wonder whether this model can actually be used for error-backpropagation, I can right now not name a reason why it should not.
- Tomorrow I have a supervisor meeting. Darko wants to discuss a submission to either OFC or CLEO. I was gonna suggest to submit something about MRM modeling with a surrogate model, but first I have to find out whether a surrogate model is actually needed.
- Other than that, I would like to discuss the simulation workflow. I prepared some slides about it. The input to the model should be an electric input field and a voltage, and the output should be an electric field (optical).
However, the formula I implemented calculates the field transmission factor as a function of $a(t)$ and $\phi(t)$. I want to discuss how we should go about the functional mapping of the voltage to those two quantities.
- I guess I would like to agree with the others on how me model this mapping and especially make this plan future-proof. Once we want to try this in an actual experiment, how will be adapt the simulation model to the actual MRM?
- Tomorrow morning I want to include the MRM model into a very tiny communication setup, and look at eye diagrams. Include those into the slides.

### Friday 25.07.2025

- I messed up the results in the benchmarking folders a bit
The folder called 'tight channels' is supposed to store the results for a channel spacing of 160GHz. But two of the scripts (DBP, FIR) had the wrong folder specified for storing the results, so the files in the normal benchmarking folder (200GHz) for FIR and DBP are now overwritten.
I moved the results files to the tight benchmarking folder, but now the results for 200GHz are missing for DBP and FIR. Also, I think I moved the scripts to the 160GHz instead of copying them, so now they are missing from the 200GHz folder.
- For future runs, I shall only simulate up to 6 dBm per channel to save a lot of computation time.

### Thursday 24.07.2025

- Did I forget to adapt the step sizes of the SSFM when training the FNO??
→ well I added that now at the generator initialization
- Met with Francesco to discuss my recent results. We agreed that I should use 16 samples per symbol when running the SSFM with 7 channels, just to avoid cutting off any spectral contents of interest.
- We also discussed performance metrics. Mutual information seems to be a more universal choice than SER and makes it easier to compare results across different systems.
Now I just have to figure out how to calculate mutual information and also what it actually is. Francesco mentioned that I could claim some ECTS for self study, I will have to ask my colleagues how to register those and what the modalities are.
- Started four jobs on the cluster (CDC, DBP5km, FIR, FIR_const). Each with 7 channels spaced at 160 GHz and 16sps in the SSFM. This is to see whether the constellation shaping also produces a gain when the channels are tight.
In the case of DBP, I also added 1.5 and 2.5 dBm, because the minimum SER seems to be in the middle between 2 and 3 dBm.

### Wednesday 23.07.2025

- I changed the calculation of the nonlinear operator in the SSFM in `lib_v02.channels`, because the channel is implemented for single polarization only but was using the Manakov equation. So what I changed was to take away the factor $8/9$ and replacing it with $1$. I do not expect the SER curves to have a qualitative difference, but they might be slightly shifted.
- I started the batch jobs for `FIR`, `FIR_const`, `CDC` and `DBP_5km`, saving the results to a separate folder.
- I also continued work on the FNO. And I got it to work! It can now approximate signal propagation of a single 100km fiber span including attenuation, chromatic dispersion and nonlinearity. Wooooooow!
- I did all this at 64 sps (I think). Now a couple of things have to be done:
    1. Document all the code and what it does, also figure out how to apply this for different sampling rates and signals that have a different length than the training signal.
    2. Figure out a nice use case for me. Like, can I use this for training/optimizing my equalizers? Is it faster than using the SSFM? Do the results work out of the box or do I have to retrain when I use the actual SSFM?
    3. Is it still accurate, even if I concatenate many spans? And if I add noise from the EDFAs?
    4. How can I train the model to work for different powers without retraining? My current idea is that I should adapt the `calc_signal_power` function so that it puts out multiple values for each element in the batch dimension. Then I can also adapt the `el_optic_modulator` (or rather adapt a copy) and create signals that have multiple different powers for each element in the batch. I believe it is important to do it this way, so that one optimizer step does not update the weights for one signal power only.
- I saw that using exactly 2 layer yields the best results in terms of MSE between input and target. Neither using more nor using fewer makes the result any better. Also, the activation function that worked for me is `LeakyReLu`. All others did not lead to great success!
- Right now, I use the lifting layer to include 5 different values: real and imaginary part and magnitude and phase of the power-normalized input signal as well as the magnitude squared of the non-scaled input signal.
It would be interesting to look at the lifting matrix and see whether one or more of these five elements is not being used.
- Another interesting aspect is the embedding of $\alpha$, $D$ and $\gamma$. In the 'Low-Complexity Fiber NLC...' paper from Xingchen He, they embed $z$ and $\beta_2$, I am not so sure if that makes sense to me. However, this technique could be interesting for making the fiber model more flexible. Whether that is useful for me depends on how I will employ this model.

### Monday 21.07.2025

- I think it is very important to not change the `batch_size` when using a Fourier neural operator. The FFT might be messed up, because while the highest sampling frequency does not change the result of the Fourier layer, changing the spectral resolution definitely has an impact on it's output.
- Started a list of possible courses in [Planning](Planning.md). Also applied to one ML course that starts right after I get back from holiday.
- Is the linear convolution in the bottom part of the FNO applied per line? They way I implemented it just now has one set of weights for each of the $h$ rows of the signal ($h$ is the dimension of the projection space). If you use `torch.nn.Conv1d`, the individual rows are connected.

### Friday 18.07.2025

- Worked on understanding the Fourier Neural Operator stuff better. I figured out the reason why upscaling is possible even though we apply an FFT: it is because we only select the lowest $N$ frequency modes. When we upsample or downsample, these modes still correspond to the same frequency bins, because upsampling a signal that has a fixed duration just means that we get coefficients for higher frequency components in the FFT. See [Neural Operator Learning](../Knowledge/Neural%20Operator%20Learning.md).
- Together with the example FNO notebook, I should be able to code up a FNO for a single fiber span myself next week.
- I also tried to get results for `FIR_const`, but something is going wrong with `script_FIR.py` . In the notebook, under (seemingly) identical conditions, I get different (better) results compared to running the script. Fix on Monday.

### Thursday 17.07.2025

- Kept studying Fourier Neural Operators today. I have a better understanding of what is going on now, and most of it is clear to me. What still troubles me, especially in regard to the (very practical and detailed) description of how this is used for DBP in optical communication, is how and where the grid is defined/input into the system. I should probably go through the dimensions of the signal at all stages in the Fourier Neural Operator layer.
- I found a Matlab example of a FNO applied to this "Burger's equation", which is very similar to the NLSE. They actually do superresolution in the end, so I guess I could find out how it works from that example.
- I also made and optimized a system that has both trainable FIR filters as well as constellation shaping en- and decoders. It did perform better than FIR and CDC in the 7-channel-200-GHz-spacing case at 3dBm optical power per channel. I am sweeping the power now to see the SER profile. Let's see how it performs for more tight channel spacing.
- I also still want to include the optimized chromatic dispersion compensation there, hoping that I get even more gain.

### Wednesday 16.07.2025

- I started the day with working on the stuff I finished yesterday with, which was finding weights for the encoder and decoder from constellation shaping, that would be suitable for using it for QAM constellations. The idea behind this is to later use them in communication systems, but have them initialized to a QAM constellation for the earlier stages of optimization.
- Finding the weights for the encoder was fairly straight forward and can be done deterministically.
- The weights for the decoder were a bit more tricky. I have to do this using gradient descent optimisation. I tried a bunch of different architectures, noise variances, learning rates, number of epochs, activation functions etc. However the one thing that actually made the system converge to something meaningful was changing the last activation function from the decoder neural network from `Softmax` to `LogSoftmax`. 
The description of `CrossEntropyLoss` from the Pytorch website describes it as combining `LogSoftMax` with `NLLLoss`.
- I should really pay attention to activation functions and so on in the future. Changing the architecture and so on of the network did not lead to any better results, even larger networks. Only the activation in combination with the loss function was able to solve the task.
- The noise (AWGN) also does play a role. In the image below, I added quite a large amount (variance of 2.5)

![image.png](Assets/Journal.assets/image%20(23).png)

### Monday 14.07.2025

- I read the paper on 'Accumulation of NLIN' from Ronan Dar. Contrary to what I expected from the title, I did not learn a lot about how nonlinear noise is accumulated while the signal propagates through the channel.
Rather, the paper is about a fourth-order term in the NLIN which is not taken into account by the Gaussian noise model. By taking this term into account, this extended model can account for different modulation formats. Thanks for nothing.

### Friday 11.07.2025

- Discovered this guy Ronan Dar (→ [GScholar](https://scholar.google.com/citations?user=gzuJByMAAAAJ&hl=en&oi=ao)), who did all kinds of studies on NL interference. Two papers that immediately caught my eye are on Shaping gains in NL channels and on the accumulation of NL noise in those channels. The second one could have some interesting implications on the idea of denoising with diffusion models.

### Tuesday 08.07.2025

### Thursday 03.07.2025

- The storage of simulation results at this point is tedious and annoying. In the end, all I need is the **best** result of each grid point. From that result, I need the SER, the model state_dict and all the config (number of taps, channel spacing, N_average, power, etc.). Since the config is a dict, it does not hurt if there is unnecessary information. The losses are not important. Maybe the date and time of the run would be nice.
- In `script_FIR.py`, already select the best SER of the run and only store that one. 

### Wednesday 09.07.2025

- Today I started with the investigation on FIR filter lengths vs. channel spacing. Made a note about that: [FIRs in end-to-end optimization](Publications/FIRs%20in%20end-to-end%20optimization.md).
- In the corresponding folder, changed the way I use the `submit.sh` file. I was not able to pass any command line arguments to the script and therefore also not to the python script within.
So I asked claude and came up with a wrapper solution. `submit.sh` now is an executable file (`chmod +x submit.sh`) which internally submits the jobs to the queue.
- I was able to start the jobs from within jupyter. At the end of the day, I changed the folders into which the outputs are stored, did not check whether that works now. Also, storing the results (losses, models, SER list) in a dictionary seems to be a bad idea because I am not sure whether they keep their structure once saved and loaded with torch. This is where I should pick up work again tomorrow. Also push to git again to prevent losses.
- Supervisor meeting, see [08/07/2025 Supervisor Meeting](Meeting%20Notes.md#08072025-supervisor-meeting).
- I tried out the filters from the past few days again, and added the following description to the current design of `signal_adaptive_filter`:

>     This filter is a mix of a linear convolution and a signal dependent phase shift. There is a set of signal independent (convolutional) weights, and each summand in the convolution is weighted by a phase shift proportional to the magnitude (squared) of the signal at that point. This filter did not make the system perform any better than pure CDC! The optimizer adapted the phase_change_weights to be very small, effectively removing any influence of this part of the filter on the output signal.

### Tuesday 01.07.2025

- I recently saw that optimizing the FIR filters only led to improved SER in the benchmarking system. My guess was that they were just making better use of the available bandwidth, by giving a broader spectral response. So last night I had a simulation running that was using way smaller channel spacing, going down from 200 GHz to only 160 GHz at a symbol rate of 150 GS/s.

![image.png](Assets/Journal.assets/image%20(24).png)

![image.png](Assets/Journal.assets/image%20(25).png)

- You can clearly see that there is no improvement through the use of adaptable FIR filters apart from the automatic expansion of the bandwidth.

### Monday 30.06.2025

- Read the last paper that Darko sent, *Meta-DSP: A Meta-Learning Approach for Data-Driven Nonlinear Compensation in High-Speed Optical Fiber Systems*
- What I find interesting about this is the hypernetwork learning aspect, see [Hyper network](../Knowledge/Machine%20Learning%20Terminology.md#hyper-network)
- I then went on to implement this idea of the signal adaptive filters that I had. I learned that it is hard to implement something that divides the convolution weights by some amount, because that can easily lead to `NaN` errors.
- At first I was not able to make any system converge that had my `signal_adaptive_filter` in it, but then I found out that I **again** had forgotten to adapt the CD-compensator to the total link distance, which I changed for faster computation.
- I now have an adaptive filter that:
Has a set of FIR coefficients. For every output sample at time **k**, each coefficient is multiplied with the output of a neural network, which as the input takes the sample from the signal at time **k**. The neural network therefore has **one input** and **K outputs**, where K is the number of FIR taps. The network itself can be multiple layers.
At the moment, the input to the NN actually is the magnitude of the input signal's sample. Also, all weights are purely real.
- I think the next step is to play around with the weights being complex and trying some different ideas for the input neuron. It could also be the magnitude squared, the power of multiple consecutive samples etc.
- Also, taking multiple networks with different input-representations and multiplying the filter weights with all the NN-outputs could be interesting. Then, I could see from the weights which of the networks has the biggest impact on the result and use only this one in the future.
- Today I used the same filter structure in TX and RX. I have not given a lot of thought to whether this is fine or if it would make more sense to have different architectures at opposite side of the link.

### Thursday 26.06.2025

- Made a system that has an AWGN channel and RRC pulse shaping at 2sps. I wanted to see whether a neural network decoder would be able to reach the AWGN theory SER, if the receiver sided RRC was removed. It seems that this does not work.
That in turn means, that I will have to match the receiver filter to the transmitter filter in the future systems that I build.

### Tuesday 24.06.2025

- Had my first supervisor meeting with both Francesco and Darko today.
Darko did not think that my slides really showed what the problem of my PhD is.
I think he still wants more info on the **NL channel inversion** or **NL channel resistant pulse shapes** as in **what shape guarantees ISI free transmission**
In the case of the fiber channel, there is no such thing as a linear pulse that is resistant to the impairments. One cannot simply take the idea from Nyquist and map it to this nonlinear channel, because Nyquist's criterion is based on the channel's impulse response. In a linear channel, the superposition of many impulses as an input leads to the superposition of the impulse responses at the output, independent of the actual signal that is being transmitted.
In our nonlinear channel, the very transfer function of the channel is signal dependent. So I guess the only way to transmit the signal in a way that is more robust to the channel itself, the nonlinear filters has to have a signal dependent transfer function as well.
In the receiver, I will probably have to kind of invert the transmitters encoding. Or I can use the decoder from the constellation shaping, given that there is no need for matched filtering?
Maybe I should try a AWGN channel with an RRC at the transmitter and the receiver consists purely out of a downsampler to 1sps and a neural network decoder, and see if that converges to the AWGN theory. If so, then maybe I don't need any receiver architecture in order to find the good pulse shapes.

### Friday 13 .06.2025

- Read a bit in the 1-dimensional-U-net paper.
    - They reference ResNet, which stands for Residual neural network.
The two key ideas that I feel define ResNet are:
1. There are skip connections that pass on the original input to later layers
2. The part that the network predicts is not the target, but the difference (*residual*) between the target and the input. So if you pass a blurred image into the network and want to un-blur it, the network learns to predict the difference between the two.
This is also something that is done in diffusion models, where the noise to be removed is predicted.
    - And they also talk about Pixel Shuffle. It is a technique used in super-resolution (the process of generating high resolution images from low resolution ones). Here is a [video](https://www.youtube.com/watch?v=FqRYbnKXjhE) that demonstrates how pixel shuffle works.
This also helps avoiding "gritting artifacts", that you would get by using convolutions for up-sampling, and which you also have to deal with when backpropagating through a convolutional layer that downsamples (stride < 1).
Pixel-shuffle basically takes pixels from multiple channels at low resolution and arranges them next to each other in the higher resolution output.

### Thursday 12.06.2025

- Had my supervisor meeting, see [Thursday 12.06.2025](Journal.md#thursday-12062025) meetings notes
- I will have to go to China in November hehehe

### Tuesday 10.06.2025

- I tried to get the new system approach to work properly for the CDC-AWGN case. This new system is different in regard to which system components are part of the parent class and which ones are part of the inheriting system.
Through this, I want to be able to test the same system and optimization with a wider range of different DSP approaches, including constellation shaping.
See [System May 2025 edition](Simulation.md#system-may-2025-edition)
- CD compensation does not work, see RX constellation diagramm
- Changed `CD_compensator` component, now doesn't need `device` to be passed at `init` anymore

### Monday 09.06.2025

- Started today with a [video](https://www.youtube.com/watch?v=ZVR2Way4nwQ) that introduces decision trees for classification. Decision trees make a binary decision at each step, which is why I think they could be implemented efficiently in hardware.
From what I have learned from the video, the problem with decision trees is that you do not calculate gradients to find the decision boundaries, but have to do a greedy search.
- For greedy optimization, the problem in question needs to fulfill these two properties:
    1. A global optimum can be arrived at by selecting a local optimum
    2. An optimal solution to the problem contains an optimal solution to it's subproblems.

### Friday 06.06.2025

- Found this guy [Daniele Melati](https://scholar.google.com/citations?hl=en&user=j_EcLQQAAAAJ&view_op=list_works&sortby=pubdate) on the [ePIXfab](https://www.linkedin.com/company/epixfab/posts/?feedView=all) LinkedIn page. He is a resarcher in the field of optimizing photonic components. His work includes metalenses/surfaces, grating couplers, polarization and mode splitters etc. 
- If I want to reverse the nonlinear effects of the fiber in the optical domain, I need to do 1. shifting of energy between wavelenghts and 2. wavelength dependent phase rotation.
For both of these operations I need to have a specific resolution in the wavelength. This resoltuion is pretty high if I compare it for example with chromatic dispersion, which changes only by a small amount over the entire bandwidth of one optical channel.
So right now I think I have to either use nonlinear optical components for this, which operate directly in the frequency of the carrier. The other option is to downconvert the signal to something that I can handle in the radio frequency range.
I should do some reading on RF processing with photonics. The interesting thing for me (apart from getting a basic idea of what is going on there) is going to be the bandwidths that I can process. If my baud rate is 150 GBd, then I need at least 450 GHz bandwidth for 3 channels plus the guard band. And as always more bandwidth is more better.
- From Emiliano Staffoli - A Silicon Photonic Neural Network for Chromatic Dispersion Compensation in 20 Gbps PAM4 Signal At 125 Km and Its Scalability up to 100 Gbps:

>     *A BER optimization can be equivalently obtained by minimizing the overlap between the distributions of samples associated with each expected optical level, as described by (2) in [17]. Thus, we proceed with defining a function that measures the separation between the distributions.*

    The paper is quite interesting anyways. They implement a 8-tap optical FIR that is optimized via Particle Swarm Optimization and also via Adam with gradient descent.

- Microring resonators are nonlinear devices and are easy to produce

### Monday 26.05.2025

- When doing conestllation shaping, I think it would be interesting to see, whether the constellation points are the same in the encoder and in the decoder. I guess they are for a linear channel. But in the case of a nonlinear channel, the encoder might send a constellation point $c_i$ to encode symbol $s_i$, and the decoder might map a different complex number $c_i^*$ to the same symbol $s_i$.
- I would like to make a plot that shows the decoder decision boundaries. For that, train the encoder and decoder, then pass a high resolution 2D tensor through the encoder that replicates the entire 2D plane between -1 and 1 and record the index of the symbol that the decoder considers most likely. Next, make a plot with colors according to the symbols.
Also, find the 'ideal' constellation point for each symbol by saving the position that maximizes the corresponding one-hot value.

### Friday 23.05.2025

- I extended the communication system in `2025-05 benchmarking`, by implementing WDM (although I have not looked at the spectra from the optical signals yet).
- It now has a nice abstraction, and I was able to replicate the SER theory with an AWGN channel and RRCs in the TX and RX.
- Next, I installed some constellation shaping NNs in the TX and RX and was also able to make the system converge to the correct SER curve. (at 4-QAM).
When doing constellation shaping, it is really important to **add enough noise**, because if the transmission quality is too good, the network does not have to put the constellation points far away from each other.
- Also I had to make sure to use the right loss, and activate the `softmax` layer at the output of the decoder, because I am not longer using `CrossEntropyLoss`, but rather `NLLLoss`.
And still, the system does not work properly for 16-QAM???
- Darko asked me today, whether the "Learned Volterra …" paper he sent to me recently was **overlapping with my work**. I think I should read the paper again, focusing on this question.

### Tuesday 20.05.2025

- Nvidia has this software/repository for simulating communication systems in an end-to-end manner, called **Sionna**. Here is the [link](https://nvlabs.github.io/sionna/phy/tutorials/Autoencoder.html) to an example of treating a comm.sys. as an autoencoder.

>     *[Sionna](https://github.com/NVlabs/sionna)**™ is a hardware-accelerated differentiable open-source library for research on communication systems. It is composed of the following modules:*

### Monday 19.05.2025

- Watched a video on **diffusion models**. What I took away from it:

    These models are used in order to **remove gaussian noise** from (e.g.) an image. They are trained by gradually adding noise to an image until there is only noise left, and providing these increasingly noisy images as input to the reconstruction task.
In order to use these models for image generation, you can also add some embeddings of text (image descriptions) during training.

    To map this idea to my problem, I guess I could save the signal at different stages in the propagation along the fiber and use these increasingly distorted signals as data points for training a "nonlinear de-noising" (diffusion) model.

    The embeding of text is not necessary in my case, as we train to reconstruct the original signal.

    

    

### Wednesday 14.05.2025

![image.png](image%20(26).png)

### Friday 02.05.2025

- I worked on making the system that I described yesterday.
- The DSP is now fully done at 2sps. I updated the diagrams in `simulation.pptx` accordingly.
- We now use one-hot encoded tensors to calculate the loss. The loss function etc. are explained in [Simulation.](Simulation.md)
- Still, I would like to see how encoding real and imaginary part separately would work.
- I removed a lot of stuff like the accurate electro-optic modulation, coherent reception etc. to make the system more simple.
- Right now, WDM transmission is not implemented and also the channel is `random_phase_awgn`.

### Thursday 01.05.2025

Make a system that has:

- [ ] DSP that I can easily replace in both transmitter and receiver
- [ ] One hot encoding + cross entropy loss for optimization

    → also should (could) include one-hot encoding real and imaginary part separately 

- [ ] possibility to optimize constellations
- [ ] DSP in both transmitter and receiver happens strictly! at 2sps
- [ ] penalty for large variance in the received histograms

### Wednesday 30.04.2025

- Watched a [video](https://www.youtube.com/watch?v=BxQEMuk9Anc) on universal differential equations. The guy explains the idea in 55 minutes using a spring-damper-mass system:
    - We assume that we know two terms of the ordinary differential equation that describes the system and actually has three terms:
$m \ddot x + c \dot x + k x = 0$
    - Each of the terms represents a force acting on the mass $m$. Because we only know how to describe physical laws for the first and third term, and we want to predict the position $x$ of the mass, we replace the unknown term with a neural network.

![Image.png](image%20(31).png)

    - Finally, we have to numerically integrate in order to derive the quantity that we actually try to predict (the position, not the forces).
    - We find the weights of the neural network by calculating the gradients with repsect to the loss between prediction and experimental/training data

![Image.png](image%20(32).png)

    - What we obtain is a model that can make predictions about the system, based on the know parts of the differential equation and a learned term.
- Then I watched [a talk](https://www.youtube.com/watch?v=bBH8HVEr0-A) by Chris Rackauckas, who is the first author of the 'Universal Differential Equations for Scientific Machine Learning' paper.
→ I think the other video was more informative, gonna read the paper now for a bit
    - But what I took from the talk was, that this framework is especially useful if you have limited amounts of data and try to use your physics knowledge in order to get accurate predictions nonetheless.
- Learned something about [Kolmogorov-Arnold Networks](../Knowledge/Kolmogorov-Arnold%20Networks.md)

### Tuesday 29.04.2025

- the interpolator messes up the signal processing chain, meaning that when I use it, I only get garbage out.
→ I think I only looked at the real part of the interpolated signal and compared it to the upsampled and pulse shaped one, so make sure the imaginary part also fits
- I should make a whole notebook that implements a VERY basic communication system with a AWGN channel that does not need optimization, uses QAM-4 and only has source, 2sps-upsampler, pulse shaping, interpolator, channel and then everything backwards. Look at the rx constellation diagrams.

### Monday 28.04.2025

- Read Ognjen's 2021 ECOC paper (*[End-to-end learning of a constellation shape robust to variations in SNR and laser linewidth](https://ieeexplore.ieee.org/abstract/document/9606031/)*) briefly. They optimize constellation points in an autoencoder approach.
The encoder and decoder are feed forward neural networks. They map/demap between one-hot encoded vectors and constellation points. They use cross-entropy as loss function.
- I think this is interesting, because the learned mapping from symbol to constellation point happens in a neural network, but after training can be done by a look-up table.
- I then read some parts of *Memory-aware end-to-end learning of channel distortions in optical coherent communications* from Optics Express Jan. 2023.
What I found interesting, is that they assume (with good reason I guess) that there exists a mapper, which can map the input bitstream to symbols in a way that leads to the symbols appearing according to an arbitrary probability distribution (see [Constellation Shaping](../Knowledge/Constellation%20Shaping.md)).

![image.png](image%20(27).png)

### Week 17

- I read the following in *[Advanced optical modulation formats](https://findit.dtu.dk/en/catalog/543fdacdacc4e2154d81bb02)* by Peter Winzer:

![Image.png](image%20(33).png)

        I might be able to use this in order to introduce chirp with the modulator. I just need to drive the two MZM arms with different voltages rather than in push pull mode. Maybe one FIR filter is needed per MZM driver?

### Wednesday 16.04.2025

- Made an interpolator, which up-samples and lowpass filters a signal in order to change it's sampling rate.
- I want to test the interpoltator in a set up that I know, so I made a copy of the last communication system class I used for ECOC and started to integrate the interpolator. It is not tested nor finished though yet.

### Tuesday 15.04.2025

What I did

- The ECOC submission is not happening. The results we saw initially, where the FIR filters we able to perform much like DBP, were wrong. My guess is that they produced out of band signal components, which "wrapped around" the spectrum and were aliased back into the channel of interest, effectively increasing the signal to noise ratio.
- After we simulated a (much) larger bandwidth with more channels, the improvement due to optimized filters became practically zero.
- Darko said it is important to write all of what I did there down so I could argue that linear filters cannot improve SER in such a nonlinear case.

What should be done (soon)

- To avoid aliasing, it would make sense to implement the ADC (which samples down to 2sps) as a brickwall filter that disregards everything above the new sampling frequency
- Also go ahead and understand upsampling so that I can make cooler (2sps) signal processing in the transmitter
→ This is actually very important for easier comparability

### Wednesday 09.04.2025

- Maybe reset all the filter coefficients to RRC for each power in the sweep range?

### Tuesday 08.04.2025

- Having separate coefficients for the real and imaginary part does not seem to yield any improvement.

### Friday 04.04.2025

- All this time I thought I was optimizing in the 2sps waveform, however what I am actually calculating the loss on, is the downsampled (1sps) samples, so I am calculating the Error Vector Magnitude
- I inspected the optimized models from generating the DBP curve
    - All the scalers are very much around $1$ and vary only slightly, no matter what power was used. (they lie in the range $[1.005, 1.035]$)
    - The weights of the FFE FIR filters are all very very similar, almost the same (see plot below). The all have their peak at index $-1$, which makes me believe there is a small mismatch in the downsampling or the resampling. It would be interesting to see if the location of this peak changes when I use a small offset in the ADC, which resamples the signal from 6 to 2 sps.
To create this figure, I multiplied the weights by the sign of the maximum absolute value. Some of the filters have the same weights but mutliplied by $-1$.

![Image.png](image%20(34).png)

- I should inspect the weights of optimized CDC model filters. My guess is that they do not differ from each other strongly, even if they were initialized and trained for a specific optical power.
If this is the case, then I could save a lot of computations, by initialising a model only once for every averaging run, and then optimizing for a shorter amount of time while sweeping the power.
That would again mean two separate sweeps for fixed-RRC and optimizable FIR filter models.

### Thursday 03.04.2025

- Had my bi-weekly supervisor meeting with Darko. [See notes](Meeting%20Notes.md#03042025-supervisor-meeting).
- I will now make a separate folder into which I will copy all the and only code that is used to simulate the system and to create the figures. I shall only use this for working on the ECOC submission.
- Added some items to Daily Biznez

### Wednesday 02.04.2025

- The results of the last overnight run:
Training of the RX FIR only leads to almost no improvement over 2xRRC CDC. Also there is (almost) no improvement if I make the CDC learnable.
However, the TX-RX-learnable-FIR case is promising, as it reaches the DBP performance in the higher power regime. There, the SER lies around and above $10^{-2}$ though.

![Image.png](image%20(35).png)

- Remember, that the FIR weights were purely real so far.

### Tuesday 01.04.2025

- Inspected the results from my over-night simulation (see below). It is obvious, that for example the RRC FIR CDC curve should be **at least** as good as the RRC RRC CDC.
I guess this is not the case, because there are too many parameters to optimize at once. Also, the shape of the trained FIR filters depends on the phase of the trainable phase shifter etc.

![image.png](image%20(28).png)

- So in order to actually get an improvement beyond what the fixed RRC case can do, I now switched to first training the fixed RRC case and then enabling the RX RRC to be trainable.
This also should save a lot of computation time.
- I will let a simulation run overnight that first trains a system in which the filters are fixed, then the RX filter is made trainable, then also the TX filter and finally the CD compensator coefficients.
- Then I should again run the DBP training so that I can average over multiple runs and get a reliable curve.
- I can either take the average or the minimum of the multiple runs, but I guess the minimum makes more sense.

### Wednesday 26.03.2025

- CrossEntropyLoss internally calculates softmax

### Tuesday 25.03.2025

- I was able to make a meaningful mapping from a received sample to a one-hot encoded vector today. I was then also able to use this for optimization of a linear communication system.
It is extremely important to not confuse the input and target when using `CrossEntropyLoss`, confusing this was making my system not converge for quite a while.
- I cleaned up a lot of my code and removed unused components from `lib/components`
- I then tried again with the constellation shaping, but did not work on it long enough to figure out if I am doing it right and if it is leading to good results. I do see that the constellation points move onto a circle, which I guess is a good sign.

### Monday 24.03.2025

- Worked on one hot encoded optimization for the whole day. The main take away is that the way I map the downsampled signal to one hot encoded vectors is not really smart. In a 4-QAM system, if I receive a sample with the value -1-1j, then this one is in the optimum spot. Calculating the distances to the other constellation points, we get fixed values. If I encode the elements of the one hot vector based on the inverse of the distance, the optimizer will try to make the distance really big, although the optimum distance (in this case) would be $(0, 2, \sqrt 8, 2)^T$. I have to find a fix for that.

### Friday 21.03.2025

- Had an interview with Lars Ulrik and Lars Dittmann, and I think it went well. Actually it was just 45 minutes of small talk.
- Read some *Digital signal processing for fiber nonlinearities*. What I took from it, is that DBP can only improve the SNR by about 1 to 1.5 dB if only one channel is used for BP. Another paper (*On the Limits of Digital Back-Propagation in Fully Loaded WDM Systems*) also had some nice info that I should summarize here on Monday
- I guess this (very very tiny improvement) is more or less what I see from my simulations in the folder *baseline_system*. I will show the results to Darko on Monday and see what he thinks. 
- Learning rate of 0.05 seems to big, loss fluctuates strongly at the end of training.
- I want to make a FIR-filter-bank-NN device that maps directly from the 2sps signal to the symbols (1sps, one hot encoded). I have made two sketches that show ideas on how to do it.
I should read though *Learning time series shapelets* in order to get more ideas.

### Thursday 20.03.2025

- Had my bi-weekly meeting with Darko. See [20/03/2025 Supervisor Meeting](Meeting%20Notes.md#20032025-supervisor-meeting). We agreed on a baseline transmission system (again) and I will make a plot comparing some different baseline systems (CDC, DBP, plus trainable FIRs).
- When I try to show CDC vs DBP, the difference for 10x100 km is very very tiny. I think this is due to the filtering of the neighbouring WDM channels. I found the paper again, that has a figure comparing single to multi channel DBP (*Digital signal processing for fiber nonlinearities*). They plot the optical power **per channel** on the x-axis, and for single channel DBP get around 1.5 dB improvement. I should try to also plot power per channel and see if I see the same improvement.
- I also saw that the phase rotator could be coming to a better result. It is not perfect, at least for a learning rate of 0.1.
- I tried, but was not able to recreate the dispersion anomaly.

### Wednesday 19.03.2025

- Continued to work on the ideas from Jan Larsen's thesis. I started to make a communication system with a `dispersive_awgn_channel`. I think this is a good first test, because the CD introduces some memory to the system. 
- I want to build a time domain waveform classifier in the receiver DSP. It should happen completely in 2sps.
    - The first stage is a bank of 1D convolutions (using `torch.nn.Conv1d`). This part has $C_{out}$ output channels, so the output signal has shape $[N_B, C_{out}, L_{sig}]$. This is a constraint from the Conv1d block, so I will have to separate the two polarizations (for now I will stick to single pol though). All this can happen on the entire sequence at once.
    - Next step is a neural network. This part can also work on the entire sequence at once. I guess for now I will use two linear layers and a `ReLU` or some other activation in between.
    - **Shapes**: the input to the DSP is of shape $[N_B, N_{pol}, L_{sig}]$. I have to drop the polarization dimension for the Conv1d block. The shape after Conv1d is $[N_B, C_{out}, L_{sig}]$. Before the NN, this has to be permuted to $[N_B, L_{sig}, C_{out}]$. The NN has to map this to $[N_B, L_{sig}, 1]$. Then I can unsqueeze in order to have the polarization dimension again.
    - I'm not expecting any big results from this, since I map from one 2sps waveform to another 2sps waveform.
I think it would make more sense to map directly from the 2sps ADC output onto symbols via one hot encoding. This could be done separately for the in-phase and quadrature component or a jointly to map onto symbols.
- Read some stuff in my *Methoden der Signalverarbeitung* notes

### Tuesday 18.03.2025

- I am reading some interesting stuff in the PhD thesis from Jan Larsen on Neural Network Filters.
He describes the generical neural network architecture that is used in the thesis using something he calls the "canonical filter representation" (eq 3.1.2.1). A graphical representation can be seen in the schematic below.

![image.png](image%20(29).png)

    - He uses pre-processing in order to *extract the essential information* contained in the raw input $x(k)$. Ideally, the vector $z(k)$ has fewer dimensions $p$ than $x(k)$ so that the dimensionality of the rest of the filter is reduced.
    - It is stated, that PCA is particularly useful for time-series prediction.
    - **Derivative pre-processor**
This means taking numerical derivates from the input signal. This makes sense, because many physical systems are described by differential equations. The pre-processed signal is generally written as $z(k) = [x(k), D\{x(k)\}, D^2 \{x(k)\}, …, D^{p-1}\{x(k)\} ]$, where $D^i\{\cdot\}$ is a discrete i'th order derivative operator.
- I made a time domain waveform classifier using the architecture from above. I create four different waveforms (sine, cosine, rising and falling line), make a signal that is just a concatenation of a random choice of them and then train a network to classify them.
- The model first splits the signal into blocks that have the length of the signals (`torch.unfold`) and passes these blocks through a 1D-convolution (`torch.nn.Conv1d`). This is followed by a very very small feed forward neural network with ReLU and a softmax layer at the end. Both the symbol generator and the classifiers return the result directly as well as one-hot encoded. Then I calculate loss on the OH vectors using `torch.nn.CrossEntropyLoss`.

### Monday 17.03.2025

- I was able to get the transmitter optimization going. All that was going wrong before could be fixed by using `torch.no_grad()` when creating the TX laser beam.
What exactly `torch.no_grad()` does still remains unknown and probably should be studied at one point.
- I was able to show that using a polynomial fit does work when trying to compensate the modulator cosine. However, the optimizer has trouble finding a good solution when the coefficients are initialized randomly. That is why I chose to initialize them with a solution that the optimizer had found before. We cannot see a dependency of SER on the DAC output voltage anymore, which is good.

![image.png](image%20(30).png)

### Thursday 13.03.2025

- Talked to Darko about my concern concerning the weird effect that can be seen in the entry from Tuesday. He had some explanation for this and said it was normal.
I think what he said was somethin like "When you don't have dispersion, the nonlinear phase rotation broadens the spectrum and you cut off this part with the channel select filter."
- Tried to put in the IQ-modulator compensation device into the TX-DSP, but stuff will not optimize. It is not the fault of `cool_device` though, because I was not able to backpropagate through an optimizable CD compensator either.
This is a cool task for Monday, to see why I cannot backpropagate.

### Wednesday 12.03.2025

- Made a notebook in which I simulate only the transmitter part of the communication system, up to (and including) the IQ modulator. The goal was to see how I can compensate the non linear behaviour of the MZMs. I made a device called `cool_device`, which calculates$c_0 + c_1x+c_2x^2+c_3x^3 ...$, where $x$ is the signal and $c_i$ are the optimizable parameters. It does work nicely if we at least go to third order. Below, performance does not really improve.
- A FIR filter fails at the same task.

### Tuesday 11.03.2025

- Tried to figure out the chromatic dispersion anomaly in my simulation. When using a nonlinear fiber channel with $\gamma \ne 0$, the SER becomes a function of $D$, and for $D=0$ the SER becomes very bad. The figure below shows SER on the y-axis vs $D$ on the x-axis.

![Image.png](image%20(36).png)

    This behaviour makes no sense at all to me. My thought is that at very small values of $D$, the coefficient $\beta_2$ becomes so small that the simulation runs into numerical problems. However claude.ai says that the numerical precision of python floats is still very accurate at values in the range of $10^{-27}$.
Using the `dispersive_awgn_channel`, I cannot see any dependence of SER on $D$. The same holds for when I turn off the nonlinearity in the `NL_fiber_channel`.

### Monday 10.03.2025

- # Reading

### Farshid Ashtiani - Programmable photonic latch memory

> Farshid Ashtiani works at Nokia Bell Labs, New Jersey, and has published multiple papers on optical computing.

![Image.png](image%20(37).png)

> The **photonic latch memory** optical memory unit cell based on universal optical logic gates (NOR and NAND). These logic gates can be used to construct larger logical circuits. The proposed latch memory cell can store one bit. It has been experimentally demonstrated using the iPronics smart light box.
>
> The architecture of the logic gates is based on microring modulators and includes splitting of small fractions of optical power onto photodiodes which electrically control the MRRs.



### Inverse-designed multi-dimensional silicon photonic transmitters

> This paper (with authors from numerous US universities) introduces a system for inter and intra chip communication. The idea is to use both WDM and mode division multiplexing (MDM). They use four spatial modes in a multimode fiber, where each mode makes use of the whole WDM spectrum. They use an "inverse designed" mode (de-)multiplexer and even a microcomb as the source!
>
> It is not explicitly explained how the "inverse design" was done. Maybe there is more information in the supplementary materials. I guess they had to do some full field simulation though.



### Søren Nielsen - Blind Equalization using a Variational Autoencoder with Second Order Volterra Channel Model

> Did not really understand a lot, he uses many formulas from probability theory. I'm not even sure whether he implemented anything (like an equalizer) or if all of it is pure theory.

## Jorge Parra - Sub-milliwatt threshold power and tunable-bias all-optical nonlinear activation function using vanadium dioxide for wavelength-division multiplexing photonic neural networks

> I didn't really try to understand the physics in this paper. I do also not think that this work is really relevant for me.
- Today, I investigated why the settings for chromatic dispersion have such a strong (and unexpected) influence on the SER performance. I noticed that without Kerr nonlinearity, the SER is higher (between 50 and 100%) when there is chromatic dipersion versus when there is none. This is unexpected, because I thought the compensator could cancel the effect **exactly**. However, I guess this could be explained with the resampling to 2 sps. I did not notice a performance degradation when I skipped the resampling.
- I made a component that acts as a CD compensastor but which has an optimizable frequency response, that is initialized as the one from the normal CD compensator. Still the performance is worse than I would expect.
- I did not make any progress towards finding the reason for the weird behaviour seen in the picture below (from friday).

### Friday 07.03.2025

- Why is my system so much better if I set the dispersion to 17 instead of zero? This plot was made with the CDC system.

![image.png](image%20(31).png)

### Thursday 06.03.2025

- Paper recommendations from Darko:
    - Volterra equalization to compensate for transceiver nonlinearity: Performance and pitfalls
    - [Supply-Power-Constrained Cable Capacity Maximization Using Multi-Layer Neural Networks](https://opg.optica.org/jlt/abstract.cfm?uri=jlt-38-14-3652)
- It would make sense to add some noise in the transmitter, more specifically at the output of the modulator. This for one makes sense physically, and also would incentivize using a maximally large modulation range, as this increases power and therefore SNR at the modulators output. 

### Wednesday 05.03.2025

- In the case of f_sym = 32 GBd, the channel selector (AWG) should have 48 GHz bandwidth. The optimum bandwidth of the photodiodes' Bessel filters is around 21 GHz, or around 66% (2/3) of the baudrate, as opposed to the 75 % that Darko proposed. Maybe the order of the filter plays a role in that, but I don't know.
- Decision: I will use $BW_\text{AWG} = 3/2 \cdot f_\text{symbol}$ and $BW_\text{RX photodiode} = 2/3 \cdot f_\text{Symbol}$

### Tuesday 04.03.2025

- Started using a Bessel lowpass filter for the photodiodes. I think it is not very steep. I am using a 4th order Bessel polynomial and do the filtering in the frequency domain. I guess to model physical/analog components, taking the FFT of the entire sequence makes a lot of sense.
- I went through the entire forward function again to list the stuff that is currently not being operated as intended:
  - [ ] The **DAC scaling factor** is set to 0.3, that leads to ~13dB of optical power being wasted.
In the future, my pulse shaping should be optimized so that I can use the whole cosine.
Make a plot that shows SER vs. scaling factor.
  - [ ] The **bandwidth of the photodiodes in the coherent receiver** is set to ~10xf_symbol. Lowering this bandwidth decreases the system performance. Also make a plot on that. I am not convinced by the Bessel filters.

        Solved: the bandwidth of the PD-Bessel filter will be set to 2/3 * f_symbol

  - [ ] The **photodiodes don't produce any noise** so far. I do not think it makes sense to include this noise, since it also is AWGN. The only effect would be to make the noise power calculations more annoying.
- No matter what I do, I always get at least 2% higher SER than the theory suggests. Well now that I am typing it out, it sound stupid to invest a lot of time to get rid of these two percent.
(These 2% were achieved using a do_nothing receiver, ideal modulation and sweeping the AWG bandwidth.)
- As soon as I introduce the receiver, stuff goes wrong and we are at +30%.

### Monday 03.03.2025

- Started to fix the system with the goal of getting the SER to match theory. I disabled the coherent receiver first and saw that the IQ-modulator was not really the problem as long as I still use a small range around the cosine's zero crossing.
Then, I disabled the IQ modulator and looked at the receiver, first disabling the lowpass behaviour of the photodiodes. This did not fix the problem. I then noticed that the power of the receiver LO was set to 125 dBm, so I lowered it. The power of the RX-LO should not play a role at all, since the photodiodes do not add any noise yet. So I lowered it to 5 dBm and now we match the expected SER. So I guess there was a numerical error due to the large laser power.
- Now I have to put everything back together, change the photodiodes lowpass shape, add thermal and shot noise, and then I think I integrated all the changes Darko and me discussed.
Once I have got to that point, I want to plot SER vs. DAC output voltage fraction and the start to add chromatic dispersion again.

### Friday 28.02.2025

- Realized the FFE that operates on the 1sps signal as a scaler, a phase shifter and a complex FIR that operate on the signal sequentially. I know that in theory, the FIR should be able to do all three operations by itself, but doing it this way makes the convergence much fast and more reliable. Also, it would be possible to first find the optimum parameters for all three devices and then integrate scaling and phase shift into the FIR coefficients in hindsight.
Comparison of training losses for scaler+PS+FIR (top) vs FIR only (bottom)

![image.png](image%20(32).png)

![image.png](image%20(33).png)

- I tried to look into why the simulated SER curve deviates from the AWGN theory. One contribution to the degradation originates from the range I drive the modulator at. When I only use a very small area around the zero-crossing of the cosine, the SER is closer to the AWGN theory. The larger I make it, the further I get away from AWGN theory. I will now make a figure highlighting this behaviour.

![image.png](image%20(34).png)

![image.png](image%20(35).png)

        

    So I guess what this shows is that there is also a problem somewhere else.

- I did not register my 2 sick days of this week, because fusion was giving me some error which I could not fix in time.
- On Monday, I think it would make sense to replace the modulator and the coherent receiver with do-nothing blocks to get the SER to match the AWGN again (and also the other new components that I recently introduced). Then, include the new components one by one and see where the deviation comes from.

### Tuesday 25.02.2025

- Met with Darko to agree on the simulation set up for the next months:
    - Super-Gaussian channel select filter is fine
    - Photodiodes: start modelling thermal and shot noise, implement lowpass behaviour as a Bessel filter with bandwidth = 75% of the symbol rate
    - Use of an FFE filter at 1sps: when the RRCs are fixed in TX and RX, this FFE (which is optimized using LMS) can compensate for small deviations.
In my system, make a complex valued FIR that is optimizable, can replace the phase rotator and the scaler.
    - Down/Resampling is a bit more complicated than I thought. Both Edson and Søren have methods that I should look at. Darko mentioned something about looking for the index of the sample with the maximum squared amplitude in the set of 8 samples, which maximises the SNR.
    - Thesis from Mikael Mazur on *High Spectral Efficiency Transmission using Optical Frequency Combs* has details on how MZMs etc. are implemented.

### Monday 24.02.2025

- Implemented a (very very simple) laser source. It can become more detailed later on.
- Started implementing a Mach-Zehnder modulator model. Parameters are $V_\pi$ and $V_\text{bias}$. I will have to take care, so that the electrical signal does not overdrive the modulator.
I am also a bit worried about running into problems during optimization because of the periodicity of the cosine function.
- When I feed the Mach-Zehnder modulator with a CW laser beam with power $P_{LO}$, then the output of this modulator will be different (smaller) than $P_{LO}$. I am not sure how to adapt my simulation to this fact, as the launched optical power is one of the most important quantities.
I could for example measure the optical power after the modulator.
I could also try and calculate the required LO power for a given average launch power.
- I remember that I was not content with using a Gaussian channel select filter, as it was not very steep. I did use super-gaussians, but does that really make sense, since it does not model an actual AWG? I should discuss with Darko
- I am not sure how to model the frequency response of a photodiode. Edson uses a Gaussian lowpass. Søren copied his implementation from Edson. I could not find a source explaining how to model it. I found this in *L Chrostowski - Silicon Photonics Design:*

![image.png](image%20(36).png)

    For now, I will also use a Gaussian response.

- A lot of stuff has been done today. What is missing still is the modulator, which right now is implemented only as a MZM, but what I really need is an IQ-modulator made up out of two MZMs.
- I think I can start optimizing the system tomorrow morning and try to recreate the AWGN curves for the no CD case, and then with CD enabled. I am still worried about oversteering the MZM since I have no clue at all about the magnitude of the electrical driving signal.
- Also, the optical launch power will have to be measured, I saw that Søren does the same thing.

### Friday 21.02.2025

- Did some researching of coherent receivers and put everything I learned into Coherent Detection.
- I started to actually fill `simulation.pptx` with a plan on how to implement the components (coherent detector, photodiode, MZM)
→ this is the instruction for what to do on Monday
- I will make a new block that represents a laser source, that will be used by the MZM as well as the receiver. I think this is pretty cool, because at a later stage this gives me the opportunity to include frequency offsets or phase noise.
For now though, the laser will just be putting out a constant, as we are in the baseband and have no phase noise or freq. offset yet.
- Yuhang was completely unprepared today. I wonder what he thinks we expect from him in these meetings. He did not even have a laptop, only his phone.
- At the end of the day I implemented one hot encoding so I could optimize constellations. I saw it works for M = 4 and if the SNR is high enough, but I don't think it works for higher modulation orders. Would be interesting to see on Monday.

### Thursday 20.02.2025

- Had my supervisor meeting today, see [20/02/2025 Supervisor Meeting](Meeting%20Notes.md#20022025-supervisor-meeting)
- Main take aways are that we will ditch the block processing and that the top two things to do now are implementing a coherent receiver and a realistic Mach-Zehnder modulator.
Then I will look into nonlinear pulse shapers that work **exclusively in the time domain** so that I don't have to take FFTs which would mean I have to set a block length.
- I threw away a lot of old notebooks that I was not using anymore (or rather moving them to the folders *archive* and *trash*). Made a new folder */optimization/2025-02 NL filter optimization*. I want to work in there for now.
- Since the `new_link_system_prototype_optimize` notebook is the one that is the cleanest and coolest right now, I made a copy and replaced `WDM_fiber_link_optimize` with it. Also replaced `WDM_fiber_link_systems` with the prototype systems notebook, so I still have to remove the slicing etc. from there.
- I don't think I will be using the current database anymore.

### Wednesday 19.02.2025

- I noticed today that with small block sizes, the system plateaus at a certain SER when we consider a fiber with attenuation and dispersion but no nonlinearity. My intuitive explanation for this is, that the amount of inter symbol interference scales with the accumulated dispersion which in turn scales with the length of the fiber.
This means, that a longer fiber leads to wider pulse spreading leads to longer required block lengths in order to mitigate the effect.

    → Make a plot that shows SER vs block length for a fixed power and distance whit CD enabled. Compare 2 or 3 different fiber lengths in separate plots

- I could calculate the amount of pulse spreading as a function of fiber length and investigate whether this duration in time matches with the minimum block length that I require to reach the AWGN limit.
- What this also tells me, is that for veeeeery long link lengths, we can probably not find a suitable block length that is anywhere near realistic for a real world system. 
- Discussed with Darko about the topic. I took away that there are to opposing approaches to such a topic. The 1st one is (like when studying DBP) to look at the problem from the idealized/academic side, where we try to find the limits of what is possible without focusing on actual implementation details. The 2nd one is to try and stay in the limits of what is possible technically and to find good solutions within these limits.
- Darko wants to align on what our goal is and how we want to get there (*"Once you have a goal it is very easy to go there"*). He is very keen on this idea of a nonlinear pulse shape that we find by using end-to-end learning. Also the **inversion of the nonlinear fiber channel** is still a wording that he uses often and is important to him.
If I try to express what my goal is, then I would say I want to improve the transmission through the NL fiber channel. My figure of merit is the SER. So if we push the minimum of the SER vs. PTX curve further to the right and further down, I am happy.
I do know that explainability is crucial and that I cannot just put my results out there without any background on why the approach should work.
However, for me it does not play a central role to be able to call it *"the inversion of the NL fiber channel"*. Actually, I would even question every part of the transmission chain that we can change and see if we can get any performance gain out of making it optimizable (e.g. constellation).

    Discuss tomorrow how we can align these ideas.
Discuss tomorrow what we want to achieve for the ECOC submission.

- When I saw that the frequency domain CD compensator was struggling with very short block lengths (~100), I replaced it with a frequency domain neural network with a single linear layer, with bias and no activation function. When fine-tuning the learning (200 steps with lr=1e-2, another 100 with 1e-3), the network reaches AWGN even with the short block length. The weight-heatmap looks fun.
And this is actually quite astonishing! At first I thought I am saving a lot of computations because the block length can be shortened when using a short NN instead of a long CDC. But a linear layer of input length $L$ performs $L^2$ complex multiplications. Still, this finding is cool and could reduce latency because we don't need such a large overlap and save length.
- If I want to do some cool learnable signal processing in the transmitter, I should also be at 2sps and slice the signal into blocks.

**Where am I at right now?**

- I would like to go on with the overlap and save method/approach, because:
    1. I think it poses a more fair comparison when evaluating systems against each other
    2. If I use neural networks, I cannot scale them arbitrarily
    3. What is the point of finding a nice (channel inverting) solution that is not implementable?
- Right now, I have not tried to run the DBP on the sliced signal. Also not the VSE. I haven't even turned on the Kerr nonlinearity.
- My codebase right now is a mess. Also, I have not yet decided which transmission setups are interesting.

### Tuesday 18.02.2025

- Took the time to read up on how the overlap-and-save method actually works. The idea is to have a padding on the left of each block. I implemented this method but the SER would still deviate from the AWGN theory. I then implemented the overlap-and-save with padding on both sides, and now it seems to work well and reach the SER of AWGN.
- Some more testing and making sure it behaves as expected is probably still necessary. Also, I should probably note down how I implemented everything, now that I still remember everything. It should go into the note [Overlap and Save Method](../Knowledge/Overlap%20and%20Save%20Method.md) that I already started.
- I thought it would be a good idea to have a PowerPoint presentation where each component of my simulation is one slide. Also an overview of the system etc. should be in there. This way I could always have an updated version of how I actually model the communication link at the moment.
- What to do tomorrow? Make the new_system work with CD enabled, but before that try out some more configuration to make sure I actually always get to AWGN theory. Today it seemed the lower bound for the block size was ~16 with 1/16 overlap fraction in the slicer.

### Monday 17.02.2025

- Found the problem that was causing the SER to stagnate in the no CD, no Kerr nonlinearity case. It would not go below a certain level $\sim 10^{-4}$ even though it should be on the AWGN theory curve.
I noticed, that the value it was converging to was dependent on the batch size, so I concluded that some windowing/transient effect was causing the problem. So to solve this, I took only the central 90% of the symbols and disregarded the rest in the SER caluclation.
While this does lead to the expected results, I should investigate further and try to avoid this problem by allowing a transient
- The `system_parameter` `DSP_block_size` is not being set correctly, the padding fraction is added on top, so if I set the block size to 128, what I actually get is 160 samples. This needs to be fixed.

### Friday 14.02.2025

- I got the `new_link_system_prototype` link system to work properly. It can now resample after the receiver by using a brick wall filter. Also, the signal is processed in blocks rather than processing the entire sequency at once. The receiver RRC filter needs to be initialized correctly in regard to it's sampled frequency and the resampled sps.
- Looking at the performance of the system when there is no chromatic dispersion and no nonlinearity, the SER saturates at $10^{-3}$ and does not go below, even when I set the intermediate sps to the same as the original one and use a block size equal to the entire signals length. So something is definitely going wrong there, especially since there is not a constant offset between AWGN theory and the simulated SER, but the performance just doesn't increase anymore after a certain power (although $\gamma=0$).

### Thursday 13.02.2025

-  A refernce that explains the Manakov equations can be found in *Information-Theoretic Tools for Optical Communications Engineers*

### Wednesday 12.02.2025

- Started to build the transmission system simulator of my dreams: one that has a brick wall channel selector that also downsamples to 2sps, and all the DSP is carried out block-by-block. I made a new notebook for this, but so far it failed completely. I am looking forward to hunting down the errors, which probably should be done first without dispersion or nonlinearity.

### Tuesday 11.02.2025

- After some feedback from Francesco, I decided to implement the AWG in the frequency domain and without any phase shift. I then went on to actually implementing it and noticed that my function `get_filter_response` was not 100% working as intended.
So the problem was that creating a zero-tensor and putting a one in the middle was not transformed by the FFT as I would have expected (constant amplitude and zero phase rotation over all frequencies). However, setting only the first sample of an impulse to one, the others to zero, gives the expected result. 
- I then tested the resampling functionality, as in resampling the received signal to either four or two samples per symbol. Depending on the resampling factor, the SER vs P_opt curve was off by multiples of 3 dB. My explanation for that is that the noise is aliased into the signal by the resampling, and thus the SNR is halved if I resample by a rate of 1/2.
That was my motivation for implementing a lowpass filter in the receiver, as it would behave like a anti-aliasing filter at the same time.
- Implementing the AWG in the frequency domain was actually kind of easy. The component is called `AWG_selector_no_phase`. Testing the whole system with the filter hinted that the steepness of the filter might not be enough, so I made the order $n$ of the Gaussian filter a parameter (it should be called super-Gaussian for $n>1$).
- Well I am not sure how to use the filter. I noticed, that without chromatic dispersion and nonlinearity, the performance of the system does not match the AWGN theory (no resampling). The only way I found that makes everything work (mostly) as expected is to set the RRC alpha to 0.9, the order of the super Gaussian filter to 6 and the filter's cutoff frequency to 1.8*f_symbol.
- My current analysis/consideration is the following: using this no-phase-AWG is not realistic, also having a 6th order super Gaussian does not resemble a real AWG. However, in a real system, the AWG would be a normal (1st order) Gaussian filter, and we could insert a anti aliasing lowpass digitally. So for now I will leave it like this and talk to Darko about this and the following points in our next meeting.
- I would like to make the following two changes to the overall system:
    1. Downsampling to 2 samples per symbol in the receiver
I think this makes a lot of sense since all the important information lies in the center of the band, which is what I get when I downsample. However, I can already tell that this will fuck up the performance of the benchmarking systems.
I will have to keep at least 6sps in the transmitter and channel to accurately model 3 WDM channels.
    2. Process everything, in every system, block wise

This way, I don't process very long signals all at once, which would not be realistic. Also, if I have downsampled to 2sps, the density of valuable information in a block is very high.
I am not sure what size these blocks should have and how it affects the performance of the benchmark systems.
One downside is that I would have to go through most of the components again (at least the ones between slicer and stitcher) to adapt them to the 4-dimensional signal representation

However, I want to talk to Darko and/or Francesco about those two ideas before I fully implement them.

- What if: implement the AWG as a simple gaussian, but then only take the center part of the signal (centered around the COI)? This "taking the middle part" would correspond to sampling down to 2sps.
Question: does the noise fold into the spectral region of interest when I downsample only because I do it digitally?
I think that before sampling a signal, one should make sure that this signal has no frequency components larger than $1/2 f_\text{sample}$, because otherwise aliasing will occur.

### Monday 10.02.2025

- I started by looking at AWGs as optical channel select filters. I then went on an implemented one with the help of ChatGPT. I noticed, that the phase response is very similar to the one of the lowpass filter I had before, so it drastically changes with frequency.
That means that I still cannot use the DBP or the VSE with this channel select filter.
- I tried to come up with a solution, and I guess the solution is to digitally de-rotate the signal by the phase of the channel select filter without changing the amplitude again.
I asked Francesco if that is a valid approach and am waiting for his answer.
- For the rest of the day, I was trying to answer two questions:
    1. Does it make sense to use the slicer/stitcher in the receiver for all systems?
    2. Does it make sense to downsample the signal after the channel select filter?

My current thoughts on these questions:

    1. I guess from a perspective of actually implementing this, it would make sense to only process so many samples at once, because a real system could never calculate the FFT of a very very long sequence. Also, having a fixed FFT length would also make for a comparison that is more fair, even when the EQ-system's computational complexity does not scale only with the length of the FFT.
    2. All the information that I have access to after the channel select filter is stored in the 2sps signal that I can obtain through downsampling. So yes, it does make sense to do so.
However, I was not able to make the system work yet with resampling after the channel. I saw that I only get the performance I expect (AWGN theory), if `sps == sps_down`. This will have to be fixed tomorrow.

In both regards, before I rely on these changes, I have to make sure I get similar results in terms of SER performance. The first benchmark should be to only consider AWGN and no dispersion or nonlinearity.

### Friday 07.02.2025

- Met with Yuhang and discussed some communication system basics. I told him to start implementing some of the blocks in python/pytorch.
- Implemented the slicer and stitcher components so that I can take small sections of the time domain signal and process them individually. I guess this is much more realistic than always taking the FFT of the full signal.
I also made the blocks overlap because I think that gets rid of some artefacts that could otherwise arise.
- I then started to look at how to implement an AWG bandpass filter but it all just confused me and then I had to go.

### Thursday 06.02.2025

- I am wondering whether the accuracy of the SSFM is lower when I use shorter signals/lower batch size. I am using smaller batch sizes, because my FFT-NN scales with the signal length and I don't want it to be too big.
To avoid having very large linear layers, I could send a longer signal over the channel, chop it up into smaller sections and the feed it into the equalizer
- When I use a FFT-NN in the transmitter and have no RRC, I have to limit the spectral width somehow. Maybe including a model of a modulator in the transmitter is a good idea. Or again always going for three channels.
- There is an inconsistency about the channel select filter. The VSE for example performs way worse if the filter is activated. The filter should become standard in my simulations and be an AWG.
- Had my supervisor meeting with Darko. We discussed whether there was either any intuition or a logical explanation as to why a frequency domain neural network should work well for NL compensation.
This evolved into a discussion about the approach and the goal that we follow in my PhD, I would say. From what I understand, Darko's thoughts come from taking DBP as a starting point for how the channel can be inverted. So what he aims for is a way to transmit data through the NL-fiber-link and inverting the channel transfer function. He is very keen on finding a solution to this 'channel inversion' problem. He also suggests finding 'nonlinear pulse shapes', with the same goal in mind. I guess you could translate this into 'creating a nonlinear mapping between symbols and time domain signal' that is robust to the NL fiber-channel.
I would say that the difference to my perspective is that I kind of challenge everything about the transmission system. If we find a way to transmit data with low BER and long reach, I am happy, no matter what the explanation behind this is. That does not mean that I won't try to find an explanation or even use the knowledge about the problem to deduct a sensible approach. But do not want to limit myself to inverting the channel and then use all of the standard signal processing we use for linear channels, I am more than happy to skip every part that can be integrated into, say, a neural network.

### Wednesday 05.02.2025

- Talk by Prof. Adonis Bogris from the University of West Attica:
    - Mesaritkais, Chairs " Spatial Photonic RC based on Nonlinear Phase to Amplitude Conversion in MRRs, OFF 2021
    - ROSS optical preprocessing paper
- Does using a ReLu actually make sense when having only positive values??? I don't think so
- I think the next important step is to bring some more order into the database. Take the time to figure out a handful of parameters sets, collect data for all the equalizers that I currently have and from then on only work on those few sets.

### Tuesday 04.02.2025

- Trying out different nonlinear activations in the FFT neural network. I made one that employs a sigmoid function on the complex number's amplitude and leaves the phase unchanged. I made one with the same principle but with tanh instead of sigmoid. Between these two, I think only sigmoid makes sense since it outputs only positive numbers. Negative numbers can be the output of tanh, but they can also just be represented using a different phase.
However, at 4dBm they work the same and above five, sigmoid does not seem to work anymore.
- I found out why the activations perform so differently. So by working on the magnitude, the input to the actual activation function is always larger than 0. As can be seen in the picture below, a unmodified sigmoid function puts out 0.5 for an input of zero. So, while in our case the tanh function is also not really made use of, it at least does not lead to this jump of 0 to 1/2.
Trying out the ReLu activation function, I get very good performance from the two layer FFT-NN

![image.png](image%20(37).png)

- Went to Yevhenii's defense today. Some ideas and thoughts I gathered during the presentation and questioning:

        

        

    - I should try to directly classify the symbols, rather than equalizing the signal.
    - In Berlin, I should read the work from people that were with the group before, like Oignen and Methodi
    - (Indirect) quote from Dr. Xi Chen from Nokia Bell Labs in NJ: "When you see a pattern emerging in your trained weights again and again, then this information in the weights is very valuable for training in the future." She also was very interested in what knowledge we can extract from learned weights.
    - A Nonlinear vector auto-regressor is apparently something very similar to a Volterra Series EQ?
- I inserted a new component, called "power normalizer" in front of the RX-DSP in the parent WDM-system class. The point was to normalize the inputs to the FFT-NN, but I am not sure if this is necessary anymore, since I am using the ReLu activation now.
If it is not necessary there, it should be removed.

### Monday 03.02.2025

- I took another look at the actual maximum phase rotation in the channel forward pass. My conclusion is, that while the actual maximum nonlinear phase shift is sometimes larger than the desired 0,01 radians, it is much smaller on average. So I will keep the current approach.
- In the last days, I changed quite a bit about my simulations. Firstly, I changed how I determine the step size in the SSFM forward pass. Also, I changed how the step size is determined in the digital backpropagation (now a number of steps per span is defined instead of a step size in km). Additionally, I now started to use multiple WDM channels together with the channel select filter.
- This means that my collected simulation results are not necessarily comparable anymore, especially the ones including digital backpropagation.
I think I should take some time in the future, to identify interesting scenarios. I will make a table in the note [Simulation](Simulation.md). I should then re-run the simulations and focus on those few cases in the future.
Before saving all these results, I should revisit the database and again look at what data I want to save. For example, the steps per span in the DBP and whether or not a channel select filter was used is important. Maybe also be more clear about f_Symbol, whether it refers to f per polarization or the total rate.
- In the case 'Single span 160 km', DBP only seems to work with the channel select filter turned off.

### Friday 31.01.2025

- I ran some tests to determine the maximum instantaneous power of the optical signals I generate (see `tmp.ipynb`). I tried multiple optical powers, number of constellation points, baud rates, etc.
From my tests, it seems to me that the max. instantaneous power of the optical signal is around 6dB higher than the average optical power that is set by the modulator.
For the step size selection, which is limited by the maximum nonlinear phase rotation, I will therefore assume 4*P_opt as the relevant power.
When implementing this stuff, I decided to take 5 as a multiplicative factor for a larger margin.
- I implemented this in a way that calculates the step sizes once the signal is forwarded, but I think for faster simulation it should be done when the model is initialized. The tradeoff is, that I cannot/should not use the same model for a different optical power.
Or I could call the function for calculating the step size externally with an optical power. If the function is not called, the default step size could be 1km uniform.
- I then moved the calculation of the step size outside of the forward function for it to be called externally. That meant, that I have to specify the power that I expect at initialization.
I tried to validate the correct working afterwards. In the `4x100km @ 32 GBd` case, the performance of DBP is the same as before while CDC and VSE work better. In the case of `4x100km @ 150 GBd`, the DBP does not really converge to the expected performance.
- Also, sometimes the NLPR stays well below 0,01 and sometimes goes above. I do not know why but I kept the printing out of the NLPR so I can investigate on Monday.

### Thursday 30.01.2025

- Watched a [video](https://www.youtube.com/watch?v=9zKuYvjFFS8) on (variational) autoencoders. *Disentanglement* is an important key word. I think I could use a VAE for my problem.
- While looking at how I can implement the Manakov equations to better model dual polarization transmission, I noticed that in the linear operator in my SSFM, the alpha and the beta2 term have opposite signs. I am 75% sure that this is wrong, and have thus changed it to both terms having negative sign.
This could also explain why the sign of the linear compensator in the Ling Liu VSE was off.

### Wednesday 29.01.2025

- Reading

    # Interview with Francesco

- He says that optical on chip interconnects can help alleviate the von Neumann bottleneck
- Signals that are already in the optical domain are the perfect candidates to be handled by optical signal processing
This way we could save operations like A/D conversions 

    # Ling Liu - Intrachannel Nonlinearity Compensation by Inverse Volterra Series Transfer Function

- Just before part III, there is again a written explanation of how to implement their system for dual polarization.
- They also optimize the c-operator
- Found some formular to convert from counted BER to Q-factor
- Third order Volterra approximation is apparently only valid for small powers

    #### Leif optical freq. comb for communications perspectives paper

    [He, Xingchen - Low-Complexity Fiber Nonlinearity Compensation Based on Operator Learning Over 12 075 km Single Model Fiber](Papers.md#he-xingchen--lowcomplexity-fiber-nonlinearity-compensation-based-on-operator-learning-over-12-075-km-single-model-fiber)

- I think, that I should increase the step size in the DBP simulations, as 1km is anything but fair when comparing this scheme to other NL compensators.
- Where is the information?? How can I extract the relevant information from the distorted signal that allows me to again construct the pure signal?
    - The Volterra Series is one way to represent what is going on in the transmission
    - Nonlinear Fourier transform??
    - The SSFM states that the linear and nonlinear phase shifts describe what is going on in the fiber

### Tuesday 28.01.2025

- After the VSE worked on Friday, I broke it yesterday while trying to make it work for dual polarization transmission. Today I had to rewrite it so that it at least can handle signle polarization. It does now work in that case, but I spent a lot of time on making it work for DP, which I did not succeed in.
For now, I want to leave it like this, at a later point I can revisit it and see what is going wrong.
- In the VSE, I could see that there was a performance improvement when multiplying e.g. the c-operator with another, learnable parameter. I guess that the system can profit from slightly adapting the multiplications with learnable parameters, even completely replacing them with something learnable might work.
- At one point, I tried to place the argument $jc|\cdot|^2(\cdot)$ into an exponential function, which worked in the single span, single pol case but not in the others → redo to make sure

### Friday 24.01.2025

- The Volterra series equalizer finally works! I implemented it like in *Ling Liu 2012* and it shows some improvement over the CDC case. I think, since it does not use a lot of memory, I can improve convergence on Monday by using way larger batches for example.
One problem that I fixed was, that the lengths needed to be meters but were actually given in kilometers 🙂🔫

### Thursday 23.01.2025

- I tried to reduce the number of FFT executions in my SSFM by doing a full linear step instead of two half steps, but it turns out that does not safe me any FFTs because I wasn't even doing any FFTs between the half steps.
- Talked to Søren briefly about VSE. He just brute force optimized the parameters. From our discussion, I think it makes more sense to realize the filter in the time domain, as the memory requirements do not scale with the signal length that drastically.
I should take some more inspiration from the code that Søren sent me, I believe it is very efficient.
- Also I found that I have a frequency domain analytic Volterra equalizer (named *optimizable* for some reason) that seems to be working a bit better than just CDC. Could also just be a simulation artefact though, you never know.
- I met with Christian Schou to learn about what he is doing and to see if we could find any synergies as to nonlinearity compensation. He told me about the approach he has been working on, which is based on optical phase conjugation.
So to cancel out the nonlinear phase rotation that the signal accumulates when passing through the transmission fiber (single span system), they feed the optical signal first into a short DCF or highly nonlinear fiber to accumulate the same amount of NL phase rotation. Then, the signal goes through a phase conjugator and finally is sent through the channel.
His work looks at the system architecture, rather than on algorithms or devices. I feel like there is not so much that can be done with my end-to-end optimization approach there.
- I implemented the VSE from the paper of Ling Liu 2012. It seems to work just a tiny bit better than CDC in the single span case, some more investigation is necessary to see if it does well after multiple spans.

### Thursday 16.01.2025

- [Supervisor meeting](Meeting%20Notes.md#16012025-supervisor-meeting) with Darko
- Met with Katya to discuss upgrades for the group meeting

### Tuesday 14.01.2025

- I looked at the Volterra series equalizer again. This indexing really fried my brain, but I think I have found a good solution now. If I deactivate the 3rd order kernel, the optimized system achieves the same SER as the CDC system does.
This was expected.

### Monday 13.01.2025

- I am wondering how the accuracy of the simulation and the performance of post compensation change when I apply a channel select filter. Do they become more consistent because the higher frequency components are not present any more?
- I looked at the code for fiber simulation from Edson again (OptiCommPy). He implements the Manakov equations, which I should do soon as well because it models dual polarization transmission more accurately (which I should read up on).
In this implementation, he has an adaptive step size which limits the nonlinear phase rotation to a pre-set maximum amount of 2e-2.

### Friday 10.01.2025

- I calculated the maximum amount of phase rotation that a signal undergoes in a 1 km step of my 120 GBd, 3 channel WDM system. I used the linear operator $\hat D$ from the SSFM to do so.

        $\frac{1}{2} \beta_2 \omega_\text{max}^2 h = 1.25 \text{ rad}$

    This assumes $\beta_2 = 2.041 \cdot 10^{-26} \text{ and } \omega_\text{max} = 350 \text{ GHz}$. Using only a single channel would yield something like 0.2 rad.

    Reducing the symbol rate to 32 GBd yields around 0.25 rad when having 3 channels.

### Thursday 09.01.2025

- I noticed some important missing piece with the non-uniform step sizes: in the digital backpropagation, the signal power is very low at the beginning of the span and then increases towards the end, which means we have to be more precise at the end rather than at the beginning!!!
- In practice, that just means we have to flip the step size tensor in the backpropagation. And it seems to work well! In the 10x100km 150GBd single channel system, 20 steps per span with quadratically increasing step size is enough to get solid results. Let's see what happens at 3 channels.

### Wednesday 08.01.2025

- Today I spent a lot of time trying to get consistent results from my simulations. To no avail. The most consistent approach seems to be the uniform 1 km step size.
- I think the accuracy and especially not being able to assert accuracy is becoming a problem. I cannot trust my simulation results at the current status. 
- Some factors that play a role in accuracy are:
    - Batch size, because it directly relates to frequency resolution. (however, I believe that the number of samples per symbol does not change the frequency resolution in the spectral area of interest, I should think about this)
    - Number of steps in the SSFM / individual step size
- I also implemented a few more step size generators.
- At the end of the day, I decided that it is important to control the simulation accuracy. I shall therefore implement an adaptive step size in the SSFM. The paper *Optimization of the split-step Fourier method in modeling optical-fiber communications systems* from O.V. Sinkin is a very good resource for that because it compares different approaches and states which one is best for different use cases.

### Tuesday 07.01.2025

- So it seems the step size of the SSFM was the problem that made the DBP perform so badly. I changed it from 4 km to 1 km in both the channel and the DBP.
- I guess what I should take away from this is that some more considerations is necessary as to how I should determine the step size. I will now quickly draft some step size calculation that is small at the beginning of the span and increases exponentially.
- I was able to implement a function that generates exponentially growing step sizes. It was not done very quickly though hehe. Also there were some very annoying problems due to accuracy of `torch.sum `and `torch.cumsum()`. For whatever reason, those two functions return different results for the sum of a tensor.
- I am not yet sure as to whether this exponential step size is working as intended. I was able to recreate the results of stochastic DBP using N_ch=10 and N_DBP=8.
- When trying with the parameter set that I currently call 'asdf' (6x80km of 64QAM at 120GBd) which has 3 WDM channels, I get very different results compared to using a uniform step size of 1km.
Different, in this case, meaning way worse. I do trust more in the uniform data, since it matches my expectations as to how well DBP should perform.

### Monday 06.01.2025

- Worked on fixing the digital backpropagation for multiple WDM channel scenarios. I started by trying to invert the phase response of the channel select filter. This did not really work with my first approach which was
    - de-rotating the entire spectrum by the amount that the LP filter rotates it.

    I then tried my second approach which was

    - taking only the middle part of the signals spectrum, which does not alter the phase or the magnitude, but cuts off high frequency components.

    This approach also did not work.

- Currently, I think that the problem is not really the channel select filter, but rather that the DPB algorithm does not really handle multiple channels correctly.
However, if I use a channel select filter with only one channel, the SER gets worse, which means that the channel select **does** make the result of the DBP worse.
- I have no idea why DBP should not work for multiple WDM channels. And also it is strange that the results I get are pretty much equal to the CDC case, as if the algorithm was only inverting the chromatic dispersion but not the nonlinearity of the fiber. Very strange. For single channel operation, the DBP works perfectly fine.

### Thursday 02.01.2025

- Darko says that you can only use one channel for DBP, so for my NL filters I should also only use the information from one of the WDM channels. I believe that the information from other channels is important for good recovery, and that other publications also use more than one channel. I should collect some sources that use multiple channels in mitigation, to see if it is a realistic approach. I should not limit myself in that regard if others don't.

### Thursday 19.12.2024

- In inserted a field in params that controls whether or not a channel select filter is used. It is called `use_channel_select`. When selecting only the central channel, the DBP performs even worse than the CDC case. Is there maybe one more parameters that has to be tuned when DBP does not have access to the full field? I should find and write down the paper that compares using one to multiple channels for DBP.

    Digital signal processing for fiber nonlinearities, Figure 3

- Does the channel select filter maybe add like a phase rotation or something? Even if I increase the filters bandwidth to 100% of the spectrum, the DBP still performs very poorly. I'm starting to think the filter introduces some kind of distortion the DBP cannot handle.
- I need to transfer the `use_channel_select` field from the Volterra notebook to the top-optimize notebook

### Wednesday 18.12.2024

- I think I should read chapter 10 of Fiber-Optic Communication Systems by Agrawal, especially 10.5 ("Management of Nonlinear Effects")
- Today I studied the topic of Performance Characterization of optical communications systems. From what I understand, the most common metrics are: **BER/SER, Q-factor, NL-SNR, spectral efficiency and error vector magnitude (EVM)**. There are two papers that seem, to me, to be fundamental for this topic, they are listed in [Performance Evaluation / Quality Metrics](../Knowledge/Performance%20Evaluation%20_%20Quality%20Metrics.md).
- I do not yet have a clear picture of these metrics in my head. The derivation of Q-factor from W. Freude is only valid for binary modulation formats. He does however provide a way to estimate BER from EVM for arbitrary QAM modulations.
- The authors of *Performance limits in optical communications due to fiber nonlinearity* state, that: "Q-factors are often reported by converting the BER to signal-to-noise ratio assuming QPSK modulation, irrespective of the actual modulation format used". That refers to the formula
$\text{BER} = \frac{1}{2} \text{erfc} \bigl( \frac{Q}{\sqrt{2}} \bigr)$
- I would like to implement Q factor as a performance metric in my simulations. I also very much like the EVM since it does not require error counting to calculate BER. A way to get Q would be to measure EVM, calculate BER from that and then calculating Q.
- The problem that I have with all this, is that I am never sure whether these formulas hold only for binary or nonlinear cases. Some formulas are also only valid in a high SNR regime.
- Chapter 10 of Agrawal has some more info on these metrics. Also chapter 7.2 of Kumar - Fiber Optic Communications

### Tuesday 17.12.2024

- Gave some more thought to the power calculation. A signal has shape $[N_B, N_{pol}, L_{sig}]$. I consider a single signal to be what is going on in the $L_{sig}$ samples. The $N_B$ signals propagate independently. However, the power of a signal that propagates, say, through a fiber, is the sum of the powers of both polarizations.
- The `calc_signal_power` function now reflects that and returns the power as the sum of the powers of all polarizations.
- The `el_optic_modulator` now takes as an argument the desired power per channel (sum of the polarizations). That goes well in hand with the way the `calc_signal_power` function works. The power scaling is as follows: 1st calculate the power of the input signal (sum of both pols) and normalize the signal to power $1$. 2nd multiply power-normalized signal with the square root of the desired total power (both pols).
- The `WDM_benchmark_system` now passes the power per WDM channel, $P_{ch}$, in dBm to the modulator, which is applied to every WDM channel of the signal individually. If we use one polarization, the signal will have all the power $P_{ch}$ in this one polarization. If we use two polarizations, the signal coming from the modulator will have total power $P_{ch}$, where each polarization has power $P_{ch}/2$.

### Monday 16.12.2024

- Gradient norm clipping
What is the input output relationship of the `linear` layer(s)? Does it scale the output to a large value? Does that scale some gradient to a large value?
Should I normalise the gradient and/or the linear weight?
- Use an autoencoder. The codewords can be the real and imaginary parts (16 QAM →  4R+4I=8 codewords ) of entire symbols (4R*4*I=16 codewords). 
[https://en.wikipedia.org/wiki/Autoencoder](https://en.wikipedia.org/wiki/Autoencoder)
- Read about Nonlinear Length or some length that describes the length along z that influences the sample at index t. Is there a length in time or a spectral width that  describes how the sample at some index t in my signal is influenced, as a function of power, frequency, time, delayed time
See for example just before eq. (16) in *Advanced Convolutional Neural Networks for Nonlinearity Mitigation in Long-Haul WDM Transmission Systems*.

### Friday 13.12.2024

- I am trying to make the `NL_fiber_channel` module work. When trying to get the CDC results match the expectation, there is a large offset. I should go through the definition of power from start to finish, and make sure I divide correctly by the number of channels, polarization etc.
I should also find out whether it is important to tile the linear operators, like I just did in `CD_compensator`. Are the following operations equal? If `A.shape` = [5, 2, 1024], `B.shape` = [1024], `C.shape` = [5, 2, 1024], then A*B == A*C?????
- Yes they are, no need to use `torch.tile `for linear operations
- Some more thinking should go into the definition of power and how it is handled by the `benchmark_WDM_link` class. When running the stochastic DBP benchmark, it does not make a difference whether I divide the power by N_WDM or by N_WDM*N_pol. For the other systems, it does make a big difference. I am not sure how to consider the power of multiple polarizations when calculating the AWGN limit. That is some task for Monday. It would be very beneficial to have a CDC benchmark reference from some paper.
- I finally turned the systems into subclasses of `benchmark_WDM_link`(only CDC and DBP so far though). It works like a charm. Once I have made sure the power problem is handled correctly, I can move forward with nonlinear filters again.

### Thursday 12.12.2024

- I now want to start going to multi-batch processing in my simulation. I will change all the components so that they take signals of shape `[N_batches, N_pol, L_signal]`. If I want to simulate a single polarization, ~~I will just set the signal in the second row to zero.~~ the shape will be =1 in the second dimension. The only class that will need the number of polarizations specified then is `symbol_source`. `L_signal` is equal to `batch_size * sps`.
- ~~Actually,~~ ~~`N_pol`~~ ~~plays a more important role than I thought. When using only one polarization and calculating SER, the second row will lead to some errors, because nothing has been sent but something has been detected. This makes things a bit more complicated.~~
~~I could either tell the source to return only one row of symbols when npol=1 and the upsampler makes the signal into a two pol one. Then the symbols-detector could also get the information of how many pols we are using and return only the relevant number of rows. I would have to think about the downsampler then because I need the downsampled signal for optimization.~~ 
*Note from the following day: since I always have three dimensions in my signals, now, a lot of the above considerations do not play a role anymore.*
- I will also make the `WDM_fiber_link_systems` into subclasses of `benchmark_WDM_link`.
- Current status:
The source outputs a tensor of shape `[N_batches, N_pol, batch_size]`. The upsampler turns that into `[N_batches, N_pol, sps*batch_size]` and all other devices forward the signal in that form. I showed that everything works for the AWGN case (compared SER vs. SNR per bit). Next is the dispersive AWGN channel with CD compensation.
Update: Seems to work.
- I finished all the components up until (including) `QAM_detector2`. From the channels, I only adapted the `dispersive_awgn_channel` so far. The `FIRfilter` base class works. In `filters`, only the nonlinear ones have to be adapted.
Tomorrow, I should start with the nonlinear fiber channel, then the DPB and see if I can recreate the stochastic DBP results. Then, work on the WDM benchmark systems and make the subclasses.
It would make sense to declutter a lot more stuff. Like moving components and devices I have not used in a while to the back of the files, removing unnecessary notebooks etc. 

### Wednesday 11.12.2024

- Visited the workshop on Scientific Writing today organized by the Optica Student Chapter. Something I found interesting:
Most people scan your paper for information that is important to them. They might skip a lot and only look at the figures. Therefore, an approach to structuring your paper might be to think about what story you want to tell, by collecting and arranging the figures that are able to tell that story. (also tables)
- Another interesting information was, that the Optica Publishing Group has a document titled something like "Guidelines concerning ethical practices", to which a section on the use of generative AI was added recently.
- I again went to training my FFT-NN for the simplest task. I noticed that it takes **a lot** of iterations to reach a good result. While so far I was training with maybe 300 to 500 iterations, this NN filter might need multiple thousand iterations, and an adaption of the learning rate at a later stage.
- I then removed the CD-compensation and am eager to see if the network learns to compensate for CD by itself. Maybe I can also remove the RRC at the transmitter? I doubt that though.
- I don't understand why the FFT-NN filter system does not reach the SER level of the CDC-system. Something must be hindering the convergence, maybe normalization?
It might be the same reason for which the loss wiggles around so much at the end. Maybe going to multi batch stuff is not such a bad idea after all, since increasing the batch size would increase the filter complexity.

### Tuesday 10.12.2024

- Rearranged the `WDM_fiber_link_systems` notebook. Now you supply the `system.init` with two lists, one containing the TX and one containing the RX DSP devices. This declutters everything a bit.
In the forward function, the DSP in TX and RX is one `torch.nn.Sequential` element each.
- It would probably make sense to make `system_CDC` and `system_DBP` etc. subclasses of `benchmark_WDM_link`. That way, I would not have to forward the functions like `optimize`.
- The Volterra equalizer still is not performing better than the CDC case. Also the FFT-NN equalizer does again not converge. It should at least be able to get to the CDC benchmark but it just stays around 90% SER.

### Monday 09.12.2024

- Worked on the Volterra series equalizer. The complexity is reduced by going to the frequency domain. At the end of the day, I was able to converge the equalizer to be at least as good as the CDC case.

### Thursday 05.12.2024

- Does it make sense to have a one-does-all filter, which combines all my nonlinear filters into one by passing the signal through all of them and adding the outputs? The optimizer could just take whatever helps it the most, I could determine which part that is by looking at the coefficients.
- I am again starting to wonder whether having parameters of completely different ranges is bad for convergence. Maybe I should actually take the time to look into normalization of my models.
- I should think about whether it makes sense to train neural networks on the up-sampled signals. Maybe this makes sense:
    - Incorporate the down-sampling functionality into the delay-line-neural-network filter
    - → feed the up-sampled signal into the delay line but only take one out of every sps datapoints
    - the neural network could then either generate the symbols real and imaginary part separately as two different output nodes or do something like one hot encoding. Or generate the output symbol from one complex output node.

### Wednesday 04.12.2024

- Reading through the thesis *Design of Neural Network Filters* by Jan Larsen.
- Use tanh instead of sigmoid (tanh goes from -1 to 1)
Try also to use x^3 as a nonlinear activation
- What about the guard bands and so on? Should the BW limit filter in TX be smaller than the guard band? It should be as wide as the RRC
- Should finally learn something about complex valued neural networks
- There is something wrong with the `NL_filter_system` class. The current status before leaving work today is:
I tried to make (and thought I had made) the NL filter system be exactly the same as the noComp case. I installed both a learnable phase shifter and scaler. I made sure that the FFT_NN part in the nonlinear filter does not change the signal. I made sure that the RRCs in both systems at TX and RX have exactly the same coefficients (they still do, all four filters). I think the optimization loops are exactly the same. I even turned off the BW limiter in the NL filter system.
I do not know why they behave so differently in terms of SER after optimization. I think this is a problem that should be fixed as soon as possible. 

### Tuesday 03.12.2024

why the neural network fft filter does not converge, if it is followed by an rrc and has no nonlinearity? the weight matrix should just become a diagonal matrix with ones on the main diagonal

### Wednesday 27.11.2024

- Looked more into Volterra series based equalizers. Using only the first (linear) and third term of the Volterra series seems to be accurate for many cases. The second term is zero due to the symmetries in SSMF.
- Found a paper called *A Survey on Fiber Nonlinearity Compensation for 400 Gb/s and Beyond Optical Communication Systems*. It seems like a good overview of current approaches to NL compensation and it explains the NL and linear effects in optical fibers. Also it is recent (2017).
It references papers from two different groups that implement Volterra Series based NL equalizers in the time domain. Both use the same formulas.

### Friday 22.11.2024

- Implemented the FIR-NN nonlinear filter (see [Nonlinear Filters](Nonlinear%20Filters.md))
It seems to be very dependent on the learning rate, if LR is too large the loss plateaus.
- The first version had a Neural Network through which the real and imaginary part are passed separately. This is a weird constraint that very much hinders good convergence. So next I made FIR_NN_filter2 which has one NN for the real and one for the imaginary part. There probably is a prettier/better way to do this.
- Christian: 'can FIR filters introduce chirp?'

### Thursday 21.11.2024

- The main finding from the work of the last few days was, that I do not gain a noticeable amount of performance when using learnable FIR filters in a multi span fiber link. The very good performance that I saw earlier was due to multiple effects that I did not consider in some simulations
    - The noComp case needs a phase de-rotation
    - Any approach has to be limited in bandwidth before it is put onto the optical channel
    - Any approach can only work with the limited bandwidth that comes out of the channel select filter at the receiver
- Today I had my supervisor meeting with Darko. We brainstormed some ideas of what a nonlinear filter could look like. I made a note called [Nonlinear Filters](Nonlinear%20Filters.md) that should show schematics of and describe all NL filters that I try out
- I then implemented Darko's proposed SSFM mimic filter, which did not converge. I have to ask him if he wants two signals to be added together before the last FIR stage or whether the signal coming from the first FIR should be multiplied by $\text{exp}(j\hat{N})$.
- I also went on to implement a FIR+NN approach. It can be found in `tmp.ipynb`. The last thing I did today was to implement the tapped delay line. I am not sure if it is an efficient implementation but it works.

### Monday 18.11.2024

- Prepared to meet with Darko to show him my current results. Therefore I split the old `WDM_fiber_link` notebook into multiple parts, made a `.py` file that contains the benchmark fiber link class as well as the three systems that use it (noComp, DBP, TX/RX_FIR)
I am happy with the way I can now run the different systems at the same time, and with the notebooks being a bit less clustered.
- When talking to Darko, he mentioned my noComp case was worse than it should be. So later I tried to fix it. I guess the common phase rotation of the channel was the problem, which could be seen clearly when the nonlinearity is turned of. In the rx constellation diagram, all received samples are rotated by the same amount. So then I made a learnable phase shifter and now I get better performance from the noComp system.
So good, in fact, that it performs just as well as my learned RX filter. I am eager to see the RX+TX case in comparison.
- I started to save the results from my simulations that run for a longer time. However, it is an unpractical approach. Tomorrow I should make a system that handles my simulation results, like some kind of result-database.
- Things I think should be looked at soon:
    - DBP over multiple WDM channels, find a reference.
    - TX+RX optimization with a LP filter before the modulator (like a bandlimited DAC)
    - Nonlinear digital filters

### Friday 15.11.2024

- Finally was able to recreate the results from *Stochastic Digital Backpropagation*. The problem was the optical channel select filter. It was somehow messing with the digital backpropagation, I guess because it only works if the entire spectrum is available.
- I recreated the results using only one WDM channel. The RX only optimized filter then performs worse. I did not have the time to optimize both TX and RX. I tried quickly, but when going to multiple WDM channels, the power scales accordingly.
I think there is no way of comparing single channel SDB with multi channel optimized FIRs, because the bandwidth limitation is not realistically implementable using only one channel.
Maybe i can cut off every spectral component outside of a certain band? The optimizer will not optimize these parts then since it does not change loss
- The first job on Monday will be to clean up my repository. Especially replacing `lib` with `lib_dualPol`. Also I think it would make sense to move all three different models (noComp, DBP, FIR) into the `comm_links.py` file for cleaner notebooks.
- Maybe I am underestimating DBP. Try to run it on multiple WDM channels. Also look for a reference to verify the results then.

### Thursday 14.11.2024

- So for the last days, I had trouble recreating the results from 'Stochastic Digital Backpropagation'. For good results, the 'epsilon' parameter of the DBP has to be optimized. This optimization did not converge. I then found out that a scaling factor, applied to the downsampled signal, would improve training (see also 12.11.).
- I tried yesterday and today to get the optimization of epsilon to work again. The way I found now to be working well is the following:
    - Calculate the loss on the difference between `symbols_tx `and `signal_down` by taking their **magnitude and phase** instead of real and imaginary part.
    - First, optimize the **scaler only** for a couple of epochs, then optimize **only epsilon**
    - For the case of Lspan=80km, Nspan=90, Npol=2, the following parameters seem to work fine:
lr=0.5, Nepochs_scaler=30, Nepochs_epsilon=60
- There was a problem with the el-optic modulator class. Since it uses the `calc_signal_power` function from `helpers`, and this function was not implemented for dual polarization, the scaling of signal power was very wrong.
Therefore I made sure that `calc_signal_power` works correctly now for dualPol.
It now returns the power as a tensor of shape (2) if a dual pol signal is provided!

### Wednesday 13.11.2024

- Implemented multi-polarization forwarding through the FIR filter base class. It is probably not necessary to pass the number of polarizations to the `init()` call of most components, except for the source.
Instead, `nPol` can be deduced from the input shape. I should adapt the other components to that later on.
- Überprüfen, welche Leistung wirklich in stochastic DBP geplottet wird und welche leistung ich eigentlich benutze, pro polar., pro channel, insgesamt
- mal schauen ob ich nicht einfach epsilon mit einem slider am besten finden kann, und ob werte zwischen 0 und 1 nicht ausreichend sind

### Tuesday 12.11.2024

- I started the day by looking into what complex coefficients mean for FIR filters. My takeaway is, that I did implement them in the right way (treating the signal's real and imaginary part separately).
I should note that passing a complex signal through a complex-coefficient filter requires four convolution operations
- Another takeaway is that complex coefficients allow for non-symmetric frequency responses. And that it is more interesting to look at the freq. domain transfer function than at the time domain.
- I then went back to the FIR optimization, trying to make sure my results are not stemming from some kind of mistake. There I noticed that, when `finding_a_good_epsilon` in the case of DBP, the loss was not at all going down although epsilon was converging to some value. I then added, just as in the case of the FIR filters (see 31.10.), a way for the optimizer to scale `signal_rx_down`. Let's see if the DPB now performs better than my filters.
- I decided to not continue the work on `NL_fiber_link_FIR_filters.ipynb` but from now on focus on the WDM case only.
- Then I checked into my FIR optimization notebook again. Even when employing the scaler in DBP (see above), my optimized FIR filters still seem to outperform DBP. nice.
- To check if my simulation is erroneous , I next want to again recreate the stochastic digital backpropagation results. So I have to again go to double polarization.
- I then spent the rest of the day on making a copy of the `lib` folder called `lib_dualPol`. I added a parameter `nPol=1` to many of the components and filters, but not all yet (see (Not yet) completed list)
I quickly tested them in the `recreate_stochastic_DBP` notebook and it seems to work. Tomorrow I should integrate the dual pol case with the parameters from stochastic DBP into the benchmark framework so I can quickly optimize and compare my FIR filters 

### Monday 11.11.2024

- Helau!
- Today was spent on transmitting images. I started with implementing Gray coding but then ditched the idea as it made everything way more complicated before even being able to transmit pictures at all
- I then was able to actually transmit images and show the results after a while. I went on to implement an interactive plotly display that let's the user play around with SNR and chromatic dispersion while the original and distorted pictures are shown side by side.
I noticed that even without impairments, some parts of the image would change
- A lot of investigation into this revealed that the QAM detector can only process identically distributed symbols as it is implemented right now. If the data is not random, the scaling of the downsampled signal, using standard deviation, is not valid anymore.
- For the image-transmission demo, I found a way around this which however is kind of cheating because I use the transmit symbols.
- Finally, I made a better version of the `helpers.update_status` functionality. It is also very easy to switch over to the new one, which I am a bit proud of.

### Friday 08.11.2024

- Finished the WDM channel implementation. Results from the learnable FIR-filter system still are amazing and better than DBP. This leads to Darko questioning whether we have a mistake somewhere. If my system really performs as well as it might seem, then I'm wondering why no one else has done this before since the approach seems quite intuitive.
- Darko asked me to see how the SER looks if I fix the TX filter to an RRC and optimize only the RX filter. Also here the SER is better than with digital backpropagation.
- I then fixed the trainable RX FIR to real weights only. After optimization it performs *exactly* as well/bad as in the uncompensated case.
The complex weights seem to have a great (positive) impact on the performance.
- Discussed with Darko again, we agreed that I will recreate the results from the digital stochastic backpropagation paper again and benchmark my system against that.
Therefore I have to go to double polarization again, maybe also find a more elegant way to solve that.

### Thursday 07.11.2024

- So I was able to implement the custom loss function that penalizes undesired spectral components of the filter's frequency response. The frequency response is summed over the entire width. Before the summation, components that are further away from $f=0$ are weighted increasingly.
- Then I optimized the system for different optical powers and calculated SER. The system outperforms digital backpropagation **by far**, which leads me to believe something is off.
For now I will prepare the presentation for the supervisor meeting and for that go through the entire forward pass of the system again.
- I decided to **ditch the multi batch stuff** since it makes everything a little more complicated, requires adapting a lot of components and functions, and yields only a very small, if any, advantage over single batch processing. Maybe just increase the batch size instead.
- Had my meeting with Darko, decided to implement multiple WDM channels next.
- Started implementing the WDM channels.

### Wednesday 06.11.2024

- Added the SER theory curve to the results of FIR filter optimization of NL fiber link.
- My optimized FIR filters seem to outperform the RRC version. However, the spectrum of the TX FIR filter is **very** broad and therefore this is not really realistic.
→ a loss should be added for a filter that has frequency components outside of the center
- Started to implement a custom loss function that penalizes filters with broad frequency responses. It did not work however, some stuff about gradients is going wrong.
I suggested looking into how to make a custom loss function with torch

### Thursday 31.10.2024

- Continued with the multi-batch stuff. I was able to recreate results from single batch notebooks that aimed to recreate 1. Darkos 2012 NL BER paper and 2. The results from the Stochastic Digital Backpropagation paper.
- Probably should make like a list with functions and components and notebooks that have been adapted to multi batch execution → find it here: (Not yet) completed list
- Talked to Sergio about how to make my model converge. We tried and tried and then found out that the receiver was constrained by scaling:
The received signal has some power P and therefore some constrained maximum amplitude. When detecting symbols, I normally scale the signal so that it fits the constellation (inside of `QAM_detector`). In the FIR optimization however, there was no scaling implemented. Since the FIR filter was being normalized at every step, the rx and tx symbols could not be made equal.
After removing the normalization step, the filter converges to a beautiful RRC <3.
- In the future, watch out for such scaling problems. Sergio noted that the TX filter should always be normalized. If not, the optimizer might just choose to drive the signal level **very** high in order to overcome the noise. However, I feel like this is not the case in my simulation, since noise is added later and since the modulator is the component that sets the level of the signal before noise is added.
Still keep this warning in mind.
- Also Sergio told me to normalize the filters differently:
`self.weights /= torch.sum(self.weights.abs())`     instead of 
`self.weights /= torch.sum(self.weights).abs()` 
I have not really thought about if it makes sense and why, should probably do it at one point.

### Wednesday 30.10.2024

- Started to implement multi-batch processing today. It is a mess because a lot of stuff has to be adapted. For example, the `calc_signal_power` function has to return a result of shape `[n_batches]`. Every batch could either have different signal power or the power could be averaged over all batches.
The `BER_vs_SNR_QAM` script has been adapted successfully. Then I started to work on the FIR optimization notebook which is definitely not finished yet. No idea whether the NL fiber channel works properly. **Compare SER to the single batch case**.
Probably, the calculation of the magnitude has to be adapted, but that is just a guess.

### Tuesday 29.10.2024

- Looked a bit into optical signal processing for communications.
It seems like Francesco has done quite a bit of work on equalization, using both optical and digital signal processing at the same time.
Some more interesting publications are open on my MacBook
- Made a small model that can correct a phase shift by comparing input and output waveforms. Also played around with multi-batch processing.
Using multiple batches during optimization seems to improve the accuracy of the optimized model, while it seems (at least in the specific case I studied) to not increase the runtime. There was no difference in runtime between N_batches = 1 and 5000.
- Using multiple batches is especially useful in cases where the signal is noisy (I think)

### Monday 28.10.2024

Update: the problems were later resolved (31.10.2024). It was due to normalizing the RX filter, which scaled the signal `rx_down` and made it impossible for the system to scale this signal correctly

- Made a pretty cool system in `lib/comm_links`, which allows to insert DSP blocks both at the receiver and the transmitter. This means that different predistortion/equalization techniques can quickly be compared.
- Tried to optimize FIR filters so that they improve the transmission quality over the NL fiber channel. Because I did not find a good solution quickly, I tried to fix the transmitter to be a RRC pulse and only train the receiver so that the RX FIR becomes an RRC as well.
So far I have not found a way that leads to convergence, the loss kind of stays constant during training. Which is weird because the longer I train the more the RX filter looks like an actual RRC.
- I tried two different loss-calculations: loss(downsampled_rx_signal vs tx_symbols) and loss(rx_signal vs tx_signal). I am not sure if comparing real and imaginary part separately and adding their losses is really the correct way to do this.
- I kind of feel like there is a phase shift that gets introduced by the channel, which the FIR filters cannot really compensate. It can be seen in the RX constellation plots.
→ try to make a **very simple** system that can compensate a constant phase shift via optimization

### Friday 25.10.2024

- In soliton propagation, the time domain waveform of the pulse does not change along the transmission distance. However, there is a phase rotation, which does not affect the **magnitude** of the field. Thus, when optimizing to find the soliton pulse shape, the loss should be calculated on `abs(signal)`.

### Thursday 24.10.2024

- Changed up the FIRfilter class a bit, seems to be less complicated now and at the same time more universal, always uses complex weights now and can be set to return only the real part.
- Added some documentation on how to make matplotlib plots into an animated `.mp4` (in `tips_and_tricks`)
- Gave up trying to make a FIR-CD compensator by taking the ideal frequency response and making it into filter coefficients using the inverse Fourier transform, because I started to believe this approach does not work.
Instead I just let the FIR filter learn to compensate for chromatic dispersion, which seems to work fine on rrc pulses, would be interesting to see it implemented in a communication system and compare BER to the freq. domain one.
- Also made a CD compensator that uses a randomly initialized frequency response and is optimized through backpropagation.

### Monday 21.10.2024

- Made an interactive plot that shows how a single pulse is affected by transmission through an optical fiber. You can play around with dispersion, nonlinearity and optical power
- Used this plot to study solitons. A soliton can only arise in certain conditions, which depend on the pulse duration and energy as well as $\gamma$ and $\beta_2$(see [Optical Soliton)](../Knowledge/Optical%20Soliton.md). By adjusting the sliders, a soliton pulse shape can be found.
- Then I tried to make a system that transmits a pulse over an optical fiber and finds the pulse shape corresponding to an optical soliton (sech^2) through optimization.
It works by minimizing the MSE between input and output signal. Since a soliton does not change it's shape during propagation, they should be equal (for a lossless fiber).
The optimizer is able to find the soliton pulse shape. However it is necessary to 'smoothen' the coefficients during optimization. If this is not done, a sech^2 pulse shape can be kind of seen after optimization, however it has very very high frequency components.

### Friday 18.10.2024

- Made two interactive plots with plotly: one showing how the received constellation points change when playing around with SNR and dispersion, and one showing the received waveforms with/without CD compensation when changing the dispersion parameter D
- Also made a new channel model called `channels.dispersive_awgn_channel` which does exactly what it's name would suggest. In this model, the SNR is set rather than specifying noise and signal power separately.
- Made a notebook called `tips_and_tricks` and put the instructions for interactive plots and for analyzing time consumption of a program in there

### Thursday 17.10.2024

- Finalized the validation of my SSFM implementation. I recreated a graph from 'Irukulapati - Stochastic Digital Backpropagation' that shows SER vs input power for a multi-span fiber link.
- Started to work on my presentation for next weeks supervisor meeting
- Started to clean up some code, got stuck trying to make interactive plots for dispersion
    - Also stopped making `channels.dispersive_awgn_channel` because of being stuck with visualizations

![image.png](image%20(38).png)

    








