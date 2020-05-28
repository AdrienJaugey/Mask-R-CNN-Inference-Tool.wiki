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

Here is the custom adapter template
```python
class CustomAdapter(JSONAdapter): # In this example, this adapter would create and read JSON files
    
    def __init__(self, imageInfo: dict, verbose=0):
        super().__init__(imageInfo, verbose=verbose)
        '''
        You should put here basic information
        '''

    def addAnnotation(self, classInfo: {}, points):
        if classInfo["name"] not in self.classCount:
            self.classCount[classInfo["name"]] = 0
        mask = {
            "label": "{} {} ({})".format(classInfo["name"], self.classCount[classInfo["name"]], self.nbAnnotation),
            "points": points,
            "group_id": int(classInfo["id"]),
            "shape_type": "polygon",
            "flags": {}
        }
        self.data["shapes"].append(mask)
        self.classCount[classInfo["name"]] += 1
        self.nbAnnotation += 1

    def addAnnotationClass(self, classInfo: {}):
        pass

    def saveToFile(self, savePath, fileName):
        super().saveToFile(savePath, fileName)

    @staticmethod
    def getPriorityLevel():
        return 9

    @staticmethod
    def canRead(filePath):
        canRead = JSONAdapter.canRead(filePath)
        if canRead:
            with open(filePath, 'r') as file:
                data = json.load(file)
                try:
                    sch.validate(instance=data, schema=LABELME_SCHEMA)
                    canRead = True
                except sch.exceptions.ValidationError as err:
                    canRead = False
        return canRead

    @staticmethod
    def readFile(filePath):
        canRead = LabelMeAdapter.canRead(filePath)
        assert canRead
        masks = []
        with open(filePath, 'r') as file:
            data = json.load(file)
            if data['version'] != LABELME_VERSION:
                print("{} version ({}) of annotation file is different from the".format(filePath, data["version"]),
                      "one used to implement LabelMe annotation reader ({}).".format(LABELME_VERSION))
                print("Errors may occur so consider updating LabelMeAdapter::readFile().")
            for i, shape in enumerate(data["shapes"]):
                ptsMask = []
                for coordinates in shape["points"]:
                    ptsMask.append([coordinates[0], coordinates[1]])
                masks.append((shape["group_id"], ptsMask))
        return masks
```