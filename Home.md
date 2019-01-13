Welcome to the biosysid wiki!

Here is the first draft for the design document of the toolbox : 

## Key features 
    - Parameter identifiability analysis 
    - Sensitivity analysis
    - Use time-series or distributional data or any combination 
    - Stochastic MCMC based identification
    - SBML import support
## Example
>>>
 import biosysid as bid
% Import a model to create a biosysid Model object
model1 = bid.import_sbml('sbml.xml')
% Supports SBML rate rules, initial assignments, and other SBML level 3 core features (packages not supported)
% (Optional) model = bid.import_bioscrape('bs.xml')
% (Optional) model = bid.import_ode(ode_function)
% Print out parameters (dict)
model.get_parameters()
% Print out species (dict)
model.get_species()
% Create biosysid data objects
data = import_timeseries('data.csv',time = 1, value = 2, {'Property1'='Value1','Property2'='Value2'})
% Plot experimental data
import matplotlib.pyplot as plt
plt.plot(data.get_time(),data.get_value())
% Initial simulation data
t_exp = data.get_time()
timepoints = np.linspace(t_exp()[0],t_exp()[-1],len(t_exp())
simtime, simdata = model.simulate_bioscrape(timepoints, 'stochastic')
plt.plot(simtime, simdata)
plt.show()
%Analysis
list_of_measurements = ['x','y'] %outputs being measured
list_of_timepoints = [t_exp, t_exp] % time range for which the output is measured
list_of_intervals = [5, 10] % time interval between each measurements above
initial_params = {'k1' = 5, 'k2' = 10} %optionally set initial guesses for parameters here
initial_species = {'A' = 500} % optionally set initial conditions for species
model.analysis_sens(list_of_measurements, list_of_timepoints, list_of_intervals, initial_params, initial_species)
% Returns parameters that are identifiable
params = model.analysis_ident(list_of_measurements, list_of_timepoints, list_of_intervals, initial_params, initial_species)
% Parameter identification
prior = {'k_c' = [1e-3, 1e3],'k1' = [1e-2, 1e5]}
fit_model, id_params = model.run_mcmc(params, prior, timepoints, nwalkers = 4 * len(params), nsteps = 50, plot_show = True)
% fit_model is biosysid model object with identified parameters substituted
% Write the fitted model to SBML/bioscrape
fit_model.export_sbml('sbml_fit.xml')
% Optionally, write a bioscrape file.
fit_model.export_bioscrape('bs_fit.xml')


## Classe structure:
### Model - 
#### Data Attributes - 
    - name - string representing the name of the model, usually borrowed directly from SBML model name (or id, if name is not available), for bioscrape imported models, a new name is allotted
    
#### Methods -
    - get_species
    - get_parameters
    - set_species
    - set_parameters
    
    - export
    - analysis
    - run_mcmc
    - simulate
