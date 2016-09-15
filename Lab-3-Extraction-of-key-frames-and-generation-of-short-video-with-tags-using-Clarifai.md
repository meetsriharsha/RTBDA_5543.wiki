#Welcome to the RTBDA_5543 wiki!

09/14/2016

The main goal of this lab is to extract the key frames from a given input video and generating a short video with tags using Clarifai API.

First, we created an application (MainFrameDetection.java) which takes a video as input and segregates it into frames. Later these frames will be compared with each other and only the key frames (frames with higher difference in their features) will be stored separately. This application also displays the metadata of the input video like total number frames, video length, video size, FPS etc. Later we passed these key frames to the Clarifai and received the corresponding tags. 

In the next step, we added these tags to the key frames and displayed as a short video. The output is stored in the Screenshots folder of this Lab 3. The overall workflow is as shown in the below figure.

###Workflow Diagram:

![Workflow Diagram](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/WorkflowDiagram.PNG)

###Output:
Metadata of the video:

![Video metadata in the output](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/VideoMetadata.PNG)

Output video with tags screenshots:

![Tag1](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/Output1.PNG) 

![Tag2](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/Output2.PNG)

![Tag3](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/Output3.PNG)

![Tag4](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/Output4.PNG)

![Tag5](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/Output5.PNG)

![Tag6](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/Output6.PNG)

![Tag7](https://github.com/meetsriharsha/RTBDA_5543/blob/master/Source/Lab3/MainFrameDetection/Screenshots/Output7.PNG)