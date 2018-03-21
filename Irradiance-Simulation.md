## Installation

* At first, install Daysim and the Daysim/Python interface. [[Daysim Installation Guide]]

* Then download and install the bipv-tools.


## Preparing Simulation

Prepare the Daysim input and output folder as well as the results folder for the angle of incidence corrected result.

In the input folder you should have the following:
* STL files of all context geometry that should be considered in the simulation
* _background_geometries.csv_ where all the context geometries are listed including a material type and material values. For information about Radiance materials check out the [radiance website](http://radsite.lbl.gov/radiance/refer/ray.html) or other documentation.
* _sen_dir.csv_ where all sensor points coordinates and their normal vectors are listed.
* An epw weatherfile of your choice --> make sure to change the filepath in _run_daysim_from_epw.py_ accordingly.
* _py2radiance_data_ folder


## Running Simulation

* Run _run_daysim_from_epw.py_ in the chosen configuration. 


## Example

To get an explanation with an example, check out this: [[Irradiance Simulation Example]].


