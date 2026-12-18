# SOA project 2 (Journal)

+ ## Notes
    - Use multiple fiber lengths, create independent datasets
    - Systematically track models during training
Make sure I can recreate them
    - Do EVERYTHING in 8sps, only downsample when necessary.
Also investigate how the different resampling methods compare (`torchaudio`, `components.resampler_down`)
That also makes later up-resampling unnecessary
    - Longer PRBS order
    - Make sure to account properly for the **inverting** electrical amplifier this time!
+ ## Deliverables
+ ## Preparation for experiment

    Workflows

    - Capture reference/training datasets
    - Save, load datasets
    - Train, store, load surrogate models
    - Use surrogates in system-simulation
    - Save optimized filter taps, constellation
+ ## Experiment
    + #### Goals
        - Capture reference dataset(s) for BER calculation
        - Capture dataset(s) for surrogate model training
        - Train the surrogate models
        - Use surrogates to predict system BER
        - Train system end-to-end, get optimised [ constellation, FIR weights ]
        - Simulate BER with optimised system
        - Verify results in experiment
    + #### Setup

        Make figure / find figure of the setup I used, add fiber

+ ## Paper structure
    + #### Introduction

        IM/DD very good for intra-datacenter, which big demand nowaday.

        End-to-end optimization corrects for all system impairments globally, rather than mapping  one equalizer to one impairment.

    + #### Short reach IM/DD links

        To make these links cheap, we use integrated photonic circuits. SOA very well suited for that. These nonlinear signal distortions break the ISI-freeness condition, so no theoretically optimum pulse shape is known.

        - State of the art: pulse shapes, equalisation, symbol rates … (?)
    + #### Surrogate modelling

        We create a surrogate model of an entire optical IM/DD link, including the semiconductor optical amplifier and optical fiber. We show that the simulated system accurately predicts the system performance (BER) across the operating regime (SOA input power, SOA injection current, optical fiber length, SNR).

        - Training signal engineering (excite all important dynamics)
        - Black-box vs. gray-box models
        - Assess the amount of training data that is needed
        - Does accurate waveform modelling translate to accurate BER (system performance) predictions?
        - How to model the noise? (AWGN only? Include ASE before the square law?)
        - How does the modelling accuracy depend on the operating condition? (e.g. more accurate for small/large injection current?)
        - Explain the different architectures that were used
    + #### E2E optimisation

        We use the surrogate model to perform E2E optimization of all controllable parameters in the system (constellation and TX+RX filter taps).

        Since no theoretical optimum pulse shape is known, we suggest that gradient descent efficiently discovers good solutions (which are better than static/state of the art pulse shapes). This approach does not require any additional hardware, compared to the state of the art.

        - Large batch size in order to have smoother gradients
        - Weight decay for regularisation.
    + #### Results

        Surrogate modelling

        - This is how the models compare in waveform prediction (measured in RMSE)
        - This is how the models compare in system performance prediction (measured in BER)

        E2E optimization

        - This is by how much the BER improved **in simulation** by using E2E
        - This is by how much the BER improved **in experiment** by using E2E
        - Filter lengths, reduced?

        Other

        - Inference time, training time comparison for all different models used
            - Can we enable shorter filter lengths?





### Open questions

- What could prevent us from applying this method on links that are already installed?
And can we adapt the method to make this possible?
- Does it make sense to use one pulse shape per PAM level?


