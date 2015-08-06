# DF.predictor.m
## What it does
This calculates detailed frequency vs dissipation plots based upon changes in the layer and bulk solution properties. These change with an exponential dependence. The layers: thickness; density; viscosity and shear values can be varied as can the time and time step of the experiment. The aim of this code is to provide plots that you can directly compare with real data and work out if your layer is loosing mass, undergoing densification etc.

It can plot graphs for: dissipation vs frequency for a given harmonic; dissipation vs frequency for all harmonics;  a 3 by three dissipation vs frequency for a given harmonic with the two variables occupying the super x and y axis (using the code this plot will make more sense); the previous plot for all harmonics; layer shear vs time; layer viscosity vs time; layer density vs time; layer thickness vs time. There is also the option to normalise the frequency and dissipation responses (as most QCM-D software does).

### Launch text
DF_predictor(controls,graphs)
### Structures
"controls_DvsF.mat" & "graphs_DvsF.mat"
### Internal functions
voight_rel.m

This function calculated the frequency and dissipation response based upon the inputs given to it.

macro_DF_predictor.m

This function loops through the 9 combinations of the two variables and calls up DF_predictor_slaved to calculate them. It then stores these calculates all of the correct labels and passes them onto DvsF_threebythree.m

DF_predictor_slaved.m
This loops through the harmonics and calls up the voight_rel.m function to calculate the frequency and dissipation  values. It has been modified to work for macro_DF_predictor.m

DF_predictor_core.m

This loops through the harmonics and calls up the voight_rel.m function to calculate the frequency and dissipation  values. This function is called if only one 'set' of changes are under investigation i.e. controls.run_all is 0 or FALSE.

DvsF_2D.m

Simple bit of code to plot the frequency and dissipation plots for a single harmonic

DvsF_2D_all.m

Simple bit of code to plot the frequency and dissipation plots for all harmonics

DvsF_threebythree.m

This plots the graph with 9 sub-graphs and legends to give the overview of the frequency vs dissipation changes for all combinations of two variables.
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