#Welcome to the RTBDA_5543 wiki!

##Description:

In this lab assignment we extracted the audio features for the give input audio samples. These features were stored in a text file which can later be used for audio classification. 

### Output of Audio Feature Extraction:

![Audio Feature Extraction Output](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab9/AudioFeatureExtraction/Screenshots/AudioFeatureExtractionOutput.png)
Later, these extracted audio features were sent to the Spark machine learning logic. Here the input dataset was taken as training dataset and a model was built using decision tree algorithm. Later, we tested some sample audio features against this training dataset and the application was able to successfully classify the given test audio sample. 

###Output of Audio Classification:

![Audio Classification Output](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab9/AudioClassification/Screenshots/AudioClassificationOutput.png)

Later, the generated model was uploaded to the mongoDB using the API. This model can later be used in Storm part for audio recognition process.

### Instance of mongoDB:

![Model content in MongoDB](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab9/AudioClassification/Screenshots/MlabOutput.png)
