**Total 6 different models were used to predict those 6 different features that the police earlier need to manually enter. The pre-trained model Resnet50 is used with custom fully connected layers for classification. Utilized TensorFlow, Keras, and OpenCV for image preprocessing (224x224 pixels) and feature extraction, including hair masking. Optimized with Adam (learning rate: 0.001), achieving high accuracy within 15 epochs.**


***


## Statistics of individual model

| Model Name | Number of Parameters | Accuracy | Number of Class | Class Names | Number of Images in each Class |
|-- | -- | -- | -- | -- | --|
|Gender | 51,381,762 | 95.6% | 2 | Female,   Male | 2500|
|Age-group | 103,287,811 | 85.5% | 3 | Near   30s, Near 40s, Near 50s | 2000|
|Skin-tone | 51,381,762 | 88.2% | 3 | Black,   Brown,   White | 1800|
|Hair-color | 51,381,762 | 90.2% | 3 | Black,   Blonde, Brown | 2000|
|Hair-length | 51,381,762 | 84.2% | 3 | Long,   Medium,   Short | 1500|
|Hair-type | 51,381,762 | 83.2% | 2 | Curly,   Straight | 550|


Please, visit [here](https://towardsdatascience.com/the-annotated-resnet-50-a6c536034758) to read more about ResNet50 architecture.

## Dataset
A total of six models were trained and, for each model, a wide number of images of faces were collected and used. A total of around 17,000 images were collected from the web for training and validation. Each model trained with a different number of images for its purpose whose details are given in the previous Table. The dataset consists of images of size 250 x 250 pixels, which are then resized to 224 x 224 pixels as it works best for the model. Images in the dataset are of good quality. With a noiseless background and better lighting conditions, ensuring a well-rounded environment for the training set.

<img src="https://github.com/Ankon0048/CIS/blob/master/dataset.png" height = "300px" >



