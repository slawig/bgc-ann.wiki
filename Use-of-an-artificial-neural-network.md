# Python package ann

This package `ann` summarizes the functions to approximation a marine ecosystem model by means of an artificial neural network (ANN) and, thus, to reduce the computational effort using this approximations as initial concentrations for a spin-up calculation.

This package contains four subpackages:
* **network**: Contains basic functions for using neural networks and the SET algorithm.
* **database**: Consists of functions to store the results of the approximation in a database and read them out again.
* **evaluation**: Summary of functions to calculate the approximations using the prediction of an ANN.
* **geneticAlgorithm**: Contains functions to train an ANN using a genetic algorithm.

# Python scripts

The scripts are available in the directory `ArtificialNeuralNetwork`. There are three groups of scripts:

##  Creation and training of ANNs
The script `ANN_CreateNeuralNetwork.py` can be used to start the creation and training of new ANNs. For this purpose, the configuration of the ANN is read from the configuration file `ANN_Config_FCN.py` (for a fully connected network) or `ANN_Config_SET.py` (using the SET algorithm).

## Evaluation of the approximation using an ANN
- The script `ANN_Evaluation.py` starts the evaluation of the approximation of a steady annual cycle by an ANN. For this purpose, the script `ANN_EvaluationJob.py` is called for each parameter vector of the test data to compute different approximations using the prediction of the ANN.
- The script `ANN_InsertDatabase.py` writes the evaluation results into a database.

## Visualization of the results

### Functions for visulization
The script `ANN_Plotfunction.py` provides different functions to visualize the results.

### Generate figures
The script `Plots_ANN_Paper.py` generates from the data provided on [Zenodo](https://doi.org/10.5281/zenodo.4058319) the figures that are shown in the draft of the paper with the title "Approximation of a marine ecosystem model by artificial neural networks designed using a genetic algorithm". 

To run the script, both Python packages (util and ann) and the script folder are required. In order to produce maps the script uses [Basemap](https://matplotlib.org/basemap/).

Before executing the script, data must be downloaded from [Zenodo](https://doi.org/10.5281/zenodo.4058319) and global vairables containing the paths to this data must be adjusted in the script. In addition, the environment variable `PYTHONPATH` must be contain the path of Python packages util and ann
```
export PYTHONPATH=path/util:path/ann:$PYTHONPATH
```
where `path` stands for the path to the directory containing util and ann as subdirectories. From [Zenodo](https://doi.org/10.5281/zenodo.4058319) the database **ANN_Database.db** and the two archives **Reference-Results.zip** and **ANN-Results.zip** must be downloaded.

In the script `Plots_ANN_Paper.py` the four globale variables must be adjusted:
- `PATH_DATABASE`: Must contain the path (including the filename) of the database **ANN_Database.db**.
- `PATH_ANN_RESULTS`: Must contain the path of the unzipped directory **ANN-Results.zip**.
- `PATH_REFERENCE_RESULTS`: Must contain the path of the unzipped directory **Reference-Results.zip**.
- `PATH_FIGURE`: Contains the path to a existing directory by saving the figures.

Finally, the script can be executed by
```
python3 Plots_ANN_Paper.py
```