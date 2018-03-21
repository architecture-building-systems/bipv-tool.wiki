Welcome to the Wiki of the bipv simulation tool. 

The tool consists of three subtools that are individually described here.

## Irradiance Simulation
The irradiance Simulation runs the Radiance based daylighting simulation framework Daysim and considers angle of incident dependent reflection losses on the module.

[[Irradiance Simulation]]

## Layout Optimization
The Layout Optimization optimizes the electrical string layout of the PV/BIPV system. A genetic algorithm is used for optimization.

[[Layout Optimization]]

## Electrical Simulation
The Electrical Simulation runs a high-resolution simulation of sub cells, cells, modules, strings and system and predicts energy yields for a complete year or chosen time frame. 

[[Electrical Simulation]]

## Pre- and Postprocessing
The simulations do not have a graphical user interface neither a nice visual presentation of the results. Pre- and Postprocessing of data is therefore required. For preprocessing Rhino/Grasshopper is a possible software package to use. Postprocessing and data visualisation can be done in Python, Excel, Rhino/Grasshopper or any other suitable software.