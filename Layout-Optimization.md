## Installation
Next to standard python modules, the string optimisation code requires the [deap evolutionary computation framework](https://deap.readthedocs.io/en/master/).

## Optimization
* Prepare the input files in the __data__ folder. This includes a file with irradiance results __sen_dir.ill__ which is an output of the irradiance simulation and a sensor point list __sen_dir.csv__ that was previously already an input for the irradiance simulation.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/input_optimization.png)

* Open __genetic_optimisation.py__ and set the parameters according to your problem.
  * Choose a maximum number of strings that you want to allow, the programm will equally distribute the modules. If, for example, you have a total of 75 modules and you choose ten strings, you will have 5 strings of length 7 and 5 of length 8.
  * Set module_area, sensor_points_per_module, the module efficiency, module_mpp_voltage and the number_of_modules according to your bipv system and module type.
  * Choose a time frame, when you want to run your optimization.
  * Choose a specific resistivity and a cross section for your cables for the calculation of DC losses
  * Ultimately, choose the GA parameters that include the crossover probability (cxpb), mutation probability (mutpb), the numbers of generations that should be run and a population size. Note that these parameters can be case specific, include a sensitivity analysis of them in your analysis.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/layout_optimization_parameters.png)

* Run __genetic_optimisation.py__

## Results
* The performance evolution of the genetic optimization will be plotted as well as saved in a csv file in the data folder.
* The most optimized solution will be printed in the console at the end of the script. All module numbers in one sublist /subarray are connected in one string.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/output_history.png | width = 100)

_History of evolution for an example case._

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/output_configuration.PNG)

_After the last generation has evolved, the most optimal solution will be displayed._



