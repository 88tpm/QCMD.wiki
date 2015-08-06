# adlayer_change.m

## What it does
Simulates the QCM-D response to changes in the viscoelastic properties of a thin film and the solution surrounding it. It models an already absorbed layer on the surface of the sensor who's properties can change exponentially from an initial to final value for: layer density; layer viscosity; layer thickness; layer shear value; solution density and solution viscosity. The function will then give you the numerical values for these as an output and can be told to plot graphs for: dissipation vs frequency for a given harmonic; dissipation vs frequency vs time for a given harmonic, (this graph can be displayed as a '3D wall view'); base frequency vs time; solution viscosity vs time; solution density vs time; layer shear vs time; layer viscosity vs time; layer density vs time; layer thickness vs time.

It will also produce a QCM-D simulated response of dissipation and frequency vs time for harmonics 1 to 13. There is also the option to normalise these responses (as most QCM-D software does).

### Launch text
[output]=adlayer_change(controls,graphs)
### Structures
"controls_adlayer.mat" & "graphs_adlayer.mat"

### Internal functions
voight_rel.m

This function calculated the frequency and dissipation response based upon the inputs given to it.

plot_3D.m

This creates a standard cube plot for the frequency vs dissipation vs time plot.

go_3D.m

This renders the last graph plotted into a '3D wall view' graph with controls for optimizing the 3D effect. This is needed to fully visualize the frequency vs dissipation vs time plot.

### Help text
    %   Simulates the QCM-D response to changes in the viscoelastic properties 
    %   of a thin film and the solution surrounding it. When run it will print
    %   a text summary to the main console about what is being modelled.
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
    %       length of the timestep in seconds
    %   .thickness -----> [final thuickness (m),initial thickness (m), decay constant (s)]
    %       layer thickness from initial thickness to final thickness with an
    %       exponential decay of decay constant.
    %   .sol_visc ------> [final viscosity (Pa s),initial viscosity (Pa s), decay constant (s)]
    %       solution viscosity from initial viscosity to final viscosity with an
    %       exponential decay of decay constant
    %   .sol_dens ------> [final density (kg m^-3),initial density (kg m^-3), decay constant (s)]
    %       solution density from initial density to final density with an
    %       exponential decay of decay constant
    %   .density -------> [initial density of the layer (kg m^-3), time constant (s)]
    %       layer density with an initial density and the exponential time
    %       constant with which it changes
    %   .DPI_density ---> [start (kg m^-3), finish (kg m^-3)]
    %       initial and final densities of the layer density from DPI measurments.
    %       The code takes the inital density of the layer from
    %       controls.density and calculates the final density based on the
    %       fractional increase in the DPI start and end densities. For
    %       example, if .density = [1000, 100] and .DPI_density = [2, 4] then the initial
    %       density of the layer would be 1000 the final would be 2000 and the
    %       exponential constant would be 100
    %   .viscosity -----> [final viscosity (Pa s),initial viscosity (Pa s), decay constant (s)]
    %       viscosity of the layer from initial viscosity to final viscosity with an
    %       exponential decay of decay constant
    %   .shear ---------> [final shear (Pa),initial shear (Pa), decay constant (s)]
    %       shear value of the layer from initial shear to final shear with an
    %       exponential decay of decay constant
    %   .f0 ------------> / Hz
    %       fundamental resonance frequency of the crystal
    %   .conserve_mass -> BOOLEAN
    %       set to 1 or TRUE to conserve mass, in this case only the initial 
    %       .thickness value will be used and the thickness will then vary
    %       according to the film density to keep the mass on the surface constant.
    %       Set to 0 or FALSE to take the manual .thickness values, this
    %       means that density and thickness of the layer will independantly
    %       vary so the mass on the surface will not be conserved
    % 
    % ******************************Graphs structure***************************
    % Set the variable to 1 or TRUE to display the graphs you want. The QCM-D 
    % frequency and dissipation response will be plotted automatically.
    %   .normalise -----> set to one or true will divide the resonance by its harmonic
    %   .D_vs_F -------------> [plot?, harmonic number]
    %       set plot? to 1 or TRUE to plot the graph
    %       Harmonic number: 1 = 1st harmonic, 2 = 3rd harmonic, etc.
    %   .D_F_T --------> [plot?, 3D?]
    %       D vs F vs time plot. Set plot to one to plot the graph
    %       and 3D to one if you want it in 3D wall view. Red is frequency,
    %       blue is dissipation and purple is time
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
    %   .density
    %       plots the film's density with time
    %   .thickness
    %       plots the film's thickness with time
    %       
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