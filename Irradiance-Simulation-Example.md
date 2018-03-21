This example will guide you step by step through the irradiance simulation. The geometry files of your context geometry as well as the sensor points are generated beforehand. One possibility to do this is with Rhino/Grasshopper.

# Simulation Preparation


* Open __project_folder\input__ where you can see all the files that must be provided for the simulation:
* * An EPW weather file
* * __sen_dir.csv__ which is a list of all sensor points and their normal vectors
* * __background_geometries.csv__ where the optical properties of the geometries are determined
* * __geometry.stl__ files with all the geometries you want in your simulation.
* * you do not need to change anything in the __base.rad__ file or in the __py2radiance_data__ folder

![](https://github.com/architecture-building-systems/bipv-tool/blob/master/wiki_files/Irradiance_setup.png)



# Running the simulation
