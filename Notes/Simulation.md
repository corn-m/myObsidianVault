# Simulation

Link to [Surrogate models](Surrogate%20models.md).

 A signal has shape $[N_B, N_{pol}, L_{sig}]$

For training and hyperparameter optimization, use [weights%biases](https://wandb.ai/site/pricing/)

Also [torch jit](https://pytorch.org/docs/stable/jit.html) might be interesting



### Q2 2026 microring modulator surrogate modelling

The goal in Q2 is to compare different black box models in regards to their capability to capture the input/output waveform mapping of a microring resonator modulator.

We explicitly model only the ring and no other components like DAC/ADC, el. amplifiers etc. The input signal is an electrical waveform (randomized pulse shaping) between -1 and 1. The optical input is a continuous wave (0Hz linewidth) laser. Also, the bias voltage, peak-to-peak voltage and laser detuning are part of the model input.

The output is the magnitude squared of the output electric field.

# Class structure

## `data_loader` (parent)

This parent class defines the functions and interfaces for sampling either **A** simulated or **B** experimentally recorded data.

**`__init__( batch_size )`**

`batch_size`: number of [signal, aux input] pairs that are generated at each call to `sample()`

**A**: initializes the MRM model

**B**: pre-loads the recorded waveforms and auxiliary data from disk

**`sample() → [ input_signal, aux_inputs, target_signal ]`**

Does not take any arguments

`input_signal` is the randomly pulse shaped electrical driving signal of the MRM, always stays in the range $[-1, 1]$

`aux_inputs` are the the randomly sampled $V_\text{bias}$, $V_\text{pp}$ and $\Delta \lambda$

`target_signal` is the MRM's output optical intensity squared: $|E_\text{out}|^2$



### **`sacher_poon_data_generator` (child)**

Child class of `data_loader`

**`__init__( batch_size, L_signal )`**

            1. instantiates the `input_signal_generator` and `auxiliary_input_generator`
            2. sets the transmission parameters [ symbol_rate ] 
            3. sets the two different oversampling rates [ sps_inout, sps_mrm ] and instantiates the resampling devices
Should both oversampling rates be identical, replaces the resamplers with `do_nothing_device`
            4. instantiates the MRM model

**`sample()`**

Generates a batch of input / output pairs by

            1. sampling the internal `input_signal_generator`
            2. sampling the internal `auxiliary_input_generator`
            3. forwarding these inputs through the ring `using ring_forward()`

**`ring_forward( electric_input, aux_input ) → optical_output`**

Generates the optical output of the microring modulator that is driven by the electrical signal under the conditions defined by the auxiliary parameters, which are [ $V_\text{bias}$, $V_\text{pp}$, $\Delta \lambda$ ]

The electrical input and optical output signals are up/down sampled so that the ring itself is simuated at a high enough sampling rate in order to capture it's effects.



## `input_signal_generator`

This class is used to generate electrical driving signals that excite the MRM in such a way that it's dynamics can be captured from the input/output signals.

Three types of signals are generated: [ RRC, square pulses, random pulses ]

**`__init__( M_PAM, sps, N_symbols, N_RRC, N_square, N_random )`**

`M_PAM` is the modulation depth

`sps` is the oversampling rate

`N_symbols` is the length of each generate signal in symbols 

The `N_XX` define the number of signals generated for each type when `sample()` is called. Their sum defines the `batch_size`.

**`sample() → input_signal_batch`**

Generates a set of `batch_size` randomly sampled M-PAM symbol sequences, pulse shapes them according to `N_RRC`, `N_square`, `N_random`.

All signals stay in the range $[-1, 1]$.

``

## `auxiliary_input_generator`

Generates batches of auxiliary input parameters [ $V_\text{bias}$, $V_\text{pp}$, $\Delta \lambda$ ]

**`__init__( batch_size, V_pp_range, V_bias_range, d_lamda_nm_range )`**

The parameters ranges are handed over as lists of `[ value_min, value_max ]`

**`sample() → auxiliary_input_batch`**

Batches have shape `[ batch_size, 3 ]` where the order of aux inputs is [ $V_\text{bias}$, $V_\text{pp}$, $\Delta \lambda$ ]



#### ToDo

Implement sampling as latent hypercube sampling

## `surrogate_model_parent`

This parent class defines the functions and interfaces for fitting any type of black-box model to capture the `[ input_signal, aux_inputs ]` to `[ output_signal ]` mapping of the MRM.

**`__init__( *args )`**

To be implemented by the child classes.

Arguments heavily depend on the type of model used. Could for example be number of hidden layers and respective dimensions in the case of some neural network.

**`forward( input_signal, aux_inputs ) → output_signal`**

Predict the magnitude squared $|E_\text{out}|^2$ of the output optical signal, based on the electrical driving signal and the auxiliary parameters $V_\text{bias}$, $V_\text{pp}$ and $\Delta \lambda$

**`fit( data_loader, *optimization_args ) → train_losses`**

Implemented in the parent class.

Runs an optimization loop that uses **gradient descent** and the **Adam optimizer** to fit the respective model's parameters.

Called with a `data_loader` (see above) for sampling input/output triples.

The `optimization_args` can be learning rate, number of epochs etc.

Returns the training loss per epoch















# Micro Ring Modulator

*Based on the MRM simulation by Erwan Weckenmann and* 

*[1] the descriptive document, received from Erwan on 03.10.2025.*



+ ### Getting to know the MRM
    + Figures that I could recreate

![Image.png](Assets/Simulation.assets/Image.png)

![image.png](Assets/Simulation.assets/image%20(2).png)

    + MRM related terms I should understand
        - Optical modulation amplitude OMA
        - Detuning



In the MRM simulation, only the attenuation and refractive index are modulated by applying a voltage across the ring's PN junction. This voltage leads to carrier depletion which again leads to the modulation $\Delta \alpha$ and $\Delta n$. The coupling between the bus waveguide and the ring could also be used for modulation but is not considered here. 

The Soref-Bennett equations relate the change in refractive index and attenuation ($\Delta n$, $\Delta \alpha$) to the variation of carriers in the material, namely the electrons and holes ($\Delta N$ and $\Delta P$). To relate the applied voltage to refractive index and absorption, the PN junction can be simulated using a mode solver.

Erwan fits two polynomials to these functions, resulting in a compact way to relate the applied voltage to the modulation.

In the implementation, Erwan sets a limit on the number of round trips to be considered, $n_\text{max}$. First, two matrixes are created, one for the phase and one for the attenuations, of shape $n \times n_\text{max}$, where each row represents the last $n_\text{max}$ samples spaced by the round trip time $\tau_r$. 





Matlab functions

- `polyval` → Polynomial evaluation
- `interp1` → linear interpolation at specific query points



Matlab code from Erwan

- `sig_rsp` → resampled signal (voltage)





line 98: calculate n_eff( V(t) )
line 99: calculate a( V(t) )
line 192: calculate phi( V(t) ) 

### System May 2025 edition

I made some major changes to the end-to-end system. This is the current state:

1. The parent class `communication_system` generates one-hot encoded symbols and the corresponding symbol indexes.
2. These symbols are fed into the **TX-DSP** module which has to return the channel's signal at 2 sps.
3. The signal is upsampled to N sps and modulated in the case of multiple WDM channels.
4. The power of the entire signal (@N sps) is then set using an electro-optic modulator 
5. The optical signal is passed through the channel
6. The signal is downsampled to 2 sps using the ADC class. **No channel select filter is applied! The following receiver DSP has to implement a lowpass filter so that no other WDM channel is folded into the COI.**
7. The 2 sps signal is fed into the **RX-DSP**, which has to return the one-hot encoded symbol estimates at 1 sps.

I am not sure yet which loss function should be used for optimization. The candidates are `NLLLoss` and `CrossEntropyLoss`.

What also changed is the initialisation of the child class. Now, the first step is to initialize the parent class. The last step is to run the `install_TX_DSP` and `install_RX_DSP` methods from the parent class.
This way, the parent `__init__` does not have to be called twice anymore.



## Folder in my repository

+ **13 year two**
    + 2025-05 constellation shaping
    + 2025-05 spectrogram stuff
    + 2025-05 new system



## How do I calculate a meaningful loss between a received sample and a one-hot encoded target?

Consider for this explanation a PAM-4 constellation with the points $[-3, -1, 1, 3]$. 

Say we receive the sample $-1$. We calculate the difference $\text{diff}$ between the received sample and all the constellation points and get $[2, 0, -2, -4]$.

Next, we take a scalar $\text{base}$ between zero and one, say $0.1$ and calculate $\text{pow} = \text{base}^\text{abs(diff)}$. This can also be done for complex symbols. The result is a vector $\text{pow} = [0.01, 1, 0.01, 0.0001]$.

We see that the maximum value is only going to be exactly $1$, if the distance from $\text{sample}$ to one of the actual constellation points is exactly zero. The larger the elements of diff, the closer to zero the corresponding element of $\text{pow}$.

When using one-hot encoding at the output of, for example, a neural network in PyTorch, **the target tensor mus not be one-hot encoded**! Instead, we pass the **index** that needs to be $1$ to the loss function. This holds for `torch.nn.CrossEntropyLoss` as well as for `torch.nn.NLLLoss`.

`CrossEntropyLoss` actually first calculates `softmax` and then internally applies `NLLLoss` (negative log likelihood). If we use the mapping of received samples to one-hot encoded tensors that is described here, we do not need to apply `softmax` but can directly pass $\text{pow}$ to `NLLLoss`.

#### What does that mean for our components?

**`sample_to_one_hot_mapper`**

This device needs to take an `input` of shape `[N_batches, N_pol, batch_size]` and return the corresponding one-hot encoded `output` tensor of shape `[N_batches, N_pol, batch_size, M_QAM]`. It does so by calculating the difference to all the possible constellation points for each entry in `input` and then taking a scalar `base` to the power of `abs(diff)`.

**`one_hot_loss`**

Like all loss functions, it returns a scalar. The `input` has shape `[N_batches, N_pol, batch_size, M_QAM]` and the `target` has shape `[N_batches, N_pol, batch_size]`. The entries of `target` are integers from $[0, 1, …, M_\text{QAM}-1]$.

`torch.nn.NLLLoss` takes inputs of shape `[batch_size, N_classes]` and targets of shape `[batch_size]`. We have to flatten the first dimension in order to use the loss function.



Does the loss go to zero if the transmission is perfect? yes, it does







## Transmission scenarios

| **Description**         | **Link length** | **Format**         | **WDM x rate/pol** | **Fiber**          |
| ----------------------- | --------------- | ------------------ | ------------------ | ------------------ |
| **Stochastic DBP**      | 90x80 km        | Dual pol. 16-QAM   | 1 Ch. x 14 GBd     | α=0.2, D=16, γ=1.3 |
| **10x100km at 150 Gbd** | 10x100 km       | Dual pol. 16-QAM   | 3 Ch. x 150 GBd    | α=0.2, D=17, γ=1.3 |
| **4x100km at 150 GBd**  | 4x100 km        | Dual pol. 256-QAM  | 3 Ch. x 150 GBd    | α=0.2, D=17, γ=1.3 |
| **Single span 160 km**  | 1x160 km        | Single pol. 64-QAM | 3 Ch. x 32 GBd     | α=0.2, D=17, γ=1.3 |





## HPC

# Batch Jobs

#### This page explains how to set the number of GPUs needed and the RAM needed:

[Job workflow, or how to setup and monitor a job](https://www.hpc.dtu.dk/?page_id=4204)

#### Submitting, and checking job status:

[Managing jobs under LSF 10](https://www.hpc.dtu.dk/?page_id=1519)

#### Using GPUs:

[Using GPUs under LSF10](https://www.hpc.dtu.dk/?page_id=2759)

![image.png](Assets/Simulation.assets/image%20(3).png)





Summary:

HPC (High-Performance Computing) operates in a multi-user environment requiring management of workload resources through a Resource Manager (RM). The RM efficiently allocates resources based on current and expected loads, user needs, and predefined policies, meaning users submit job scripts rather than running applications directly. The RM optimizes resource usage by scheduling jobs across various nodes and cores in the cluster. IBM Spectrum LSF is the RM currently in use, though the guide offers general insights applicable to various RMs. To ensure fair access, resource limitations are enforced for each user and are continuously monitored and adjusted according to demand.



### Job scripts

The user is required to provide a job script (also called **batch file**) with the specification of:

- the resources requested, and the job constraints (i.e. for how much time you are reserving the resources)
- specific queue specification (more details later);
- all what is needed for a working execution-environment.

All these information must be written in a text file, following a simple syntax, that will be shown later.

Once you have this text file (the job script, let us call it [submit.sh](http://submit.sh)), you must **submit** it by typing in a terminal the command:

> $ bsub < submit.sh

Then you can check the status of your submission issuing the command

> $ bstat

More information about the commands can be found [here](http://www.hpc.dtu.dk/?page_id=1519).

You have to make sure that the executables are in the right place, that all the input files are specified, and that the output gets written where expected.

Let us assume that everything is set up properly, and that you would run your application from the command line as follows:

> myapplication.x < input.in > output.out



## **Example: a** ***not so basic*** **job script (****[Link](https://www.hpc.dtu.dk/?page_id=1416)****)**

A job script for submitting the same program to a queue, could look like that:

![image.png](Assets/Simulation.assets/image%20(4).png)

The lines that start with `#` are comments in the shell environment, and so the rest of the line is not executed.
Among these, the lines starting with `#BSUB` are interpreted by the RM as lines that contain options for the resource manager.
After the section with the options for the Resource Manager, you have to insert the command(s) for running your programs.

Von der login node auf GPU node:

- voltash    
- sxm2sh
- a100sh

1. login node anmelden
2. auf compute node einloggen
3. run 'module load cuda/12.4'
4. run 'nb_batch_job.sh'
5. Paste the link to the jupyter server into VS Code

ConnectNoVPN
NonlinearPS4dW1N



### Bash helpers

- List directories by size
`du -hs * | sort -hr`
- Empty pip cache
`python3 -m pip chache purge`

## Implementation notes (06.09.2024)

- What is the size of $\gamma$ ? →   $\gamma=1.3 1/(W \cdot km)$
- Since there are some issues with complex random normal distributions and the calculation of standard deviation in pytorch MPS backend, some adjustments have to be made once the issues are fixed.
    1. The noise generation in the nonlinear fiber channel distinguishes between the CPU and MPS case 
    2. The calculation of std in some components is currently handled seperately for real and imaginary part, this can be facilitated (concerns the components that scale signals to fit the constellation: QAM detector, scaler)
    3. The calculation of the $\omega$ tensor in the NL fiber channel forward function can be adapted to run completely on the chosen device once the fftfreq function is fixed



## About samples per symbol and the RRC-filter length (18.07.2024)

- 1 sample per symbol should be avoided completely
- A filter length of 2*symbol_length should also be avoided
- A good measure is SPS = either 4, 8, or 16 and L_filter = 8 or 16 symbol lenghts
- Complex signals:
    - in the baseband, we can represent complex signals. FIR filtering is applied separately to the in phase and the quadrature signals.

## Parameters

- 120 Gbaud
- 16 samples per symbol
- 4 spans of 100km
- 0.2 dB/km loss
- Impairments: 1. Nonlinearity, 2. Dispersion, 3. ASE noise from the amplifiers
- Find reference  V-curve for SER vs Pin



## References

- For the launch power vs. BER V-shaped curve:
    - Digital signal processing for fiber nonlinearities, Figure 2(a)

        (linear post-compensation for dispersion (LC), symmetric linear pre- and post-compensation for dispersion (LC-SEDC), and RRC-SEDC nonlinear pre-compensation)

- Parameters used in *Cartledge, Guiomar - Digital signal processing for fiber nonlinearities* for the simulation of a multi span NL fiber channel:

![Image.png](Assets/Simulation.assets/Image.png)





## Nonlinear Fiber

- Dispersion parameter $D_\lambda$ is usually given in [ps/(nm x km)].

    $\beta_2 = - \frac{\lambda^2 D_\lambda}{2\pi c_0}$

- Attenuation parameter $\alpha$ is given in [dB/km].
- OptiCommPy SSFM
    - $\lambda$ wird berechnet durch $\lambda = c_{km/s} / f_\text{c}$.

        und verwendet für die Berechnung von $\beta_2$

        $\beta_2$ wird **nur** verwendet um den linearen Operator zu berechnen, also für die Dispersion






