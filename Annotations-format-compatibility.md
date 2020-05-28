# Index
1. [Introduction](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/wiki/Annotations-format-compatibility#1-introduction)
2. [Supported formats](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/wiki/Annotations-format-compatibility#2-supported-formats)
3. [Adding another annotations format](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/wiki/Annotations-format-compatibility#3-adding-another-annotations-format)

# 1. Introduction
To train Mask R-CNN, you need to get annotations for your dataset images. As we based our model on [navidyou's Mask R-CNN implementation for cell nucleus detection](https://github.com/navidyou/Mask-RCNN-implementation-for-cell-nucleus-detection-executable-on-google-colab-), we used the same mask loading system. Instead of a masks folder where to get every mask as an image, we are using a folder per class containing all its corresponding masks. You can generate your dataset using the [datasetFormator](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/datasetFormator.py) script which requires all the [datasetTools](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/tree/master/datasetTools) folder's files. 

If you want to be able to read directly the annotations file from Mask R-CNN, without generating an image per mask, you will need to rewrite a custom dataset Class. You should read [Waleed Abdulla's article](https://engineering.matterport.com/splash-of-color-instance-segmentation-with-mask-r-cnn-and-tensorflow-7c761e238b46) on Mask R-CNN where he explains how to do this.

Annotations files are also generated from predictions, so you can generate new data for future training. However, you may have to fix some of the predicted annotations.

To sum up, to be able to train using a specific annotation format, the model needs to read and write this format. This work is done by adapter classes.

# 2. Supported formats
Current supported annotations format are the following :
* ASAP format ([ASAPAdapter](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/ASAPAdapter.py))
* Label Me format ([LabelMeAdapter](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/LabelMeAdapter.py))

# 3. Adding another annotations format
You can add support to a currently unsupported annotations format by writing an adapter class inheriting from abstract classes [AnnotationAdapter](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/AnnotationAdapter.py#L7), [XMLAdapter](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/AnnotationAdapter.py#L87), or [JSONAdapter](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/AnnotationAdapter.py#L118) and implementing all abstract methods.  
_You can use [ASAPAdapter](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/ASAPAdapter.py) or [LabelMeAdapter](https://github.com/AdrienJaugey/Custom-Mask-R-CNN-for-kidney-s-cell-recognition/blob/master/datasetTools/LabelMeAdapter.py) as examples to help you._