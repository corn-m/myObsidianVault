# FIRs in end-to-end optimization

Started with [08/07/2025 Supervisor Meeting](../Meeting%20Notes.md#08072025-supervisor-meeting).

### Goal

Determine what the implications of end-to-end optimization on FIR filters are in a communication system. The system employs freq. domain chromatic dispersion compensation. We investigate the necessary length of the FIR filters for varying channel spacing/guard band configurations.



### Measurable result

Either Q-factor or mutual information, plotted as a heatmap on a grid with the axis showing channel spacing and filter length respectively.



### Simulation

Vary the **FIR lengths** in the range from 20 to 50 symbol lengths
Vary the **channel spacing** in the range of 150 to 250 GHz **(?)**

The code is located in `13 year two/2025-07 FIR E2E investigation`.

The process goes as follows:

    1. In the notebook, a nested loop runs and sweeps both `channel_spacing` as well as `N_filter_taps_symbols`.
    2. From within jupyter notebook, I start one job for each grid-point using `os` to submit the job in bash. The `submit.sh` script is called with the command line arguments `[channel spacing, N_taps, N_average]`. This script requests the GPU, activates the environment etc. Then it calls the python script `script_FIR.py`, passing on the command line arguments.
    3. The python script does `N_average` runs. In each run, a model is initialized with RRC-FIR filters. Optimization 1 finds the best parameters for the RX-FFE. The model parameters, optimization losses and the SER are saved to disk.
    4. The model from before is then optimized again, this time including the FIR filter coefficients. Again, the model parameters, optimization losses and the SER are saved to disk.
    5. One file is generated for every grid-point and model (RRC, FIR)
