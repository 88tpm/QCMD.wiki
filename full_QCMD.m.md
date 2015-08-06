# full_QCMD.m
## What it does

Simulates the a full QCM-D response. You can select how long neat buffer runs through the cell, the length of time that the enzyme of modification solution is in the cell and then how long the cell is left in neat buffer once again. Many of the layers physical properties can be vairied, as can the effect of the enzyme/modifier on the bulk properties of the solution, the rate of dilution once the neat buffer is re added, the absorption constant between the enzyme/modifier and the sensor.

The function will then give you the numerical values for layer, bulk and sensor properites as an output and can be told to plot graphs for: dissipation vs frequency for a given harmonic; base frequency vs time; solution viscosity vs time; solution density vs time; layer shear vs time; layer viscosity vs time; layer coverage vs time; enzyme/modifier concentration vs time; layer density vs time; layer thickness vs time.

It will also produce a QCM-D simulated response of dissipation and frequency vs time for harmonics 1 to 13. There is also the option to normalise these responses (as most QCM-D software does).

### Launch text
[output]=full_QCMD(inputs,controls,graphs)
### Structures
"controls_QCMD.mat" & "graphs_QCMD.mat" & "inputs_QCMD.mat"
### Internal functions
voight_rel.m

This function calculated the frequency and dissipation response based upon the inputs given to it.

### Help text
    %   Simulates a full QCM-D response to changes in the viscoelastic properties 
    %   of a thin film and the solution surrounding it. It can simulate a full
    %   QCMD responce with protein adsorption steps and a buffer wash.
    %   © 2015 T.P. McNamara and C.F. Blanford
    % 
    % -------------------------------------------------------------------------
    %   >>Inputs<<
    % 
    % **************************Inputs structure*******************************
    %   .base_solvent -------> [density (kg m^-3),viscosity (Pa s)]
    %       buffer density and viscosity
    %   .modifier_conc ------> [concentration (kg m^?3) = (g l^-1)]
    %       concentration of enzyme solution
    %   .density_constant ---> [density constant]
    %       the ratio of how the enzyme concentration effects the density of
    %       the bulk solution
    %   .viscosity_constant > [Enzyme viscosity constant, Huggins constant]
    %       the ratio of how the enzyme concentration effects the viscosity of
    %       the bulk solution. The value of the Huggins constant
    % 
    % *************************Controls structure******************************
    %   .time ---------------> [T_start (s), T_end (s)]
    %       the range in time the simulation will run from T_start to T_end
    %   .time_step ----------> [T_step (s)]
    %       length of the timestep
    %   .basline_time -------> [baseline (s)]
    %       how long the initial basline runs for before any protein is added
    %   .slug_time ----------> [time (s), exponential decay constant (s)]
    %       the sensor was left in the enzyme solution for "time" seconds and
    %       whos concentration will decay exponentially with "decay constant"
    %       when the flow is switched back to neat buffer
    %   .coverage -----------> K_on constant [K_on]
    %       the fractional amount of proteins that will adhere to the surface
    %       of the sensor
    % 
    %   vary?: 1 or TRUE then the variable will take the fixed/static
    %   value, 0 or FALSE then value will be as an exponential decay
    % 
    %   .thickness ----------> layer thickness [vary? (Boolean),fixed value (m),coverage to thickness ratio]
    %   .viscosity ----------> layer viscosity [vary?,fixed value (Pa s)]
    %   .shear --------------> layer shear value [vary?,fixed value (Pa)]
    %   .density ------------> layer density [vary?,fixed density (kg m^-3)]
    % 
    % ******************************Graphs structure***************************
    % Set the variable to 1 or TRUE to display the graphs you want. The QCM-D 
    % frequency and dissipation response will be plotted automatically.
    %   .normalise -----> set to one or true will divide the resonance by its harmonic
    %   .D_vs_F -------------> [plot?, harmonic number]
    %       set plot? to 1 or TRUE to plot the graph
    %       Harmonic number: 1 = 1st harmonic, 2 = 3rd harmonic, etc.
    %   .f0
    %       plots the base frequency with time
    %   .sol_viscosity
    %       plots the solution viscosity with time 
    %   .sol_density
    %       plots the solution density with time
    %   .shear
    %       plots the film's shear value with time
    %   .viscosity
    %       plots the film's viscosity with time
    %   .coverage
    %       plots the coverage of the enzyme over the sensor with time
    %   .conc
    %       plots the concentration of enzyme in the bulk solution with time
    %   .density
    %       plots the film's density with time
    %   .thickness
    %       plots the film's thickness with time
    % -------------------------------------------------------------------------      
    %   <<Outputs>>
    % 
    % ******************************Output structure***************************
    %   .time
    %       time in seconds
    %   .sol_visc
    %       solution viscosity in SI units as a function of time
    %   .lay_visc
    %       layer viscosity in SI units as a function of time
    %   .sol_dens
    %       solution density in SI units as a function of time
    %   .lay_dens
    %       layer density in SI units as a function of time
    %   .lay_shear
    %       layer shear modulus in SI units as a function of time
    %   .lay_thick
    %       layer thickness in SI units as a function of time
    %   .cov
    %       fractional surface coverage as a function of time
    %   .conc
    %       concentration of the enzyme in the bulk solution in SI units as a function of time
    %   .f0
    %       base frequency of the crystal in Hz
    %   .frequency
    %       frequency response as a function of time in Hz for harmonics 1, 3, 5, 7, 9, 11 and 13
    %   .dissipation
    %       dissipation response as a function of time in ppm for harmonics 1, 3, 5, 7, 9, 11 and 13
    % -------------------------------------------------------------------------