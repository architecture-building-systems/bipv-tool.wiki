This example will guide you step by step through the irradiance simulation. The geometry files of your context geometry as well as the sensor points are generated beforehand. One possibility to do this is with Rhino/Grasshopper.

## Simulation Preparation


* Open __project_folder\input__ where you can see all the files that must be provided for the simulation:
* * An EPW weather file
* * __sen_dir.csv__ which is a list of all sensor points and their normal vectors
* * __background_geometries.csv__ where the optical properties of the geometries are determined
* * __geometry.stl__ files with all the geometries you want in your simulation.
* * you do not need to change anything in the __base.rad__ file or in the __py2radiance_data__ folder

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/Irradiance_setup.png)
_The main parameters to change in the __background_geometries.csv__ file are the RGB values, specularity and roughness. For more details on materials please check out the Radiance documentation._

* Open __run_daysim_from_epw__ to adjust parameters:
* * Enter the filename of your weatherfile
* * Set your location and the meridian of your time zone. (This is the longitude for which standard time matches solar time and can be found for example [here](http://www.english-online.at/geography/longitude-latitude/longitude-latitude-time-zones.htm).
* * The ground albedo value
* * a_r, the martin/ruiz parameter for angle of incidence dependent reflections from the PV module's surface.

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/irradiance_code.png)

## Running the simulation

* Run __run_daysim_from_epw.py__, according to the project size, it will take a significant amount of time. If the memory should come to its limits, reduce the number of sensor points and simulate it in two runs.
* The __direct_project_folder__ is automatically adapted to the __project_folder__ when the simulation runs.

## Output
The main output, which is a file with an irradiance value for each hour of the year for each sensor point can be found in __project_folder/results__
The individual output files from the daysim simulation can be found in __project_folder/output/sen_dir/res/sen_dir.ill__ or __direct_project_folder/output/sen_dir/res/sen_dir.ill__.
Depending on your further analysis, copy the required output (aoi_corrected, not_corrected, direct_only) into the input folders of the [[Layout optimization]] or the [[Electrical simulation]].


