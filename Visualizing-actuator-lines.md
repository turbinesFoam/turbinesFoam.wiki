### Steps to Visualize Actuator Line

Visualization of the actuator lines can be performed with [ParaView](http://www.paraview.org/), and allow the actuator line element data (e.g. velocity, forces, position) to be post-processed.  There are several steps in order to load the actuator line VTK and also sync this with the CFD simulation:

1. Convert the CFDs simulation data to VTK format with the `foamToVTK` utility.  This is achieved in serial with the command `foamToVTK`, and `mpirun -np <number of processors> foamToVTK -parallel` for parallel simulations.  This utility will convert all of your written `vol*Field` data to VTK format and place them in a folder called VTK in your case directory
2. Start ParaView with the command `paraview` from the command line.  Select file>open in order to load the VTK data.
3. Load the CFD data that has been converted and placed inside the VTK folder in the case directory.  There are several sub-folders, but only the top level VTK sequence needs to be loaded.  The VTK data for a particular time sequence will be in multiple files with the same prepended name and an integer sequence followed by the .vtk file type.  Selecting all files with the same prepended name will load the entire time or iteration sequence.
4. Load the actuator line VTK data that has been created and saved in the postProcessing/actuatorLine/<time>/VTK folder much line step 3.     
5. To improve visualization of the actuator lines, you can apply the tube filter and adjust the visualization characteristics e.g. radius.  If a tube filter is applied, the original actuator line data is grayed out and the tube will be used for visualization and data analysis.
6. The actuator line data can be selected from the top toolbar, much like the fluid VTK data.

### Notes on Visualization

* The ASCII VTK file format does not know about time so we must sequence the data in order to match the actuator line positions with the CFD data.

* At present, only the velocity, force, and position data can be visualized. 