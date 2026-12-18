# Daily Biznez

Link to [Journal,](Journal.md) [Lab Journal](Lab%20Journal.md), [Simulation,](Simulation.md) [Meeting Notes](Meeting%20Notes.md).

# Reading

- [ ] Cartledge - Digital Signal Processing for fiber nonlinearities
Section 6 on *Encoding in the nonlinear Fourier spectrum*
- [ ] Learning time series shapelets
[https://www.ismll.uni-hildesheim.de/pub/pdfs/grabocka2014e-kdd.pdf](https://www.ismll.uni-hildesheim.de/pub/pdfs/grabocka2014e-kdd.pdf)
- [ ] Shapelet transform, wavelet transform
- [ ] Thesis from Mikael Mazur on *High Spectral Efficiency Transmission using Optical Frequency Combs* has details on how MZMs etc. are implemented.
[https://core.ac.uk/reader/228339600](https://core.ac.uk/reader/228339600)

![image.png](Assets/Daily%20Biznez.assets/image.png)

    Interesting reference

- [x] Soren's autoencoder paper
[https://arxiv.org/abs/2410.16125](https://arxiv.org/abs/2410.16125)
- [x] All optical nonlinear activation function
*Sub-milliwatt threshold power and tunable-bias all-optical nonlinear activation function using vanadium dioxide for wavelength-division multiplexing photonic neural networks*
[https://www.nature.com/articles/s41598-025-90350-3.epdf?sharing_token=7WcsTGk4yf6edh6syR0vDdRgN0jAjWel9jnR3ZoTv0P0QXVi8laELHAdiPZ9MS6sI2xCAdyx6hO-AsAkRMOrRjNOKfDaPoVO1vBm-DcboHM6gdxvlOypFcLitAdkTN2BxyL-6ApI58AbaBOokuhwrhJc_ho7whfsABzUvmk30L8%3D](https://www.nature.com/articles/s41598-025-90350-3.epdf?sharing_token=7WcsTGk4yf6edh6syR0vDdRgN0jAjWel9jnR3ZoTv0P0QXVi8laELHAdiPZ9MS6sI2xCAdyx6hO-AsAkRMOrRjNOKfDaPoVO1vBm-DcboHM6gdxvlOypFcLitAdkTN2BxyL-6ApI58AbaBOokuhwrhJc_ho7whfsABzUvmk30L8%3D)
- [ ] Seb Savory - Digital Coherent …
Sentence between page 5 and 6 related to wavelets, reference
- [ ] Freq. domain filters in *Adaptive Filter Theory* by *Simon Haykin* 
- [ ] Journal updates
- [ ] Stuff from people in MLIPS (Methodi, Oignen, Soren)
- [x] *Overlap and save* for passing long signals through the channel without having huge neural network equalizers → [Overlap and Save Method](../Knowledge/Overlap%20and%20Save%20Method.md)
- [ ] 

# Simulation upgrades

- [ ] Overlap and save for having longer signals but small FFT-NN layers
- [ ] Implement AWG as a channel select filter (see Sørens code)
- [ ] Select scenarios, note them down, make new database

+ ### Week 47
  - [ ] Decide which courses to take (sign up period for 3-week period is right now)
  - [ ] Re-submit PhD plan
  - [ ] Figure out whether I have to do something to get the money back
  - [ ] Set up proper search filters for papers
  - [ ] Find a cool summer school
[PhD courses in Denmark](https://phdcourses.dk/)
  - [ ] Use LLM to set up IEEExplore search filters
+ ### Week 44
  - [x] PhD plan (+add Christophe as a supervisor)
  - [x] ~~PhD survey~~
  - [x] Save the overleaf project of the OFC submission
  - [ ] Document the OFC project
  - [ ] Learn about scite.ai
  - [x] Clean up the lab
  - [x] Schedule next group meeting
+ ### Week 35
  - [ ] Add boxplot to the slides for one N_samples_train
  - [ ] Why does the ODE solver surrogate produce any error at all?
It is trained based on the exact same differential equation.
  - [ ] Get the tabletop SOA from Alan
  - [ ] 
  - [ ] Prepare experiment
    - [x] Book lab table
    - [ ] Book equipment → circle back with Francesco
    - [ ] Get SOA (either from Alan or the one we might have at DTU)
  - [ ] Clean up code:
    - [ ] Commit code changes
    - [ ] Add the tracking of validation loss to `surrogate_model.fit`
    - [ ] Add the new components to `OptOptCom.components`
    - [ ] Finally implement correct handling of signal dimensions
→ everything should be [batch, N, L] under the hood
  - [ ] Continue BER estimation
→ make sure that my 5sps rrc0.1 waveforms actually look like the ones from Alan
  - [ ] Investigate overfitting / regularization (SI book, page 12)
+ ### Week 34
  - [x] Re-organize the work3 directory
        - folder name `SOA_NMSE_vs_N_datapoints_train` (remove the `_datasets` at the end)
        - for every dataset make one folder (e.g. `2026_08_11_experimental_data`)
        - this folder contains the files `dataset_train`, `dataset_test` and a folder `results` into which the results-dicts are stored
  - [x] Try to add the dataset name to the arguments of the `batch_job_script`
  - [x] Adapt the `job_script.py` accordingly
  - [ ] Use Alans clock recovery
  - [ ] Actually use the validation dataset from Alan
  - [ ] Give some more thought to the BER calculation/prediction
  - [x] When loading data from disk, reload only the items that are not already loaded (check vs filename)
  - [ ] Train on RRC only, validate on random signals, see which models generalise better
  - [ ] When I have experimental data from the setup **without the SOA**, train a `surrogate_wrapper` with the Agrawal model, then remove the trained Agrawal surrogate from the wrapper (replace with `do_nothing_device`) and see whether the trained `input_converter` and `output_converter` are able to accurately predict the signal distortion from the experiment without the SOA
  - [ ] Can the trained model accurately predict the behavior of the SOA on a sampling rate that it was not trained on? (maybe in terms of predicting BER)
  - [ ] When I have experimental data from the set-up without the SOA:
Determine the necessary noise variance that leads to the correct BER curve
+ ### Week 33
  - [ ] Learn how to strip outputs from jupyter notebooks for git
  - [ ] Add sampling of I_inject to the draw.io diagrams
  - [ ] Add elapsed training time logging
  - [ ] Measure inference time of the models
  - [ ] Send out the git workshop slides
+ ### Week 32
  - [x] Add Lsignal hyperparameter to logging dict 
  - [ ] Sweep Lsignal as training parameter
  - [ ] Revision of half year report
    - [ ] Add Christophe as a supervisor
  - [x] Mathematical formulation
  - [x] Make supervisor meetings presentation
→ three columns
  - [x] Get back to Alan for experimental data
→ document
  - [x] Document models + normalization etc.
  - [x] Make powerpoint animation with git commits and branches
+ ### Week 31

    #### Priority high

  - [x] Understand what I am doing with the torchdiffeq model
    - [x] Diff-eq model: Add hypernetwork, that also leads to random initialisation of the parameters. Wait, does it actually need a hypernetwork? Or should it be able to be adaptive to the power intrinsically? Randomly initialise the parameters either way
  - [x] Wait for holiday approval (Japan) then cancel the Research Evaluation Site Visit thing (10/11/12 Nov.)
  - [x] Find mathematical formulation, notation → for supervisor meeting
  - [ ] Read Isidora's SOA SOTA
  - [ ] Review MLiPS publications on optical amplifier modelling
  - [x] Make diagram for FIR-NN
  - [x] Make slide with model comparison
  - [x] Make database, define a suitable dataformat, document well
  - [x] Read data from Alan, give feedback
  - [x] Choose training parameters for the different surrogate models, integrate those into the batch job script
  - [x] Train models with way less samples to see if trend
  - [ ] Finally make an overview of the surrogate models and especially signal scales!!!

    #### Lower priority

  - [x] Make notebook in which I have routines for translating raw traces from Alan into the expected format
  - [ ] Study the system identification slides from Paul, Isidora
  - [x] Re-do the parameter identifiability analysis with taking into account the normalization of the output signals.
  - [ ] Test how well the models can extrapolate to powers they didn't see during training
  - [ ] Get gain vs PSOAout curve from Alan
  - [ ] Study and summarize evaluation methods (PEM, residual analysis etc.)
  - [ ] Normalize NMSE vs. N° samples curves by the number of parameters per model, see if some trend
+ ### Week 30
  - [x] Write invitation to the git workshop
  - [x] Implement
    - [x] LSTM
    - [x] Reservoir → use `pytorch-esn`
+ ### Week 29
  - [x] Log out from the lab PC
  - [x] Implement LSTM also, not only vanilla RNN
  - [x] Add slide that descibes the scales / rescaling of the signals in the surrogte modelling workflow
  - [x] Task in PhDigital
  - [x] Lay out timeline for OFC submission
  - [x] Maybe the torchdiffeq surrogate also needs a reflection padding
  - [x] Make a slide in the supervisor meeting deck that shows what I am currently trying to surrogate model (block diagram of all things that are happening in the Sacher-Poon data generator, equivalent for the SOA)
  - [x] Do a reservoir model for Francesco
  - [x] Makes new slides about parameter convergence (lumped directly parametrized Agrawal)
  - [x] Read MLiPS paper:
*Beyond white- and black-box modeling tools in optical communications and optical computing:  physics-informed data-driven modeling*
  - [ ] Read the paper that fdro/Isidora sent me on EDFA modelling. There seems to be some overlap to my current work
  - [x] Change TorchDiffEq model: initialise parameters randomly
+ ### Week 28
  - [x] Test whether the torchdiffeq surrogate runs faster on gpu or on cpu, also as function of batch_size
  - [x] Look into the waveforms from Alan
  - [x] Arrange meeting with Alan this week to get experimental data
  - [x] Add the extended input signal generator to the codebase
  - [x] Do another study on parameter convergence, with much more inititalisation noise.
  - [ ] Analyse whether I need float64 for the MRM simulation
  - [ ] Update texts, background image on my linkedin profile
  - [x] Implement a train-test-split in the `data_loader_from_disk`?
+ ### Week 27
  - [x] Add information about the SOA (Thorlabs SOA S7FC1013 Benchtop Polarisation Insensitive Amplifier) to the slide deck
  - [x] Time card
  - [x] Plan, register holidays
  - [x] Implement model fitting autostop upon parameter convergence
  - [x] Create dataset from RK45 sampler, save to disk and use that for future training
Make plan first: training / validation, variable number of samples to include
  - [x] Asses the influence of $\tau$ on the model output. It is not being updated in the fitting!
  - [x] Building a disk-database utility

        Dataset creation:

    - [x] Generator: choose sampler, write data to disk

        Dataset sampler

    - [x] Loading: specify number of elements to load

        Thoughts

    - [x] format of one datapoint in the database: (signal_in: tensor, signal_out: tensor, metadata: dict)
    - [x] database_description should be a field in metadata
    - [x] Ties in with the data_loader_parent

        Metadata:

      - [x] database info
        - [x] batch_size, signal_length, sps, symbol_rate, PAM, SOA parameters
      - [x] one auxiliary parameter tensor, same first dimension (batch_size) as the signals
      - [x] names of the auxiliary parameters
+ ### Week 26
  - [x] Print all assignments of 34242, think about which exercises can go away (for example ex2 on assignment 5 can be moved somewhere else or just be skipped)
  - [x] Find code and example plots of fitting Gaussians to the downsampled signal histograms
  - [x] Move the runge kutta 45 SOA simulator from data_loaders into optoptcom.components, make sure it has the newest version from SOA_collab
  - [x] Check out the MLiPS git server
  - [x] Train the lumped Agrawal model N times, make a histogram of the final parameter estimates. Are they consistent or do the differ each time?
Before starting the loop, make sure to find a set of {lr, n_epochs} that converges
  - [x] Try the torchdiffeq approach from SOA_model_comparison
  - [x] Create SOA traces folder
+ ### Week 25
  - [x] Add reflection padding in the surrogate RNN (avoid transient)
  - [x] Add reflection padding in the RK45 SOA model
  - [x] Practice Villum presentation
  - [x] Read chapter 21 and 22 of *Principles of System Identification, theory and practice*. See also 18.6.3 in the book for an overview of what these two chapter contain
+ ### Week 24
  - [x] Did Francesco add any comments to the proposal.pdf file? Can't see any
  - [x] Find some source that defines a FIR neural network, add to the class description
  - [x] Make the presentation for the VILLUM day
  - [x] Make the presentation for the Journal Club
  - [x] Use Alan's code to generate SOA waveforms.
  - [x] Check 13 week period courses: ML for signal processing? system identification?
  - [x] Study, summarize, implement time delay neural network
  - [x] Add Pedro to the group meetings
+ ### Week 23
  - [x] Prepare supervisor meeting:
    - [x] Thoughts on system identification: am I doing prediction?
    - [x] Darko's approach: what is the point of building a data driven model when the model that I use to generate the data is already differentiable and super fast?
    - [x] Do I have comments on the NNs for syst. ident. paper?
    - [x] Architecture of a Time Delay Neural Network
    - [x] Animation of the modulation amplitude
  - [x] Clean up the lab setup
  - [x] Make a surrogate modelling github repo to share with Isidora
  - [x] Add Isidora to OptOptCom
  - [x] When evaluating modulation amplitude, use a better metric (Agrawal)
+ ### Week 22
  - [x] Implement sampling of auxiliary inputs as latent hypercube sampling
  - [x] In the square pulse generator, multiply pulse length by sps
  - [x] Enable having N_RRC (or sqr or rnd) being set to 0 in the input signal generator
  - [x] Figure out a smart way to avoid the transients from the MRM simulation
  - [x] Write to Alan to align on progress, ask him to share diff.-eq. solver so that I can also generate some data
+ ### Week 21
  - [x] Read the neural networks for system identification paper
  - [x] Coordinate times for Waveguide Fabrication / ML in communications courses
  - [x] Register for scite ai dtu library talk
  - [x] Write to Björk for P1 access
  - [x] Watch the Matlab system identification videos
  - [x] Write the research proposal
  - [x] Clean up the SOA git repo
  - [x] Schedule meeting with Alan + Darko + …
  - [x] Make UML diagram and define interfaces for SOA collab
  - [x] Ask Alan to share the Runke Kutta solver so that I can also generate some training data
+ ### Week 20
  - [x] Prepare questions for Sameer (Journal Club)
  - [x] Prepare for meeting with Alan (Wednesday)
  - [x] Write research proposal for Darko, Francesco
+ ### Early May 2026
  - [x] Make slides on the individual layers of the U-net
  - [ ] Describe also the learning, including loss regularization for small/large std signals
  - [x] Shared repository with Ruiqing name ideas:
OptCommOpt, OptOptCommLib, CRM (Cornelius Ruiqing ML-library), ME^2C (ML enabled E2E comm.)
OptComTorch, 
  - [ ] What is the optical power that is actually used in intra-datacenter communications? Maybe a good story would be to say "with high optical input power to the ring, we might be able to use unamplified transmission, but at this power the nonlinearities are too strong. So we use ML to help out in this case → remove SOA"
This depends on the loss over e.g. 2km of the type of fiber that is commonly used and on the optical band in question
  - [ ] Recreate figure 1 from "Farshid Shateri - Optical Nonlinear Dynamics of High-Speed Silicon Microring Modulators"
+ ### Later April 2026
  - [ ] Prepare my presentation for the Journal Club (29.04.)
  - [ ] Write my half year report

### Friday 16.04.2026

- [ ] When saving state_dicts, make sure not to overwrite, add metadata (especially timestamp), maybe use database functions

### Thursday 15.04.2026

- [ ] Write a draft
- [x] Talk to Francesco whether the signals look like expected
- [x] Train matched filter / FFE on the received data with the knowledge of the transmit symbols

### Wednesday 14.04.2026

- [ ] Optimization of the communication system is quite slow, even when using short signals.
Go into a time analysis and check where the bottleneck is.
- [ ] Free up memory after optimization (E2E framework)
- [x] Get best operating point for the optical transmission by looking at the recorded data
- [x] Set the system up for this OP again, see if the histogram matches.
- [ ] Record all relevant data for repeating this operating point
- [x] Benchmark this operating point: get SER, histogram, eye diagram
- [ ] Generate training data for this specific operating point
- [ ] Train surrogate
- [ ] Optimize E2E, find filter coefficients
- [ ] Run better coefficients through the system.

### Monday 13.04.2026 

How much longer can I use the lab setup?

### Sunday 12.04.2026 Part II

What I have to build:

Surrogate model training:

- [ ] DataLoader
- [ ] Model classes (U-net, ...)
- [ ] Normalized MSE loss function
- [ ] train_surrogate( model, dataloader, loss_func, optimizer )

End-to-end optimization:

- [x] Communication system class autoencoder
- [x] Communication system class RRC / NRZ



**Notes on the communication system**

- Normalization of the input to the surrogate should maybe be just a clip to [-1, 1]

### Sunday 12.04.2026

Today I want to work on the machine learning pipeline.

I know the format of the data that I will record from the experiment.

The ML models should not predict samples that lay in the future.

In the end, I need a model that I can integrate into the E2E optimization framework that I already have.

I could either train the surrogate to upsample from the 2sps input to the 8sps output,

or: map from 2sps to 2sps by downsampling the target waveforms

When using batch normalization in a U-net, the statistics of the signal might change with the signal length. It probably would be a good idea to use the same signal length during both training and inference.

In batch normalization, the mean and variance are calculated per channel. It would make sense to have consistent number of samples during training and inference, the distribution of L_batch vs. L_signal is not that important (only their product)

- [x] Use a different norm than batch? See claude chat
- [x] Consider how to put the metadata into the network (Vbias, Vheater)
- [ ] Figure out the pipeline
- [ ] Define the signal lengths in terms of number of symbols, estimate how long the memory of the ring setup is
- [ ] Define the signal characteristics between the ML pipeline elements
- [ ] Also plan and define the E2E system more precisely 
- [ ] make detailed to do list
- [ ] start working on said to do list

**Notes on normalization**

- Try both BatchNorm and InstanceNorm. The first one calculates the mean and variance over all samples in a batch, the second one calculates those separately for each line in the batch
- [InstanceNorm documentation](https://docs.pytorch.org/docs/stable/generated/torch.nn.InstanceNorm1d.html). Gamma and beta are learnable parameters.

![Image.png](Assets/Daily%20Biznez.assets/Image%20(2).png)

- When using instance norm, set `affine=True`

![Image.png](Assets/Daily%20Biznez.assets/Image%20(3).png)

**Notes on integrating meta-variables**

I want the network to also learn the dependency of the output signal on the meta-variables like the heater and bias voltages. Although there are more sophisticated ways to do this (like FiLM conditioning), I will for now add the scaler value in the bottleneck layer in an expanded form. This gives me one extra channel per value that the first decoder layer has to take into account. I could also add these values again at every of the encoder and decoder stages.

![Image.png](Assets/Daily%20Biznez.assets/Image%20(4).png)

### Osterferien

- [ ] Add resampling in the SOA simulation on order to capture the full spectrum of effects
- [ ] Include Mach-Zehnder modulator in the SOA simulation
- [ ] Add Demings Paper to the references in the experimental slides

### Friday 06.03.2026

- [x] Test the access to the lab computer via RemoteDesktop

### Monday 02.03.2026

- [ ] Remind Christophe to schedule a 1:1 meeting
- [ ] Start writing the next half year report (deadline 15.03.)

### Thursday 26.02.2026

- [ ] Watch the video for lab access (laser safety)
- [ ] Fill the snack agent column in the group meetings sheet
- [ ] Add note to the solution that had a mistake in DTU learn
- [ ] Remind everyone of the ECOC planning, say they are only allowed three slides
- [ ] 50G-PON has a standardized adaptive, equalization → look up what is used there, use it as benchmark for my own experiments (maybe)
- [ ] List myself for another talk in the group meeting
- [ ] Color the TX-FIR light blue in my slides
- [ ] Change noise to OU

### Monday 23.02.2026

- [x] Prepare teaching: do the exercises
- [x] Prepare teaching: go through the student's solutions
    - No good solutions for: 2.6, 2.7, 2.8, 2.9, 2.10, 3.4
- [x] Watch DDPG video from papers-to-code (pytorch)
- [x] Try DDPG on the car thang (continuous)
- [x] Move the supervisor meeting
- [x] Call Peter Kereby
- [ ] Prepare the supervisor meeting
- [ ] Prepare ECOC planning slides (maybe after the supervisor meeting actually)
- [x] Danish homework
- [ ] Sergio + Svitlana on RL?



### February 2026

- [ ] Expense the Korean food for Christoph on my golden credit card

### Christmas

- [x] Read the Forney paper that Darko has sent
- [x] Make new series of group meeting events
- [ ] Invite people to give group meeting presentations
- [x] Prepare the RL excercise for 34242
- [x] Prepare the other exercises
- [ ] Read all the papers that are in my reading lists
- [ ] Try to get more updated on MRMs and IM/DD
- [ ] COURSES!!!!!!
- [ ] Also think about information theory special course
- [ ] Implement DFE 
- [x] In the plot of the optimized voltages and detuning, add the result for the NRZ case in a different color





### Further References for IM/DD systems

- [ ]  



### Until CLEO deadline: 01.12.2025

- [ ] ~~Draw / write a detailed description of the benchmark system, including all the changes below~~
  - [ ] ~~Implement RC-LPF in the MRM~~
  - [ ] ~~Switch from SNR to P_rx by implementing PD thermal noise~~
  - [ ] ~~Implement photodiode lowpass (LPF and thermal noise can be taken from Søren)~~
  - [ ] ~~RX FFE at 1sps~~
  - [ ] ~~Switch to NRZ~~
- [ ] ~~In the schematics, replace NNs with LUT, decision circuit~~
- [ ] ~~Find citable source for the ring modeling + parameters~~
- [ ] ~~Formulate the problems that a MRM introduces **concisely**~~
  - [ ] ~~Why does the MRM show EO-lowpass behaviour even without RC?~~

### Wednesday 29.10.2025

- [x] Fill in timecard
- [ ] Get a grip on the necessary dtypes. Can we go up to complex128 only for the MRM model and then got back to complex64 outside of it?

### Tuesday 28.10.2025

ACP Presentation

- [x] Make all slides nice
- [x] Practice

MRM optimization

- [x] Add batch and polarization dimension to the MRM model
- [x] Remove the last loop
- [x] Make a system with a neural network decoder
- [x] Make the whole system based on one-hot symbols
- [x] Make DSP 2sps, add upsampler for analog domain (high oversampling rate)
- [x] For a realistic IM/DD setup, use one of Sergio's papers (FIR length etc.)
- [x] Comment the code for the communication system, also make a schematic of all the components in there (for myself as well as for others, is draw.io a good choice?)
- [x] How to optimize tx constellation points? Normalize to be between 0 and 1? Is zero a sensible choice? How does it interplay with V_bias and V_pp?

### Thursday 16.10.2025

- [x] Prepare presentation for the group meeting
[https://vimeo.com/showcase/11915524?share=copy](https://vimeo.com/showcase/11915524?share=copy)
9125_COCE#336

### Monday 13.10.2025

- [x] Get an understanding of the calculation of $a(t)$ and $\phi(t)$, document it
- [ ] Make sure that in the startup of the ring simulation, the a and phi are set to be $a(V=0)$ and $\phi(V=0)$, or something else that makes sense and does not lead to $T>1$.

### Thursday 09.10.2025

- [ ] Modify the MRM to take in inputs of shape `[N_batches, N_pol, N_samples]`
- [x] Modify the MRM to actually implement the polynomial approximation of $a(t)$ and $\phi(t)$, and document everything.
- [x] Introduce a bias and a peak-to-peak voltage parameter for the modulation
- [ ] Make a new folder structure on the HPC, archive everything that is not needed right now. Make sure the python env is at a top level and can be used from within subfolders

### Wednesday 17.09.2025

- [ ] Read references on page two of *Ultrafast coherent dynamics of microring modulators* [28-32]. Also maybe [33]
- [x] Upload the solution to Intelligent Systems Exercise 2

### Friday 12.09.2025

- [x] Prepare Intelligent Systems Exercise 2
- [x] Delete the room booking for Monday (can go to Darko's office)
- [x] Read more of Sergio's papers
- [x] Research these topics:
  - [x] Direct modulation of lasers from *Fiber Optic Communication Systems* book
  - [x] General SotA of IM/DD

### Thursday 11.09.2025

- [x] Find a way to meet with Sergio + Darko + Francesco
Francesco is on holiday until (incl) Wednesday next week
Sergio is not in the office next week starting Tuesday (?)
The week after that I have the Sustainability course

### Wednesday 10.09.2025

- [x] Send the tutorial solutions to Darko
- [x] Decide on the CodeRefinery workshop

### Tuesday 09.09.2025

- [x] Prepare the Intelligent Systems Tutorial
- [x] Work on the PhD Plan
- [x] Meet Sergio
- [x] Complete the Sustainability Course Homework
- [x] Extend the room booking for Sergios rehearsal

### Week 19

- [x] Now that I have a samples-to-one-hat mapper, I also need a one-hot-to-symbol mapper, so that I can calculate the SER based on the one-hot-outputs of a neural network.
- [x] Update LinkedIn profile: research assistant and now PHD, title picture

### Week 12

- [x] Think about doing the DSP at 2sps in the transmitter as well
How can the pulse shaped signal be upsampled from 2 to 8 sps? Interpolation?
- [x] Add some extra info to the database, depending on which model is selected. Important one is for example dz_km in the case of DBP → database is discontinued

### Week 10

- [x] Add chromatic dispersion again
- [x] Adapt the `system` so that the power that is set is actually sent
- [x] Add Oliver to the group meetings email, send him the schedule
- [x] Make a pulse shaper that measures the magnitude squared of the signal and can adjust the output depending on that.
- [x] Reading:
  - [x] Nonlinear Filter PhD Thesis
  - [x] Seb Savory [Coherent Reception](https://ieeexplore.ieee.org/document/5464309)
  - [x] Latest paper from Søren

### Wednesday 25.02.2025

- [x] Where does this shape of the TX spectrum come from???

![image.png](Assets/Daily%20Biznez.assets/image.png)

### Friday 21.02.2025

- [x] Read up on MZM and coherent reception, make a note, make a slide in `simulation.pptx`
- [x] Go over the `WDM_fiber_link_systems` file:
  - [x] Remove the slicer
  - [x] Add dummy components for the modulator, receiver
  - [x] Make sure it represents the system I actually want right now
- [x] Read this paper from Seb Savory

### Thursday 13.02.2025

- [ ] Look at the NLPR limit again. Make a histogram that shows how large the instantaneous optical power is by collecting the data in the splitstep fourier method

### Wednesday 12.02.2025

- [x] Why does the CDC not reach AWGN theory only when the power goes up? gamma is set to zero
- [x] What are the rules/guidelines for spacing channels in WDM? Guard band, channel spacing as functions of signal bandwidth.What is the bandwidth of an RRC signal
- [x] How does aliasing happen? Digitally only or also physically?
- [x] Re-do the channel spacing, guard-band and bandwidth relations. The sizes should depend on each other reliably
- [x] Make a (1st order) Gaussian + Brick wall filter that automatically downsamples the signal to 2sps
Check if this downsampling actually works by using it instead of a downsampling device

### Thursday 06.02.2025

- [x] Make a notebook that displays all results that I have at once
- [x] Find a way to store the architecture of the FFT-NN and the step sizes of the DBP in the database
Maybe make an extra field called 'additional info' and store TX DSP and RX DSP as a string?
- [x] Start making a new database with only the scenarios from the table in [Simulation](Simulation.md)

### Wednesday 05.02.2025

- [x] See if the power normalizer is actually necessary
- [x] Try to use the FFT-NN also in the transmitter
- [x] Multi span simulation:
  - [x] Find a setting where the VSE actually works
  - [x] THEN try the FFT-NN

### Tuesday 04.02.2025

- [ ] See if adding more trainable parameters to the Ling Liu VSE further improves the performance
- [x] See why DBP does not work properly in the case 'Single span 160 km' when the channel select filter is turned on

### Monday 03.02.2025

- [ ] Implement one step SSFM and frequency domain deep neural network
- [ ] Re-run the scenarios where the DPB did not work properly on Friday with the new step size selection
- [ ] Clean up the DBP code, as in going from dz_km to steps per span
  - [ ] It would also be good to add this to the parameters that are being saved

### Friday 31.01.2025

- [x] Read through the material that Francesco sent to Yuhang
- [x] Implement NL phase rotation limiter

### Monday 27.01.2025

- [ ] Test out the newly accomplished VSE on multiple channels, multiple polarizations
- [ ] Run the DBP equalizer on the same conditions
- [x] Start making a presentation for Darko, including the results from above
- [ ] Make a one step mimic SSFM equalizer and move all the Volterra attempts to the archive
- [x] Make the c operator in the Liu VSE an optimizable parameter

### Thursday 23.01.2025

- [x] Talk so Søren about VSE stuff
- [x] Implement the time domain VSE as it is noted in *Ling Lui - Intrachannel Nonlinearity Compensation by Inverse Volterra Series Transfer Function*, description starts below figure 5

### Wednesday 22.01.2025

- [x] Read some optical phase conjugation stuff to prepare meeting with Christian

### Monday 20.01.2025

- [x] Send out email to the group with what we agreed on regarding the group meeting
Put the document on the M: drive
- [x] Arrange a meeting with Christian
- [x] Go to the Bachelor presentation of Brandon Xintian Duan on the 23rd?

### Friday 17.01.2025

- [x] Set step size to 1 km, collect results for my use cases
- [x] Fix the friggin Volterra Equalizer, either by stealing from Søren or by calculating the kernel analytically
- [x] Talk to Francesco about SSFM accuracy, the MLIPS communication simulation repository etc.
- [ ] Start reading the journal updates regularly 

### Monday 06.12.2024

- [ ] Look up AWG filter for optical channel select and implement, then cancel the phase rotation and see if the DBP works then

#### Monday 09.12.2024

- [ ] Rethink the receiver sided optical filter, do so by supplying the whole field to the DPB algorithm. Maybe make the filter optional.
- [x] Rename 'noComp' to 'CDC' (also in the results database)
- [ ] Implement channel select as a gaussian filter

### Tuesday 03.12.20024

- [ ] Find some CDC curves and see if my simulation reproduces them

### Thursday 28.11.2024

- [ ] Maybe update the delay line component to use `torch.unfold`

### Monday 02.12.2024

- [ ] Look into multi-channel DBP
- [x] How can I implement the time domain Volterra series based equalizer?
See *Volterra Filtering for Nonlinearity Impairment Mitigation in DP-16QAM and DP-QPSK Fiber Optic Communication Systems, Nonlinear Electrical Predistortion and Equalization for the Coherent Optical Communication System*
- [x] Read into what is possible with DSP, like how easy is it to implement running FFTs?

### Thursday 21.11.

- [ ] Read through 'Digital signal processing for fiber nonlinearities' carefully, it has some parts about multi-channel DBP which could become interesting. Also look at the references
Ref [27] for example

### Wednesday 20.11.

- [ ] Make a function for a new database that is different from load_database
Load database should throw an error if the database does not exist
- [x] Start with the supervisor presentation
- [x] Add theory curves to database

### Tuesday 19.11.

- [ ] See if using longer filters in TXRX_FIR makes the SER better

### Monday 18.11

- [x] Optimize TX and RX using a 3 WDM channel system, the transfer the learned coefficients to the one channel case for comparison with DBP
→ does not work
- [x] Make a results-database

### Friday 15.11

- [x] Compare optimization when using loss between real and imaginary part and between magnitude and phase

### Thursday 14.11.

- [x] Replace `lib` with `lib_dualPol`

### Tuesday 12.11.

- [ ] Read up on what using complex coefficients in FIR filters implies regarding it's abilities

### Monday 11.11.

- [x] Recreate the results from the *Stochastic Digital Backpropagation* paper.
  - [x] Find a elegant way to get double polarization, maybe by extending all classes with a `n_pol` variable

### Friday 08.11.

- [x] Improve the `helpers.update_status` function to display multiple lines and do so after separate calls
- [x] Make a gameplan for how to implement a number of N WDM channels (N should be uneven)
- [x] See if I can reconstruct the symbols from channels other than the COI (other than centered around $f=0$)

### Thursday 07.11.

- [x] How to make a custom loss function with torch

### Wednesday 06.11.

- [x] Upload Bernards paper to Onedrive
- [x] Add a lowpass filter in the receiver. This makes the system more realistic as the photodiode in the receiver actually has a finite bandwidth
- [x] Think about a criterion that stops optimization if the loss does not go down significantly anymore.
For some inspiration, look at the supplementary information in *'Deep photonic network platform enabling arbitrary and broadband optical functionality'*, section IV

![Image.png](Assets/Daily%20Biznez.assets/Image%20(5).png)

### Tuesday 05.11.

- [x] Think about how to penalize a very broad spectrum

    ~~Maybe normalize the spectrum to have max(abs(spectrum)) = 1 and the integrate?~~

    ~~Is it good or bad to force the system to be lowpass by penalizing higher freq. components more?~~

- [ ] Research nonlinear transfer functions in photonic integrated circuits

### Friday 01.11.

- [x] See if the use of multiple batches makes the convergence of the FIR filters faster
(right now the optimizer needs more epochs to converge if the signal power is higher)

### Wednesday 30.10.

- [x] Fill out timecard
- [ ] Try this implementation of a complex MSE from [here](https://github.com/pytorch/pytorch/issues/46642)
`def complex_mse_loss(output, target):`
`    return (0.5*(output - target)**2).mean(dtype=torch.complex64)`
Also look into [Nonlinear activation functions](../Knowledge/Nonlinear%20activation%20functions.md)

### Tuesday 29.10.

- [x] make a **very simple** system that can compensate a constant phase shift via optimization
- [x] turn off nonlinearity in the benchmark notebook, fix the rrc in the tx, see if the rx fir converges to rrc as well

#### Monday 28.10.

- [x] Make a learnable transmission system with a NL link with the parameters that Darko and me agreed on, optimize the FIR filter coefficients
- [x] Find an architecture that makes it easy to compare future systems I build with digital backpropagation and the AGWN limit and non-compensated links

#### Friday 25.10.

- [x] Make visualizations so that they work on both mac and windows. See notebook `theory/dispersion_compensation` and claude conversation for something that uses plotly sliders and seems to work on mac, maybe write an abstraction function for the sliders because they are annoying to set up
- [ ] Apply the learned FIR CD compensator to an actual communication system, benchmark against analytic (freq. domain) version
- [ ] Compare OptiCommPy and my own simulation in various scenarios

#### Tuesday 22.10

- [ ] Fit an actual sech^2 pulse to the optimizer result for the soliton
- [x] Make a FIR dispersion compensator that has limited length

    → generate the filter by turning the frequency- into an impulse response

        this approach did not work

- [x] Learn a CD compensator and benchmark it against the analytic FIR version (see above)

    → what should the input signal look like? Single pulse/PAM or QAM signal etc.

- [x] Research this AIT winter school and the people that are there

### Monday 21.10

- [x] Make an interactive notebook that propagates a single pulse through the fiber, sliders change L, Nf, gamma, D, alpha
- [x] Set up an optimizer that finds a soliton pulse shape (no noise, loss)

### Friday 18.10.

- [x] Make interactive plots, maybe using plotly? See claude.ai
  - [x] Finish `channels.dispersive_awgn_channel` 
- [x] In the supervisor meeting .pptx: Insert validation from analytic solution, opticommpy
- [x] Add a note about digital backpropagation, including epsilon

### Wednesday 16.10.

- [x] The dual-polarization SSFM model should work **exactly** like the single polarization case if only one signal is supplied

### Monday 14.10

- [x] Use OptiCommPy to recreate Darko's 2012 BER results

### Wednesday 25.09.

- [x] Recreate the damn V-curve
- [x] See if passing multiple batches simultaneously speeds up simulation

### Monday 23.09.

- [ ] Learn more about autoencoders, like what is it and can I use it for a transmission system model?

### Tuesday 17.09.

- [x] Delete old Github account linked to cormid@dtu
- [ ] In the nonlinear fiber link simulation:
  - [x] show V-curve behaviour without noise loading
  - [ ] show that DB inverts the channel if ~~nonlinearity~~ ASE noise is zero

### Monday 16.09.

- [x] Implement digital backpropagation using the SSFM
- [x] Implement variable step size
- [x] Count left over vacation days
- [ ] Study symbol detection (how are symbol decisions made optimally?)
Maybe find some info in chapter 7.5 Optimum Receiver for Digitally Modulated Signals of *Proakis - Communication systems engineering*
- [x] Run simulations on the cluster

### Tuesday 10.09.

- [ ] Add this visualization: slider changes nonlinear index $\gamma$, the spectrum is displayed

### Monday 09.09.

- [x] Work on the presentation for the group meeting.

### Friday 06.09.

- [ ] Eye diagram
- [x] See what has to be done for the presentation
  - [x] Is there already a place for the NL channel V-curve?
- [x] Recreate the V-curve

### Wednesday 04.09.

- [x] Calculate correct SNRs for the fiber channel
- [x] See if the dispersion compensated fiber channel reaches the AWGN limits
- [x] Work on the presentation

### Tuesday 03.09.

- [x] Make some dispersion stuff
  - [x] Implement QAM
  - [x] Make constellation diagrams at the receiver
  - [x] Look at the constellation at RX after a dispersive-only channel
  - [x] Implement dispersion compensation block
  - [x] Look at the constellation diagrams again
- [ ] What is an eye diagram's Q factor?
- [ ] How is an eye diagram found for complex constellations?

    → One for real and one for imag?

### Monday 02.09.

- [x] Brainstorm the contents of my group meeting presentation
- [x] Order the DTU credit card
- [x] Read Søren's ECOC [paper](Papers.md#nielsen-sørens--ecoc-paper) and prepare for presentation

### Friday 30.08.

- [x] Go Through Ronnys chapter
- [x] Read chapter 8.7.2 of Agrawal FiOpCoSy
- [x] Try implementing QAM
- [x] Make further ToDo list
- [x] Visit Lars Dittmann
- [x] Visit IT (screen glasses, complain about HP, ask for Mac)
- [x] 1 pm group meeting
- [x] 2 pm department lecture




