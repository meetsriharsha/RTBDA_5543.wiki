Desciption:

As part of this lab, the extracted audio features are sent to spark and storm through Kafka. The features that are sent to Spark will be used to build a model,and the model will be stored to the MongoDB. This model will  be taken by Storm, for classification on the testing data.

Output Results:

Capturing the Input and obtaining Images out of it.

Video Capture:
![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Capturing%20Images.png)

![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Capturing%20Images%202.png)

Capturing the video ans spliting into Images:
![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Image%20Capture%203.png)

Extracted Features out of the Images:
![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Feature%20Extraction.png)

Kafka Producer sending features to Spark:
![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Producer%20Sending%20KeyFrames.png)

Kafka Consumer receiving features:
![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Receiving%20Key%20Frames.png)

Model generation using Decision Tree Algorithm in Spark:
![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Model%20Generation.png)

Storing the model into MongoDB:
![](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Documentation/Snapshots/Model%20Storage.png)

