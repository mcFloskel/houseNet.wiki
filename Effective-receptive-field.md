To better analyze the output of a neural network for a segmentation task it sometimes helps to look at the effective receptive field of a neuron in the output layer. A short (not mathematical) explanation how perceptive fields increase for different combinations of layer types can be found [here](https://github.com/mcFloskel/houseNet/wiki/Methods-for-increasing-the-field-of-view). However the described increase is only true if all weights in the convolutional layers would be 1. Due to different weights in a trained network the effective receptive field differs from the theoretical one. Therefore a mathematical calculation of the effective receptive field is needed. Below you can find a short explanation for the calculation. A more detailed explanation can be found in [1].

### Calculation
The effective receptive field is defined as the partial derivative of the center pixel of the output map with respect to the input map. This gets computed by using back-propagation that needs an initial error gradient and reasonable input data. The error gradient is set to 1 at the center and 0 for all other pixel. To get an effective receptive field which is specific to the training task, some samples from the data can be used as input images. The computation  of the partial derivative is then computed for all images and the effective receptive field is averaged over all runs.

### Comparison between different architectures
(work in progress)

### References
[1] Wenjie Luo, Yujia Li, Raquel Urtasun, Richard Zemel **Understanding the Effective Receptive Field in Deep Convolutional Neural Networks** ([arXiv](https://arxiv.org/abs/1701.04128))