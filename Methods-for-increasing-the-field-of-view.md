## Methods for increasing the field of view
A common approach to improve the performance of artificial neural networks is to increase the field of view for each neuron. This is often achieved by using convolutional layers in the network architecture. The field of view of a convolutional neuron is equal to the size of the used kernel, for example 3x3. While the field of view on the input data is always related to its kernel size, the field of view on the source data is extended by appending layers to the network. The increase in the field of view depends on the used method and is explained below.

### Consecutive Convolutions
![Consecutive Convolutions](https://github.com/mcFloskel/houseNet/blob/master/images/conv_conv.png)

||1st Layer -> Input|2nd Layer -> 1st Layer|2nd Layer -> Input|
|-|-|-|-|
|Field of View|3x3|3x3|5x5|

Performing two convolutions consecutively results in an increased field of view of the second convolutional layer on the input data. While the second layer has the same kernel size as the first layer, the second convolution is performed on activation maps, where each activation itself resulted from a convolution. Thus the second convolution collects also information from the surrounding data points of the first convolution.
 
### Pooling and Convolution
![Pooling and Convolution](https://github.com/mcFloskel/houseNet/blob/master/images/pool_conv.png)

||1st Layer -> Input|2nd Layer -> 1st Layer|2nd Layer -> Input|
|-|-|-|-|
|Field of View|2x2|3x3|6x6|

One reason for using a pooling layer in neural networks is to decrease the data resolution for following layers, which results in fewer number of weights for the succeeding layer. This allows to use an increased number of filter kernels in the following convolutional layer. However pooling also increases the the field of view for the following convolution due to the aggregation of data points inside the pooling layer.

### Convolution with Stride
![Convolution with Stride](https://github.com/mcFloskel/houseNet/blob/master/images/stride_conv.png)

||1st Layer -> Input|2nd Layer -> 1st Layer|2nd Layer -> Input|
|-|-|-|-|
|Field of View|3x3|3x3|7x7|

### Dilated Convolution
![Dilated Convolution](https://github.com/mcFloskel/houseNet/blob/master/images/dilation_conv.png)

||1st Layer -> Input|2nd Layer -> 1st Layer|2nd Layer -> Input|
|-|-|-|-|
|Field of View|5x5|3x3|7x7|