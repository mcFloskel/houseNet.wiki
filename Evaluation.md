## Goal
The goal of this project was to analyse the usage of dilated convolutions in a neural network architecture. Due to limited hardware I only analysed one specific use case. The task was binary segmentation of houses on satellite images. The results can only be interpreted for this task and can not be generalized to other tasks.

## Dataset
The dataset from the crowdAI Mapping Challenge [1] was used for training and evaluation. The dataset contains the images and annotations for the full dataset and a small subset. Both parts contain a set for training and a set for validation. The small dataset consisting of 8366 training images and 1820 validation images was used for this evaluation. Originally the images have a resolution of 300x300x3. To achieve a shorter training/evaluation time the images were down-scaled to a resolution of 150x150x3.

## Architectures
Four different networks architectures were trained:

1. To analyse the effect of dilated convolutions, a baseline architecture had to be chosen for comparison. Therefore I used a standard architecture for segmentation: the U-Net [2].
2. The U-Net has then been extended by Atrous Spatial Pyramid Pooling (ASPP) which for example has been used in the DeepLab network architecture ([3], [4], [5]). The ASPP-block performs dilated convolution with different rates of dilation and then feeds the concatenated feature maps to a 1x1 convolution which produces the output. A block of this type was added to the lowest layer of the U-Net architecture.
3. A simple approach of the usage of the dilated convolution is the DNet architecture. This network consists of successive convolutions with strides or dilations to increase the perceptive field.
4. The last trained network is a residual network which has been build according to [6]. The architecture has been adapted for the segmentation task with skip connections like the U-Net.

All architectures have been adapted for the 150x150x3 images resolution. The number of filters was adjusted so that all networks have similar number of parameters.

## Training
All architecture have been trained in the same way. The training duration was 50 epochs with a batch size of 4 and a random shuffle after each epoch. The images were augmented with random horizontal/vertical flips and 90° rotations. The initial random seed for augmentation and shuffling was the same for all architectures so that each network was feed with the same input data.

## Results
The evaluation has been done by calculating different metrics and comparing them between network architectures. For this the small validation set without augmentation was used. The following metrics have been calculated: accuracy, mean intersection over union and average recall for different segment sizes. All scores can be found [here](https://github.com/mcFloskel/houseNet/wiki/Metrics).

### UNet ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/uNet3.py))
The UNet architecture has the best performance from all trained architectures. It achieves a MIuU score of 0.87 and an average recall of 0.51 on the validation set. While the average recall for houses of small sizes is only 0.23, it is 0.72 for large houses. This shows that the network architecture has a big field of view and lacks the ability to segment small objects. The effective perceptive field ([link](https://github.com/mcFloskel/houseNet/wiki/Effective-receptive-field)) makes it more clear, because it is bigger than the ERF's of the DNet and RNet architectures.

### UNet+ASPP ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/uNet_aspp.py))
Adding an ASPP block to the UNet architecture did not increase the performance in comparison to the standard UNet. Both MIoU with 0.86 and average recall with 0.505 are a little bit lower. This may result from the fact, that only one training session was performed. However the average recall for large segments is only 0.668 which may result from its ERF which is more sparse than the ERF from the UNet.

### DNet ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/dNet.py))
The DNet architecture was designed to test if a simple convolutional network with dilated convolution can achieve a good performance in comparison with other architectures for this task. Thus the network does not contain residual blocks or any skip connections like the UNet. The network achieved the worst MIoU of all trained network with a score of 0.84. However the average recall of 0.49 is slightly better than the recall of the RNet. The DNet has also the worst average recall of large segments: 0.56. Then again it is the only network, which has a higher AR score for medium segments (0.66) than for large segments. This may result from the smaller ERF in comparsion to both UNet approaches.

### RNet ([code](https://github.com/mcFloskel/houseNet/blob/master/networks/rNet.py))
The RNet has a MIoU of 0.85 and and average recall of 0.48 which the the lowest score of all trained architectures. Calculating the effective receptive field also showed that this network has the smallest ERF of all networks. The ERF did also not increase significantly during training. However the RNet achieved an average recall of 0.66 for medium sized segments and 0.67 for large segments. This indicates that the network does equally perform for medium and large objects and only performs bad for small segments (like all networks).

## Conclusion
In my evaluation the usage of dilated convolutions did not show a better performance than using a standard segmentation network, like the U-Net. However the results can not be generalized to other tasks or even similar segmentation tasks. Due to limited hardware only small networks were trained on a small dataset. However I learned much from designing, analyzing and evaluation different networks architectures. Creating a good network architecture for a given task is more than adding just one special type of layer. Additionally I learned that the scores from different metrics do not reveal many details about the networks behavior. Analyzing the effective receptive field helped to understand the varying performances of the networks for different segment sizes.
In conclusion the evaluation did not show any significant improvement for my use-case but I learned much about the problems you have to face while solving a deep learning task.

### References

[1] **crowdAI Mapping Challenge** ([link](https://www.crowdai.org/challenges/mapping-challenge))

[2] Olaf Ronneberger, Philipp Fischer, and Thomas Brox **U-Net: Convolutional Networks for Biomedical
Image Segmentation** ([arXiv](https://arxiv.org/abs/1505.04597v1))

[3] Liang-Chieh Chen, George Papandreou, Iasonas Kokkinos, Kevin Murphy, Alan L. Yuille **DeepLab: Semantic Image Segmentation with Deep Convolutional Nets, Atrous Convolution, and Fully Connected CRFs** ([arXiv](https://arxiv.org/abs/1606.00915))

[4] Liang-Chieh Chen, George Papandreou, Florian Schroff, Hartwig Adam **Rethinking Atrous Convolution for Semantic Image Segmentation** ([arXiv](https://arxiv.org/abs/1706.05587))

[5] Liang-Chieh Chen, Yukun Zhu, George Papandreou, Florian Schroff, Hartwig Adam **Encoder-Decoder with Atrous Separable Convolution for Semantic Image Segmentation** ([arXiv](https://arxiv.org/abs/1802.02611))

[6] Fisher Yu, Vladlen Koltun, Thomas Funkhouser **Dilated Residual Networks** ([pdf](http://openaccess.thecvf.com/content_cvpr_2017/papers/Yu_Dilated_Residual_Networks_CVPR_2017_paper.pdf))