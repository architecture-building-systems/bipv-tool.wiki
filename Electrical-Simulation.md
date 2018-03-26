# Module Simulation
In a first step, module IV-curves are simulated for every module at every hour of the year. These module IV-curves are stored, so they do not have to be re-simulated when a sistem is re-evaluated with a new electrical module interconnection scheme.

## Installation
Next to standard python modules the PV Lib module developped [PV performance modeling colaborative](https://pvpmc.sandia.gov/applications/pv_lib-toolbox/pv_lib-toolbox-for-python/) needs to be installed. It is available on [git hub](https://github.com/pvlib/pvlib-python). The connection to PV lib python is used to import module data from the CEC database and to calculate i from v values of iv-curves. The tool presented here models shading on a high resolution level, while pv lib does not (MARCH 2018) inlcude detailed shading analyses.


## Preparation
Prepare the simulation by adding the required files into the __electrical_simulation/data__ folder. This includes:
* The result from the irradiance analysis __sen_dir.ill__
* An energy plus weather file where ambient temperatures are taken from __weather_at_location.epw__
* A module database file that includes the required modules. __CEC_Modules.csv__
* A lookup table for the given module. This increases calculation speed since cell-iv curves for given irradiance and temperature values are stored and do not need to be recalculated. The file can grow with every simulation process.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/electrical_simulation_data.png)

_Files in the data folder_


Further set all parameters in the code that are system specific:
* the number of cells per module, _n_cells_
* the number of bypass diodes per module, _bypass_diodes_
* the module name as given in the CEC database
* How many subcells per cell are considered, _number_of_subcells_
* which modules (from to) shall be simulated
* Further, check that the filename of the weatherfile and the lookup file are correct.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/electrical_simulation_code.PNG)

_Parameters that are directly set in the python code before running it._

## Run
Run the module simulation by running __electrical_simulation.py__. Due to the high resolution on cell or sub cell level, this part of the simulation is the most time consuming. (e.g. 75 modules ~half a day) The results are .pkl files for each module including IV-curves for every hour of the year. They are stored in the __results__ folder.

# System Simulation

## Preparation

## Run

## Results