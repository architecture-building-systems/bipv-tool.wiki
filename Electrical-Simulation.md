# Module Simulation
In a first step, module IV-curves are simulated for every module at every hour of the year. These module IV-curves are stored, so they do not have to be re-simulated when a sistem is re-evaluated with a new electrical module interconnection scheme.

## Installation
Next to standard python modules the PV Lib module developped [PV performance modeling colaborative](https://pvpmc.sandia.gov/applications/pv_lib-toolbox/pv_lib-toolbox-for-python/) needs to be installed. It is available on [git hub](https://github.com/pvlib/pvlib-python). The connection to PV lib python is used to import module data from the CEC database and to calculate i from v values of iv-curves. The tool presented here models shading on a high resolution level, while pv lib does not (MARCH 2018) inlcude detailed shading analyses.


## Preparation
Prepare the simulation by adding the required files into the __electrical_simulation/data__ folder. This includes:
* The result from the irradiance analysis __sen_dir.ill__
* An energy plus weather file where ambient temperatures are taken from __weather_at_location.epw__
* A module database file that includes the required modules. __CEC_Modules.csv__

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/electrical_simulation_data.png)

_Files in the data folder_


Further set all parameters in the code that are system specific:
**Module Parameters:**
* the number of bypass diodes that each module has. Set it to 1 if the cells cannot be bypassed, but the complete module can.
* the module name as given in the CEC database
* How many subcells per cell are considered, _number_of_subcells_
* The cell_breakdown_voltage. This information is sometimes hard to find. Assumptions based on literature can make sense.

**Simulation Parameters:**
* which modules (from to) shall be simulated 
* _analysis_resolution_module_, this parameter sets initial voltage steps at which the module_iv curve is analyzed. Cell IV curves will have a higher resolution by a factor of the number of cells per module. (E.g. set _analysis_resolution_module_ to 0.2V having a module with 20 cells, cell IV curves will be simulated with 0.01V steps)
* _interpolation_resolution_module_, 
* _interpolation_resolution_submodules_,
* _final_module_iv_resolution_, this value represents a minimal distance between that points of the final IV curve need to have in current and voltage. A higher value will save space and speed up later calculations.
* _round_irradiance_to_ten_, by setting this parameter to True, the irradiance values are rounded to the nearest ten. This saves memory space and massively speeds up the simulation because the lookup table is smaller.

**Filepaths:**
* You do not need to change filepaths except for the weatherfile
* Choose the name of your respective weatherfile.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/electrical_simulation_code.PNG)


## Run
Run the module simulation by running __electrical_simulation.py__. Due to the high resolution on cell or sub cell level, this part of the simulation is the most time consuming. (e.g. 75 modules ~half a day) The results are .pkl files for each module including IV-curves for every hour of the year. They are stored in the __results__ folder.

# System Simulation

## Preparation
Open __modules2array.py__ and set the following parameters:
* _string_arrangement_, a list of sublists where each sublist represents the modules connected in one string
* _connected_strings_, in case you simulate series parallel, sublists represent the strings connected in parallel
* _cable_lengths_, represent the dc cable length of each string
* _parallel_cable_lengths_, represents the cable lengths between the parallel connections and the inverter
* _cable_cross_section_, represents the cable cross section area used in the strings
* _dc_main_cable_cross_section_, represents the cable area between the parallel connections and the inverter
--> Use one of the options _string_inverter_with_dc_losses()_ , _series_parallel_with_dc_losses()_ and _module_inverter()_ and comment out the others.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/module2array.png)


## Run
After the simulation is prepared, run __modules2array.py__. If you have already run it before and you only want to change cabling lengths, cross sections or the time frame, then set _recalculate=False_ in the functions this will make the simulation faster because the string IV-curves of the previous simulation are used.

## Results
The results are on the one hand IV-curve files stored for every string and the total system as well as a yield value and a value for DC losses. **DC yield = yield value - DC losses**. Inverter losses can be added in the post-processing of the output.