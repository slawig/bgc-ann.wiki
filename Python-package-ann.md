This package summarizes the functions to approximation a marine ecosystem model by means of an artificial neural network (ANN) and, thus, to reduce the computational effort using this approximations as initial concentrations for a spin-up calculation.

This package contains four subpackages:
* **network**: Contains basic functions for using neural networks and the SET algorithm.
* **database**: Consists of functions to store the results of the approximation in a database and read them out again.
* **evaluation**: Summary of functions to calculate the approximations using the prediction of an ANN.
* **geneticAlgorithm**: Contains functions to train an ANN using a genetic algorithm.