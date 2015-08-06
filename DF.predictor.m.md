# DF.predictor.m
## What it does
Simulates the a full QCM-D response. You can select how long neat buffer runs through the cell, the length of time that the enzyme of modification solution is in the cell and then how long the cell is left in neat buffer once again. Many of the layers physical properties can be vairied, as can the effect of the enzyme/modifier on the bulk properties of the solution, the rate of dilution once the neat buffer is re added, the absorption constant between the enzyme/modifier and the sensor.

The function will then give you the numerical values for layer, bulk and sensor properites as an output and can be told to plot graphs for: dissipation vs frequency for a given harmonic; base frequency vs time; solution viscosity vs time; solution density vs time; layer shear vs time; layer viscosity vs time; layer coverage vs time; enzyme/modifier concentration vs time; layer density vs time; layer thickness vs time.

It will also produce a QCM-D simulated response of dissipation and frequency vs time for harmonics 1 to 13. There is also the option to normalise these responses (as most QCM-D software does).

### Launch text
DF_predictor(controls,graphs)
### Structures
"controls_QCMD.mat" & "graphs_QCMD.mat" & "inputs_QCMD.mat"
### Internal functions
voight_rel.m

This function calculated the frequency and dissipation response based upon the inputs given to it.

### Help text
    %   This function simulates a dissipation vs. frequency plot from 
    %   exponential changes in shear, viscosity, thickness and density, each
    %   with independent time constants.
    %   © 2015 T.P. McNamara and C.F. Blanford
    % 
    % -------------------------------------------------------------------------
    %   >>Inputs<<
    % 
    % *************************Controls structure******************************
    % 
    %   .time -----------> [T_start (s), T_end (s)]
    %       the range in time the simulation will run from T_start to T_end
    %   .time_step -----> [T_step (s)]
    %       length of the timestep
    %   .solution ---------> [density (kg m^-3),viscosity (Pa s)]
    %       properties of the solution
    %   .f0 ---------------> [frequency (Hz)]
    %       base frequency of the crystal
    %   .run_thickness ----> BOOLEAN
    %       set to 1 or TRUE to vary thickness
    %   .run_viscosity ----> BOOLEAN
    %       set to 1 or TRUE to vary viscosity
    %   .run_density ------> BOOLEAN
    %       set to 1 or TRUE to vary density
    %   .run_shear --------> BOOLEAN
    %       set to 1 or TRUE to vary shear
    %   .run-all ----------> BOOLEAN
    %       set to 1 or TRUE to run all combinations of increasing and
    %       decreasing for the two selected variables to film parameters.
    %       This will run all 9 simulations and plot a graph of the summary
    %       plot of the D vs F plots.
    %   .thickness --------> [1 x 5 vector] see below
    %   .density ----------> [1 x 5 vector] see below
    %   .viscosity --------> [1 x 5 vector] see below
    %   .shear ------------> [1 x 5 vector] see below
    %       Direction of change     -1 for decrease, 1 for increase, 0 for constant
    %       Lowest value            Final value of the variable (in SI units) if it's decreasing
    %       Middle value            Starting value of the variable (in SI units)
    %       Highest value           Final value of the variable (in SI units) if it's increasing
    %       Time constant           Time constant of exponential change in seconds
    %
    %       For example, controls.shear = [-1,3e4,1e5,3e5,120] will decrease
    %       the shear modulus from 1e5 Pa to 3e4 Pa with a time constant of 120
    %       s. The fourth position is ignored unless controls.run-all = TRUE.
    % 
    % ******************************Graphs structure***************************
    % 1 or true next to the graphs you want, the QCDM frequency and dissipation
    % plot will be plotted automatically
    %   .normalise -----> BOOLEAN
    %       set to one or true will divide the resonance by its harmonic number
    %   .D_vs_F --------> [plot?, harmonic number]
    %       set plot? to 1 or TRUE to plot the graph.
    %       set harmonic number 1 for 1st harmonic, 2 for 3rd harmonic, etc.
    %   .thickness
    %       plots the film's thickness with time
    %   .density
    %       plots the film's density with time
    %   .viscosity
    %       plots the film's viscosity with time
    %   .shear
    %       plots the film's shear modulus with time
    %   .all_harmonics
    %       1 or TRUE will plot D_vs_F for all odd harmonics from 1 to 13
    %       inclusive
    % -------------------------------------------------------------------------