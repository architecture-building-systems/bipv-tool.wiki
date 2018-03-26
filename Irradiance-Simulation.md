## Installation

* At first, install Daysim and the Daysim/Python interface. [[Daysim Installation Guide]]

* Then download and install the bipv-tools.


## Preparing Simulation

Prepare the Daysim input and output folder as well as the results folder for the angle of incidence corrected result.

In the input folder you should have the following:
* STL files of all context geometry that should be considered in the simulation
* __background_geometries.csv__ where all the context geometries are listed including a material type and material values. For information about Radiance materials check out the [radiance website](http://radsite.lbl.gov/radiance/refer/ray.html) or other documentation.
* __sen_dir.csv__ where all sensor points coordinates and their normal vectors are listed.
* An epw weatherfile of your choice --> make sure to change the filepath in __run_daysim_from_epw.py__ accordingly.
* __py2radiance_data__ folder


## Running Simulation

* Run __run_daysim_from_epw.py__ in the chosen configuration. 
* The results will be saved in the output folder. Look at the example to see what files you need to further use for the string layour optimization or the electrical simulation.


## Example

To get an explanation with an example, check out this: [[Irradiance Simulation Example]].


