# Python package sbo
This package summarizes the functions to identify the model parameters of a marine ecosystem model using the surrogate-based optimization (SBO).

This package contains three subpackages:
- database:
  Consists of functions to store the configuation data and results of a parameter identification in a database and read them out again.
- plot:
  Consists of functions to plot the results of a parameter identification.
- sbo:
  Implementation of the surrogate-based optimization.


# Python scripts
The scripts are available in the directory `SurrogateBasedOptimization`:
* The script `SBO_Config.py` contains additional configurations for some parameter identification runs.
* The script `SBO_StartJob.py` starts the optimization runs using the configurations defined in the database and the file `SBO_Config.py`.
* The script `SBO_StartPlot.py` visualizes the parameter identification process.