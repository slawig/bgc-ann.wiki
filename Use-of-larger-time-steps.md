# Python package timesteps

This package `timesteps`summarizes the functions to reduce the computational effort of marine ecosystem models using larger time steps.

This package contains three subpackages:
- decreasingTimesteps:
  Containing the functions for the decreasing time steps algorithm that automatically reduces the time steps during the spin-up.
- stepSizeControl:
  Containing the functions for the step size control algorithm that estimates the local discretization error after a given number of model years and adapt accordingly the time step.
- timesteps:
  Containing functions to use larger time steps for the spin-up calculation.



# Python scripts

The scripts are available in the directory `TimestepsSimulation`.


## Simulations using larger time steps

We implemented, on the one hand, the use of larger time steps over the whole spin-up and, on the other hand, two algorithms that automatically adjust the time steps during the spin-up in order to use the time step always as large as possible.


### Decreasing time steps algorithm

Using the script `DecreasingTimestep.py`, the spin-up calculation applies the decreasing time step algorithm to compute a steady annual cycle. The script `DecreasingTimestep_Backup.py` creates a backup of the simulations or can be used to restore the simulations using the backup or remove simulations.


### Step size control algorithm

The script `StepSizeControl_Plot.py` provides different functions to visualize the results.


### Use of larger time steps

The script `Timesteps.py` can be used to start the simulations using larger time steps.



## Visualization of the results

### Functions for visulization
The scripts `DecreasingTimestep_Plot.py`, `StepSizeControl_Plot.py`, and `Timestep_Plot.py` provides different functions to visualize the results, respectively.


### Generate figures

The script `AutomaticTimestepAdjustment_Plot.py` generates from the data provided on [Zenodo](https://doi.org/10.5281/zenodo.5644003) the figures that are shown in the draft of the paper with the title "Automatic time step adjustment for shortening the runtime of the simulation of marine ecosystem models".

To run the script, both Python packages (`util` and `timesteps`) and the script folder are required. In order to produce maps the script uses [Basemap](https://matplotlib.org/basemap/).

Before executing the script, data must be downloaded from [Zenodo](https://doi.org/10.5281/zenodo.5644003) and global variables containing the paths to this data must be adjusted in the script. In addition, the environment variable `PYTHONPATH` must be contain the path of Python packages util and timesteps.
```
export PYTHONPATH=path/util:path/timesteps:$PYTHONPATH
```
where `path` stands for the path to the directory containing util and timesteps as subdirectories. From [Zenodo](https://doi.org/10.5281/zenodo.5644003) the database **DecreasingTimesteps_Database.db** and **StepControl_Database.db** as well as from [Zenodo](https://doi.org/10.5281/zenodo.5643706) the database **Timesteps_Database.db** must be downloaded.

In the script `AutomaticTimestepAdjustment_Plot.py` the four globale variables must be adjusted:
* `PATH_DECREASING_TIMESTEPS_DATABASE`: Must contain the path (including the filename) of the database **DecreasingTimesteps_Database.db**.
* `PATH_STEPSIZECONTROL_DATABASE`: Must contain the path (including the filename) of the database **StepControl_Database.db**.
* `PATH_TIMESTEPS_DATABASE`: Must contain the path (including the filename) of the database **Timesteps_Database.db**.
* `PATH_FIGURE`: Contains the path to an existing directory by saving the figures.

Finally, the script can be executed by
```
python3 AutomaticTimestepAdjustment_Plot.py
```