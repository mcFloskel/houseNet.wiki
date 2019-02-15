## Goal
The goal of this project was to analyse the usage of dilated convolutions in a neural network architecture. Due to limited hardware I only analysed one specific use case. The task was a binary segmentation of houses on satellite images. The results can only be interpreted for this task and and can not be generalized for other tasks.

## Dataset
The dataset from the crowdAI Mapping Challenge [1] was used for training and evaluation. The dataset contains the images and annotations for the full dataset and a small subset. Both parts contain a set for training and a set for validation. The small dataset consisting of 8366 training images and 1820 validation images was used for this evaluation. Originally the images have a resolution of 300x300x3. To achieve a shorter training/evaluation time the images were down-scaled to a resolution of 150x150x3.

## Architectures
The trained networks are:

1. To analyse the effect of dilated convolutions, a baseline architecture had to be chosen for comparison. Therefore I used a standard architecture for segmentation: the U-Net [2].
2. The U-Net has then been extended by Atrous Spatial Pyramid pooling (ASPP) which for example has been used in the DeepLab network architecture ([3], [4], [5]). The ASPP-block performs dilated convolution with different rates of dilation and then feeds the concatenated feature maps to a 1x1 convolution which produces the output. A block of this type was added to the lowest layer of the U-Net architecture.
3. A simple approach of the usage of the dilated convolution is the DNet architecture. This network consists of successive convolutions with strides or dilations to increase the perceptive field.
4. The last trained network is a residual network which has been build according to [6]. The architecture has been adapted for the segmentation task with skip connections like the U-Net.

All architectures have been adapted for the 150x150x3 images resolution. The number of filters was adjusted so that all networks have similar number of parameters.

## Training
All architecture have been trained in the same way. The training duration was 50 epochs with a batch size of 4 and a random shuffle after each epoch. The images were augmented with random horizontal/vertical flips and 90° rotations. The initial random seed for augmentation and shuffling was the same for all architectures so that each network was feed with the same input data.

## Results
The evaluation has been done by calculating different metrics and comparing them between network architectures. For this the small validation set without augmentation was used. The following metrics have been calculated: accuracy, mean intersection over union and average recall for different segment sizes.

### UNet ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/uNet3.py))
(Work in progress)

### UNet+ASPP ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/uNet_aspp.py))
(Work in progress)

### DNet ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/dNet.py))
(Work in progress)

### RNet ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/rNet.py))
(Work in progress)

## Conclusion
(Work in progress)

### References

[1] **crowdAI Mapping Challenge** ([link](https://www.crowdai.org/challenges/mapping-challenge))

[2] Olaf Ronneberger, Philipp Fischer, and Thomas Brox **U-Net: Convolutional Networks for Biomedical
Image Segmentation** ([arXiv](https://arxiv.org/abs/1505.04597v1))

[3] Liang-Chieh Chen, George Papandreou, Iasonas Kokkinos, Kevin Murphy, Alan L. Yuille **DeepLab: Semantic Image Segmentation with Deep Convolutional Nets, Atrous Convolution, and Fully Connected CRFs** ([arXiv](https://arxiv.org/abs/1606.00915))

[4] Liang-Chieh Chen, George Papandreou, Florian Schroff, Hartwig Adam **Rethinking Atrous Convolution for Semantic Image Segmentation** ([arXiv](https://arxiv.org/abs/1706.05587))

[5] Liang-Chieh Chen, Yukun Zhu, George Papandreou, Florian Schroff, Hartwig Adam **Encoder-Decoder with Atrous Separable Convolution for Semantic Image Segmentation** ([arXiv](https://arxiv.org/abs/1802.02611))

[6] Fisher Yu, Vladlen Koltun, Thomas Funkhouser **Dilated Residual Networks** ([pdf](http://openaccess.thecvf.com/content_cvpr_2017/papers/Yu_Dilated_Residual_Networks_CVPR_2017_paper.pdf))